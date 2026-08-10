<script lang="ts">
	import { getContext } from 'svelte';
	import type { Writable } from 'svelte/store';
	import type { i18n as i18nType } from 'i18next';
	import { toast } from 'svelte-sonner';

	import { WEBUI_NAME } from '$lib/stores';

	import llamaHealth from '$lib/components/workspace/ModelSearch/assets/llama-health.png';
	import llamaModels from '$lib/components/workspace/ModelSearch/assets/llama-models.png';
	import llamaSearch from '$lib/components/workspace/ModelSearch/assets/llama-search.png';

	const i18n = getContext<Writable<i18nType>>('i18n');

	// -----------------------------------------------------------------------
	// AI Backend client
	//
	// Talks to the AI Backend server directly from the browser. The API key
	// lives in memory for this page only (cleared on refresh) and is attached
	// as X-API-Key. A browser-held key is visible to anyone with devtools
	// access to this session — fine for now, but once this is more than a
	// draft it should go through an Open WebUI backend route that holds the
	// key server-side instead.
	//
	// Also note: this is a cross-origin request from wherever Open WebUI is
	// served to AI_BACKEND_URL. The AI Backend server must send CORS headers
	// allowing this origin, or the browser will block every call below.
	// -----------------------------------------------------------------------

	const AI_BACKEND_URL = 'http://10.0.0.155:8070';

	type ModelInfo = {
		name: string;
		size_bytes?: number | null;
		parameter_size?: string | null;
		quantization?: string | null;
		modified_at?: string | null;
	};

	type ModelList = {
		active: string;
		models: ModelInfo[];
	};

	type RegistryLookup = {
		model: string;
		exists: boolean;
		installed: boolean;
		size_bytes?: number | null;
		size_gb?: number | null;
		note?: string | null;
	};

	type HealthResponse = {
		status: string;
		model: string;
		upstream: string;
	};

	class AiBackendError extends Error {
		status: number;
		constructor(status: number, message: string) {
			super(message);
			this.status = status;
		}
	}

	let apiKey = '';

	const aiBackendFetch = async (path: string, options: RequestInit = {}, auth = true) => {
		const res = await fetch(`${AI_BACKEND_URL}${path}`, {
			...options,
			headers: {
				Accept: 'application/json',
				...(options.body ? { 'Content-Type': 'application/json' } : {}),
				...(auth && apiKey ? { 'X-API-Key': apiKey } : {}),
				...(options.headers ?? {})
			}
		});

		if (!res.ok) {
			const detail = await res
				.json()
				.then((body) => body?.detail ?? res.statusText)
				.catch(() => res.statusText);
			throw new AiBackendError(res.status, typeof detail === 'string' ? detail : res.statusText);
		}

		return res;
	};

	const getHealth = async (): Promise<HealthResponse> => {
		const res = await aiBackendFetch('/v1/health', {}, false);
		return res.json();
	};

	const getInstalledModels = async (): Promise<ModelList> => {
		const res = await aiBackendFetch('/v1/models');
		return res.json();
	};

	const lookupRegistryModel = async (model: string): Promise<RegistryLookup> => {
		const res = await aiBackendFetch(`/v1/models/registry/${encodeURIComponent(model)}`);
		return res.json();
	};

	const deleteInstalledModel = async (model: string): Promise<void> => {
		await aiBackendFetch(`/v1/models/${encodeURIComponent(model)}`, { method: 'DELETE' });
	};

	// Streams POST /v1/models/pull, calling onEvent for each `data: {...}` line.
	const pullModel = async (model: string, onEvent: (data: any) => void): Promise<void> => {
		const res = await aiBackendFetch('/v1/models/pull', {
			method: 'POST',
			body: JSON.stringify({ model })
		});

		const reader = res.body?.pipeThrough(new TextDecoderStream()).getReader();
		if (!reader) return;

		let buffer = '';
		while (true) {
			const { value, done } = await reader.read();
			if (done) break;

			buffer += value;
			const lines = buffer.split('\n');
			buffer = lines.pop() ?? '';

			for (const line of lines) {
				const trimmed = line.trim();
				if (!trimmed.startsWith('data:')) continue;

				const payload = trimmed.slice('data:'.length).trim();
				if (payload === '[DONE]') return;

				try {
					onEvent(JSON.parse(payload));
				} catch {
					// ignore malformed chunks
				}
			}
		}
	};

	const errorMessage = (err: unknown) =>
		err instanceof AiBackendError ? err.message : $i18n.t('Could not reach the AI Backend server');

	// -----------------------------------------------------------------------
	// Authenticate popup
	// -----------------------------------------------------------------------

	let authenticated = false;
	let showAuthModal = false;
	let authKeyDraft = '';
	let authenticating = false;
	let showKey = false;

	const openAuthModal = () => {
		authKeyDraft = apiKey;
		showKey = false;
		showAuthModal = true;
	};

	const cancelAuth = () => {
		authKeyDraft = '';
		showAuthModal = false;
	};

	const saveAuth = async () => {
		if (!authKeyDraft.trim()) {
			toast.error($i18n.t('Please enter an API key'));
			return;
		}

		authenticating = true;
		const previousKey = apiKey;
		apiKey = authKeyDraft.trim();

		try {
			await getInstalledModels();
			authenticated = true;
			showAuthModal = false;
			toast.success($i18n.t('Authenticated with the AI Backend'));
			refreshInstalledModels();
		} catch (err) {
			apiKey = previousKey;
			authenticated = false;
			toast.error(`${$i18n.t('Authentication failed')}: ${errorMessage(err)}`);
		} finally {
			authenticating = false;
		}
	};

	// -----------------------------------------------------------------------
	// Health check
	// -----------------------------------------------------------------------

	let healthResult: HealthResponse | null = null;
	let healthLoading = false;
	let healthError = '';

	const checkHealthHandler = async () => {
		healthLoading = true;
		healthError = '';
		try {
			healthResult = await getHealth();
		} catch (err) {
			healthError = errorMessage(err);
		} finally {
			healthLoading = false;
		}
	};

	// -----------------------------------------------------------------------
	// Installed models
	// -----------------------------------------------------------------------

	let installedModels: ModelInfo[] = [];
	let activeModel = '';
	let loadingInstalled = false;
	let installedError = '';

	const refreshInstalledModels = async () => {
		loadingInstalled = true;
		installedError = '';
		try {
			const list = await getInstalledModels();
			installedModels = list.models;
			activeModel = list.active;
		} catch (err) {
			installedError = errorMessage(err);
		} finally {
			loadingInstalled = false;
		}
	};

	const formatBytes = (bytes?: number | null) => {
		if (!bytes) return '—';
		return `${(bytes / 1024 ** 3).toFixed(1)} GB`;
	};

	// There is no backend endpoint to change the active/default model (see
	// the Swagger spec — only list, registry lookup, pull, and delete exist).
	// This updates the on-screen state only, so it doesn't survive a refresh
	// and doesn't affect what the server actually treats as default.
	const setDefaultHandler = (name: string) => {
		activeModel = name;
		toast($i18n.t('Display only — the API has no endpoint yet to change the default model.'));
	};

	const deleteHandler = async (name: string) => {
		try {
			await deleteInstalledModel(name);
			toast.success($i18n.t('Deleted {{name}}', { name }));
			refreshInstalledModels();
		} catch (err) {
			toast.error(errorMessage(err));
		}
	};

	// -----------------------------------------------------------------------
	// Registry lookup / pull
	// -----------------------------------------------------------------------

	let searchQuery = '';
	let searching = false;
	let lookupResult: RegistryLookup | null = null;
	let lookupError = '';

	let pulling = false;
	let pullStatus = '';
	let pullPercent: number | null = null;

	const searchHandler = async () => {
		const model = searchQuery.trim();
		if (!model) return;

		searching = true;
		lookupError = '';
		lookupResult = null;

		try {
			lookupResult = await lookupRegistryModel(model);
		} catch (err) {
			lookupError = errorMessage(err);
		} finally {
			searching = false;
		}
	};

	const pullHandler = async () => {
		if (!lookupResult) return;

		pulling = true;
		pullStatus = '';
		pullPercent = null;

		try {
			await pullModel(lookupResult.model, (event) => {
				pullStatus = event.status ?? pullStatus;
				pullPercent = typeof event.percent === 'number' ? event.percent : pullPercent;
			});

			toast.success($i18n.t('Pulled {{name}}', { name: lookupResult.model }));
			lookupResult = { ...lookupResult, installed: true };
			refreshInstalledModels();
		} catch (err) {
			toast.error(errorMessage(err));
		} finally {
			pulling = false;
			pullStatus = '';
			pullPercent = null;
		}
	};

	const endpoints = [
		{ method: 'GET', path: '/v1/health', description: 'Liveness + upstream model server check' },
		{ method: 'POST', path: '/v1/chat', description: 'Single, non-streaming completion' },
		{ method: 'POST', path: '/v1/chat/stream', description: 'Token stream over SSE' },
		{ method: 'POST', path: '/v1/rag/chat', description: 'Retrieval-augmented chat' },
		{ method: 'GET', path: '/v1/models', description: 'List installed models + active default' },
		{
			method: 'GET',
			path: '/v1/models/registry/{model}',
			description: 'Exact-tag lookup: exists / installed / size'
		},
		{ method: 'POST', path: '/v1/models/pull', description: 'Download a model, SSE progress' },
		{ method: 'DELETE', path: '/v1/models/{model}', description: 'Remove a model from disk' }
	];
</script>

<svelte:head>
	<title>
		{$i18n.t('Search Models')} / {$WEBUI_NAME}
	</title>
</svelte:head>

{#if showAuthModal}
	<div
		class="model-search-page modal-backdrop"
		role="presentation"
		on:mousedown={(e) => {
			if (e.target === e.currentTarget) cancelAuth();
		}}
	>
		<div class="modal">
			<h2 class="modal-title">
				<svg viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
					<rect x="3.25" y="7.25" width="9.5" height="6.5" rx="1.25" stroke="currentColor" stroke-width="1.3" />
					<path
						d="M5.25 7.25V5a2.75 2.75 0 0 1 5.5 0v2.25"
						stroke="currentColor"
						stroke-width="1.3"
						stroke-linecap="round"
					/>
				</svg>
				{$i18n.t('Authenticate')}
			</h2>
			<p class="modal-sub">
				{$i18n.t('Enter the X-API-Key for the AI Backend server')} ({AI_BACKEND_URL})
			</p>

			<div class="pw-field">
				<input
					class="pw-input"
					type={showKey ? 'text' : 'password'}
					bind:value={authKeyDraft}
					placeholder={$i18n.t('API key')}
					autocomplete="off"
					on:keydown={(e) => {
						if (e.key === 'Enter') saveAuth();
					}}
				/>
				<button
					class="pw-toggle"
					type="button"
					aria-label={showKey ? $i18n.t('Hide API key') : $i18n.t('Show API key')}
					aria-pressed={showKey}
					on:click={() => (showKey = !showKey)}
				>
					{#if showKey}
						<svg viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
							<path
								d="M1.5 8S4 3.25 8 3.25 14.5 8 14.5 8 12 12.75 8 12.75 1.5 8 1.5 8Z"
								stroke="currentColor"
								stroke-width="1.3"
								stroke-linejoin="round"
							/>
							<circle cx="8" cy="8" r="1.9" stroke="currentColor" stroke-width="1.3" />
							<path d="M2.5 13.5 13.5 2.5" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" />
						</svg>
					{:else}
						<svg viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
							<path
								d="M1.5 8S4 3.25 8 3.25 14.5 8 14.5 8 12 12.75 8 12.75 1.5 8 1.5 8Z"
								stroke="currentColor"
								stroke-width="1.3"
								stroke-linejoin="round"
							/>
							<circle cx="8" cy="8" r="1.9" stroke="currentColor" stroke-width="1.3" />
						</svg>
					{/if}
				</button>
			</div>

			<div class="modal-actions">
				<button class="ghost-btn" type="button" on:click={cancelAuth}>{$i18n.t('Cancel')}</button>
				<button class="solid-btn" type="button" disabled={authenticating} on:click={saveAuth}>
					{$i18n.t('Save')}
				</button>
			</div>
		</div>
	</div>
{/if}

<div class="model-search-page">
	<div class="page">
		<div class="topbar">
			<div>
				<p class="brand-eyebrow">Open WebUI · Workspace / Models</p>
				<h1 class="brand-title">{$i18n.t('Search Models')}</h1>
				<p class="brand-sub">{$i18n.t('Search and manage models on the AI Backend server.')}</p>
			</div>

			<button
				class="auth-btn"
				data-state={authenticated ? 'on' : 'off'}
				type="button"
				on:click={openAuthModal}
			>
				<svg class="icon-locked" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
					<rect x="3.25" y="7.25" width="9.5" height="6.5" rx="1.25" stroke="currentColor" stroke-width="1.3" />
					<path
						d="M5.25 7.25V5a2.75 2.75 0 0 1 5.5 0v2.25"
						stroke="currentColor"
						stroke-width="1.3"
						stroke-linecap="round"
					/>
				</svg>
				<svg class="icon-unlocked" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
					<rect x="3.25" y="7.25" width="9.5" height="6.5" rx="1.25" stroke="currentColor" stroke-width="1.3" />
					<path
						d="M5.25 7.25V5a2.75 2.75 0 0 1 5.35-1.2"
						stroke="currentColor"
						stroke-width="1.3"
						stroke-linecap="round"
					/>
				</svg>
				<span>{authenticated ? $i18n.t('Authenticated') : $i18n.t('Authenticate')}</span>
			</button>
		</div>

		{#if !authenticated}
			<div class="notice">
				<span>&#9679;</span>
				<span
					><strong>{$i18n.t('Not authenticated.')}</strong>
					{$i18n.t('Click Authenticate and enter the AI Backend API key to enable these tools.')}</span
				>
			</div>
		{:else}
			<!-- Health -->
			<div class="card">
				<div class="card-head">
					<div>
						<p class="card-step">01 · {$i18n.t('Liveness')}</p>
						<div class="card-title-row">
							<img class="section-icon icon-health" alt="" src={llamaHealth} />
							<h2 class="card-title">{$i18n.t('API Health')}</h2>
						</div>
						<p class="card-path">GET /v1/health</p>
					</div>
					<button class="solid-btn" type="button" disabled={healthLoading} on:click={checkHealthHandler}>
						{$i18n.t('Check Health')}
					</button>
				</div>

				{#if healthError}
					<div class="health-row"><span style="color:var(--red)">{healthError}</span></div>
				{:else if healthResult}
					<div class="health-row">
						<span class="status-pill">
							<span class="dot" style="background:var(--green)" />
							status: <b>{healthResult.status}</b>
						</span>
						<span>model: <b>{healthResult.model}</b></span>
						<span>upstream: <b>{healthResult.upstream}</b></span>
					</div>
				{/if}
			</div>

			<!-- Installed + default -->
			<div class="card">
				<div class="card-head">
					<div>
						<p class="card-step">02 · {$i18n.t('On disk')}</p>
						<div class="card-title-row">
							<img class="section-icon icon-models" alt="" src={llamaModels} />
							<h2 class="card-title">{$i18n.t('Models on disk')}</h2>
						</div>
						<p class="card-path">GET /v1/models</p>
					</div>
					<button class="ghost-btn" type="button" disabled={loadingInstalled} on:click={refreshInstalledModels}>
						{$i18n.t('Refresh')}
					</button>
				</div>

				{#if activeModel}
					<p class="default-line">
						{$i18n.t('This API talks to')} <b>{activeModel}</b> {$i18n.t('by default.')}
					</p>
				{/if}

				{#if installedError}
					<p style="color:var(--red); font-size:0.8125rem">{installedError}</p>
				{:else if loadingInstalled}
					<p style="color:var(--ink-faint); font-size:0.8125rem">{$i18n.t('Loading…')}</p>
				{:else if installedModels.length === 0}
					<p style="color:var(--ink-faint); font-size:0.8125rem">{$i18n.t('No models installed')}</p>
				{:else}
					<div class="model-list">
						{#each installedModels as model (model.name)}
							<div class="model-row" class:is-default={model.name === activeModel}>
								<div>
									<span class="model-name">{model.name}</span><span class="active-badge">default</span>
									<div class="model-meta">
										{[model.parameter_size, model.quantization, formatBytes(model.size_bytes)]
											.filter(Boolean)
											.join(' · ')}
									</div>
								</div>
								<div class="row-actions">
									<button class="text-btn set-default-btn" type="button" on:click={() => setDefaultHandler(model.name)}>
										{$i18n.t('Set as default')}
									</button>
									<button class="text-btn delete-btn" type="button" on:click={() => deleteHandler(model.name)}>
										{$i18n.t('Delete')}
									</button>
								</div>
							</div>
						{/each}
					</div>
				{/if}
			</div>

			<!-- Registry search -->
			<div class="card">
				<div class="card-head">
					<div>
						<p class="card-step">03 · {$i18n.t('Registry lookup')}</p>
						<div class="card-title-row">
							<img class="section-icon icon-search" alt="" src={llamaSearch} />
							<h2 class="card-title">{$i18n.t('Search the Ollama registry')}</h2>
						</div>
						<p class="card-path">GET /v1/models/registry/&#123;model&#125;</p>
					</div>
				</div>

				<div class="field-row">
					<input
						type="text"
						bind:value={searchQuery}
						placeholder={$i18n.t('e.g. llama3.2:3b')}
						on:keydown={(e) => {
							if (e.key === 'Enter') searchHandler();
						}}
					/>
					<button
						class="solid-btn"
						type="button"
						disabled={searching || !searchQuery.trim()}
						on:click={searchHandler}
					>
						{$i18n.t('Look Up')}
					</button>
				</div>
				<p style="font-size: 0.75rem; color: var(--ink-faint); margin: 0.5rem 0 0">
					{$i18n.t('Exact tags only — Ollama has no fuzzy search API.')}
				</p>

				{#if lookupError}
					<p style="color:var(--red); font-size:0.8125rem; margin-top:0.75rem">{lookupError}</p>
				{:else if lookupResult}
					<div class="lookup-result">
						<div>
							<div class="lookup-model">{lookupResult.model}</div>
							<div class="tag-row">
								<span class="tag" class:on={lookupResult.exists}>
									{lookupResult.exists ? $i18n.t('exists') : $i18n.t('not found')}
								</span>
								{#if lookupResult.exists}
									<span class="tag" class:on={lookupResult.installed}>
										{lookupResult.installed ? $i18n.t('installed') : $i18n.t('not installed')}
									</span>
									{#if lookupResult.size_gb}
										<span class="tag">{lookupResult.size_gb.toFixed(1)} GB</span>
									{/if}
								{/if}
							</div>
							{#if lookupResult.note}
								<div style="font-size:0.75rem; color:var(--amber); margin-top:0.35rem">{lookupResult.note}</div>
							{/if}
						</div>

						{#if lookupResult.exists && !lookupResult.installed}
							<button class="ghost-btn" type="button" disabled={pulling} on:click={pullHandler}>
								{pulling ? $i18n.t('Pulling…') : $i18n.t('Pull')}
							</button>
						{/if}
					</div>

					{#if pulling}
						<div class="pull-preview">
							<p class="pull-label">POST /v1/models/pull — {pullStatus || $i18n.t('starting…')}</p>
							<div class="bar"><span style="width: {pullPercent ?? 0}%" /></div>
							{#if pullPercent !== null}
								<p class="pull-status">{pullPercent.toFixed(0)}%</p>
							{/if}
						</div>
					{/if}
				{/if}
			</div>

			<!-- Endpoint reference -->
			<div class="card">
				<div class="card-head">
					<div>
						<p class="card-eyebrow">{$i18n.t('Reference')}</p>
						<h2 class="card-title">{$i18n.t('All AI Backend endpoints')}</h2>
					</div>
				</div>
				<div class="endpoint-list">
					{#each endpoints as endpoint}
						<div class="endpoint-row">
							<span
								class="method"
								class:get={endpoint.method === 'GET'}
								class:post={endpoint.method === 'POST'}
								class:delete={endpoint.method === 'DELETE'}
							>
								{endpoint.method}
							</span>
							<span class="endpoint-path">{endpoint.path}</span>
							<span class="endpoint-desc">{endpoint.description}</span>
						</div>
					{/each}
				</div>
			</div>
		{/if}
	</div>
</div>

<style>
	.model-search-page {
		--paper: #0a0c0d;
		--surface: #131617;
		--surface-2: #1a1e1f;
		--line: #2c3132;
		--ink: #ffffff;
		--ink-muted: #b7bcbb;
		--ink-faint: #82898a;
		--signal: #6bb2c4;
		--signal-ink: #0a1416;
		--signal-wash: #17272a;
		--amber: #dba05a;
		--amber-wash: #2a2117;
		--green: #45b56a;
		--green-ink: #06180c;
		--green-wash: #14251a;
		--red: #e08b81;
		--red-ink: #2a0d0a;
		--red-wash: #2a1917;
		--radius-card: 10px;
		--radius-ctrl: 6px;
		--font-sans:
			-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
		--font-mono:
			ui-monospace, 'Cascadia Code', 'JetBrains Mono', 'Roboto Mono', Consolas, monospace;
		color-scheme: dark;

		/* Reproduces the "zoomed in ~12.5%" scale from the mockup without
		   touching the app's global root font-size. */
		zoom: 1.125;

		background: var(--paper);
		color: var(--ink);
		font-family: var(--font-sans);
		-webkit-font-smoothing: antialiased;
		border-radius: 14px;
		min-height: calc(100dvh - 8rem);
	}

	.model-search-page * {
		box-sizing: border-box;
	}

	.page {
		max-width: 42rem;
		margin: 0 auto;
		padding: 1.5rem 1.5rem 3rem;
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.topbar {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.brand-eyebrow {
		font-family: var(--font-mono);
		font-size: 0.6875rem;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--signal);
		margin: 0 0 0.4rem;
	}

	.brand-title {
		font-size: 1.75rem;
		font-weight: 800;
		letter-spacing: -0.02em;
		margin: 0;
		text-wrap: balance;
	}

	.brand-sub {
		margin: 0.35rem 0 0;
		color: var(--ink-muted);
		font-size: 0.875rem;
		max-width: 42ch;
	}

	.auth-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		padding: 0.4125rem 0.7125rem;
		border-radius: var(--radius-ctrl);
		border: 1px solid var(--green);
		background: var(--green);
		color: var(--green-ink);
		font-size: 0.609375rem;
		font-weight: 700;
		font-family: var(--font-sans);
		cursor: pointer;
		white-space: nowrap;
		transition: filter 0.15s ease;
	}

	.auth-btn:hover {
		filter: brightness(1.08);
	}

	.auth-btn svg {
		width: 0.9rem;
		height: 0.9rem;
		flex: none;
	}

	.auth-btn .icon-unlocked {
		display: none;
	}

	.auth-btn[data-state='on'] .icon-locked {
		display: none;
	}

	.auth-btn[data-state='on'] .icon-unlocked {
		display: block;
	}

	.notice {
		display: flex;
		align-items: baseline;
		gap: 0.6rem;
		padding: 0.7rem 0.9rem;
		border: 1px dashed var(--line);
		border-radius: var(--radius-ctrl);
		background: var(--surface-2);
		font-size: 0.8125rem;
		color: var(--ink-muted);
	}

	.notice strong {
		color: var(--ink);
		font-weight: 700;
	}

	.card {
		background: var(--surface);
		border: 1px solid var(--line);
		border-radius: var(--radius-card);
		padding: 1.15rem 1.25rem;
	}

	.card-head {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 1rem;
		margin-bottom: 0.9rem;
	}

	.card-step {
		font-family: var(--font-mono);
		font-size: 0.6875rem;
		color: var(--ink-faint);
		margin: 0 0 0.3rem;
	}

	.card-eyebrow {
		font-family: var(--font-mono);
		font-size: 0.6875rem;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: var(--ink-faint);
		margin: 0 0 0.2rem;
	}

	.card-title {
		font-size: 0.9375rem;
		font-weight: 700;
		margin: 0;
	}

	.card-title-row {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.section-icon {
		flex: none;
		object-fit: contain;
		border-radius: 9px;
		background: var(--surface-2);
		padding: 3px;
	}

	.icon-health {
		width: 5.5125rem;
		height: 5.5125rem;
	}

	.icon-models {
		width: 5.053125rem;
		height: 5.053125rem;
	}

	.icon-search {
		width: 4.8601875rem;
		height: 4.8601875rem;
	}

	.card-path {
		font-family: var(--font-mono);
		font-size: 0.75rem;
		color: var(--ink-faint);
		margin: 0.3rem 0 0;
	}

	.ghost-btn {
		flex: none;
		padding: 0.375rem 0.6375rem;
		border-radius: var(--radius-ctrl);
		border: 1px solid var(--line);
		background: transparent;
		color: var(--ink);
		font-size: 0.609375rem;
		font-weight: 600;
		font-family: var(--font-sans);
		cursor: pointer;
	}

	.ghost-btn:hover {
		background: var(--surface-2);
	}

	.ghost-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.solid-btn {
		flex: none;
		padding: 0.4125rem 0.7125rem;
		border-radius: var(--radius-ctrl);
		border: 1px solid var(--signal);
		background: var(--signal);
		color: var(--signal-ink);
		font-size: 0.609375rem;
		font-weight: 700;
		font-family: var(--font-sans);
		cursor: pointer;
	}

	.solid-btn:disabled {
		opacity: 0.45;
		cursor: not-allowed;
	}

	.solid-btn:not(:disabled):hover {
		filter: brightness(1.06);
	}

	.health-row {
		display: flex;
		gap: 1.5rem;
		font-size: 0.8125rem;
		color: var(--ink-muted);
		border-top: 1px solid var(--line);
		padding-top: 0.85rem;
		margin-top: 0.9rem;
		flex-wrap: wrap;
	}

	.health-row b {
		color: var(--ink);
		font-weight: 600;
		font-family: var(--font-mono);
		font-size: 0.75rem;
	}

	.status-pill {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
	}

	.dot {
		width: 0.5rem;
		height: 0.5rem;
		border-radius: 999px;
		background: var(--ink-faint);
		flex: none;
	}

	.default-line {
		font-size: 0.8125rem;
		color: var(--ink-muted);
		margin: 0 0 0.9rem;
	}

	.default-line b {
		color: var(--ink);
		font-family: var(--font-mono);
		font-weight: 700;
	}

	.model-list {
		display: flex;
		flex-direction: column;
	}

	.model-row {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		padding: 0.65rem 0;
		border-top: 1px solid var(--line);
	}

	.model-row:first-child {
		border-top: none;
		padding-top: 0;
	}

	.model-row.is-default {
		background: var(--green-wash);
		border-top-color: transparent;
		border-radius: 8px;
		margin: 0 -0.6rem;
		padding: 0.65rem 0.6rem;
	}

	.model-row:not(.is-default) .active-badge {
		display: none;
	}

	.model-row.is-default .set-default-btn {
		display: none;
	}

	.model-name {
		font-family: var(--font-mono);
		font-size: 0.8125rem;
		font-weight: 700;
	}

	.active-badge {
		margin-left: 0.5rem;
		font-size: 0.625rem;
		font-family: var(--font-mono);
		padding: 0.1rem 0.4rem;
		border-radius: 999px;
		background: var(--green-wash);
		color: var(--green);
		vertical-align: middle;
	}

	.model-meta {
		font-size: 0.75rem;
		color: var(--ink-faint);
		margin-top: 0.15rem;
		font-family: var(--font-mono);
	}

	.row-actions {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		flex: none;
	}

	.text-btn {
		flex: none;
		font-family: var(--font-sans);
		cursor: pointer;
		padding: 0.25rem 0.35rem;
	}

	.set-default-btn {
		background: var(--green);
		color: var(--green-ink);
		border: 1px solid var(--green);
		border-radius: var(--radius-ctrl);
		padding: 0.2625rem 0.525rem;
		font-size: 0.5625rem;
		font-weight: 700;
	}

	.set-default-btn:hover {
		filter: brightness(1.08);
	}

	.delete-btn {
		background: var(--red);
		color: var(--red-ink);
		border: 1px solid var(--red);
		border-radius: var(--radius-ctrl);
		padding: 0.2625rem 0.525rem;
		font-size: 0.5625rem;
		font-weight: 700;
	}

	.delete-btn:hover {
		filter: brightness(1.08);
	}

	.field-row {
		display: flex;
		gap: 0.5rem;
	}

	.field-row input {
		flex: 1;
		min-width: 0;
		padding: 0.6rem 0.75rem;
		border-radius: var(--radius-ctrl);
		border: 1px solid var(--line);
		background: var(--surface-2);
		color: var(--ink);
		font-family: var(--font-mono);
		font-size: 0.8125rem;
	}

	.field-row input:focus,
	.pw-input:focus {
		outline: 2px solid var(--signal);
		outline-offset: 1px;
	}

	.lookup-result {
		margin-top: 0.9rem;
		padding-top: 0.9rem;
		border-top: 1px solid var(--line);
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.lookup-model {
		font-family: var(--font-mono);
		font-weight: 700;
		font-size: 0.9375rem;
	}

	.tag-row {
		display: flex;
		gap: 0.5rem;
		margin-top: 0.35rem;
		flex-wrap: wrap;
	}

	.tag {
		font-size: 0.6875rem;
		font-family: var(--font-mono);
		padding: 0.15rem 0.45rem;
		border-radius: 4px;
		background: var(--surface-2);
		color: var(--ink-muted);
	}

	.tag.on {
		background: var(--green-wash);
		color: var(--green);
	}

	.pull-preview {
		margin-top: 0.9rem;
		padding-top: 0.9rem;
		border-top: 1px solid var(--line);
	}

	.pull-label {
		font-family: var(--font-mono);
		font-size: 0.75rem;
		color: var(--ink-muted);
		margin: 0 0 0.4rem;
	}

	.bar {
		width: 100%;
		height: 0.4rem;
		border-radius: 999px;
		background: var(--surface-2);
		overflow: hidden;
	}

	.bar > span {
		display: block;
		height: 100%;
		background: var(--amber);
		border-radius: 999px;
		transition: width 0.2s ease;
	}

	.pull-status {
		margin: 0.4rem 0 0;
		font-size: 0.75rem;
		color: var(--ink-faint);
		font-family: var(--font-mono);
	}

	.endpoint-list {
		display: flex;
		flex-direction: column;
	}

	.endpoint-row {
		display: grid;
		grid-template-columns: 3.4rem 1fr;
		gap: 0.6rem 0.75rem;
		padding: 0.55rem 0;
		border-top: 1px solid var(--line);
		align-items: baseline;
	}

	.endpoint-row:first-child {
		border-top: none;
		padding-top: 0;
	}

	.method {
		font-family: var(--font-mono);
		font-size: 0.6875rem;
		font-weight: 700;
		padding: 0.1rem 0.4rem;
		border-radius: 4px;
		text-align: center;
		width: fit-content;
	}

	.method.get {
		background: var(--signal-wash);
		color: var(--signal);
	}

	.method.post {
		background: var(--green-wash);
		color: var(--green);
	}

	.method.delete {
		background: var(--red-wash);
		color: var(--red);
	}

	.endpoint-path {
		font-family: var(--font-mono);
		font-size: 0.75rem;
		color: var(--ink);
	}

	.endpoint-desc {
		grid-column: 2;
		font-size: 0.75rem;
		color: var(--ink-faint);
		margin-top: -0.15rem;
	}

	.modal-backdrop {
		position: fixed;
		inset: 0;
		background: rgba(0, 0, 0, 0.55);
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 1rem;
		z-index: 9999;
		zoom: 1;
	}

	.modal {
		width: 100%;
		max-width: 22rem;
		background: var(--surface);
		border: 1px solid var(--line);
		border-radius: var(--radius-card);
		padding: 1.25rem;
		color: var(--ink);
		font-family: var(--font-sans);
	}

	.modal-title {
		font-size: 1rem;
		font-weight: 800;
		margin: 0 0 0.3rem;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.modal-title svg {
		width: 1rem;
		height: 1rem;
		color: var(--green);
		flex: none;
	}

	.modal-sub {
		font-size: 0.75rem;
		color: var(--ink-muted);
		margin: 0 0 0.9rem;
	}

	.pw-field {
		position: relative;
	}

	.pw-input {
		width: 100%;
		padding: 0.6rem 2.25rem 0.6rem 0.75rem;
		border-radius: var(--radius-ctrl);
		border: 1px solid var(--line);
		background: var(--surface-2);
		color: var(--ink);
		font-family: var(--font-mono);
		font-size: 0.8125rem;
	}

	.pw-toggle {
		position: absolute;
		right: 0.4rem;
		top: 50%;
		transform: translateY(-50%);
		background: var(--surface);
		border: 1px solid var(--line);
		cursor: pointer;
		color: var(--ink-faint);
		padding: 0.3rem;
		display: flex;
		border-radius: 4px;
	}

	.pw-toggle:hover {
		color: var(--ink);
	}

	.pw-toggle svg {
		width: 1rem;
		height: 1rem;
	}

	.modal-actions {
		display: flex;
		justify-content: flex-end;
		gap: 0.5rem;
		margin-top: 1rem;
	}

	@media (prefers-reduced-motion: reduce) {
		.auth-btn,
		.solid-btn,
		.bar > span {
			transition: none;
		}
	}

	.model-search-page :focus-visible {
		outline: 2px solid var(--signal);
		outline-offset: 2px;
	}
</style>
