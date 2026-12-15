<script lang="ts">
	// Keep keys in nested template expressions visible to i18next-parser.
	// $i18n.t("Terminal unavailable");
	// $i18n.t("No preview available");

	import { getContext, onDestroy } from 'svelte';
	import type { Writable } from 'svelte/store';
	import type { i18n as i18nType } from 'i18next';
	import { toast } from 'svelte-sonner';
	import {
		settings,
		selectedTerminalId,
		showTabs,
		showFileNavPath,
		terminalServers
	} from '$lib/stores';
	import { downloadFileBlob, downloadFilePreview, readFile } from '$lib/apis/terminal';
	import { getFileContentById } from '$lib/apis/files';
	import FilePreview from '$lib/components/chat/FileNav/FilePreview.svelte';
	import FullScreenModal from '$lib/components/common/FullScreenModal.svelte';
	import Spinner from '$lib/components/common/Spinner.svelte';
	import Icon from '$lib/components/chat/FileNav/Icon.svelte';
	import { fileIconName } from '$lib/components/chat/FileNav/fileIcon';
	import { normalizeDocumentTargetPage } from '$lib/utils/documentPreview';
	import {
		LOAD_PREVIEW_LABEL,
		PREVIEW_ASLEEP_TEXT,
		blockDownloadInMiniProgram,
		getCloudState,
		isMiniProgram,
		miniProgramImageUrl
	} from '$lib/loboo';

	export let item: any;
	export let chatId = '';

	const i18n = getContext<Writable<i18nType>>('i18n');
	// loboo fork: mini-program cards render images directly so WeChat long-press save and page scrolling work.
	const miniProgram = isMiniProgram();

	let expanded = true;
	let loading = false;
	let loadedKey = '';
	let error = '';
	let objectUrls: string[] = [];

	let fileImageUrl: string | null = null;
	let fileVideoUrl: string | null = null;
	let fileAudioUrl: string | null = null;
	let filePdfData: ArrayBuffer | null = null;
	let fileSqliteData: ArrayBuffer | null = null;
	let fileModelData: ArrayBuffer | null = null;
	let fileDocxData: ArrayBuffer | null = null;
	let fileContent: string | null = null;
	let fileOfficeHtml: string | null = null;
	let fileOfficeSlides: string[] | null = null;
	let currentSlide = 0;
	let excelSheetNames: string[] = [];
	let selectedExcelSheet = '';
	let excelWorkbook: any = null;

	const IMAGE_EXTS = new Set(['jpg', 'jpeg', 'png', 'gif', 'webp', 'bmp', 'ico', 'avif']);
	const VIDEO_EXTS = new Set(['mp4', 'webm', 'mov', 'ogv', 'avi', 'mkv']);
	const AUDIO_EXTS = new Set(['mp3', 'wav', 'ogg', 'oga', 'flac', 'm4a', 'aac', 'wma', 'opus']);
	const SQLITE_EXTS = new Set(['db', 'sqlite', 'sqlite3', 'db3']);
	const OFFICE_EXTS = new Set(['docx', 'xlsx', 'xls', 'pptx']);

	$: fileId =
		item?.source === 'open_webui'
			? (String(item.path ?? '').match(/^\/api\/v1\/files\/([^/]+)\/content$/)?.[1] ?? '')
			: '';
	// Content URLs have no extension; use the filename to select the preview.
	$: path = String(fileId ? item.name : item?.full_path || item?.path || '');
	$: name = String(item?.name || path.split('/').filter(Boolean).at(-1) || 'file');
	$: targetPage = normalizeDocumentTargetPage(item?.page);
	$: selector = item?.terminal_selector;
	$: terminal = resolveTerminal();
	$: unavailable = !terminal && !fileId;
	$: previewKey = fileId || (terminal ? `${terminal.url}|${terminal.key}|${path}|${chatId}` : '');
	$: isPerChatTerminal =
		($terminalServers ?? []).find((server: any) => server.id === selector)?.contexts?.chat
			?.context_id === 'chat_id';
	$: previewBaseUrl =
		terminal && isPerChatTerminal && chatId
			? `${terminal.url}/chats/${encodeURIComponent(chatId)}`
			: (terminal?.url ?? '');
	$: previewClass = isImage(path)
		? 'h-[22rem]'
		: isPdf(path) ||
			  isOffice(path) ||
			  ['glb', 'gltf', 'stl', 'obj', 'ply'].includes(getExt(path)) ||
			  getExt(path) === 'html' ||
			  getExt(path) === 'htm' ||
			  getExt(path) === 'svg'
			? 'h-96'
			: 'h-72';
	// loboo fork: opening an old chat must not wake a sleeping 萝卜云, so a terminal file's card asks first
	// (loading meanwhile) and, if it sleeps, loads only when asked to. Files kept in Open WebUI need no terminal.
	let cloudChecked = false;
	let previewAsleep = false;
	$: if (terminal && !fileId && !cloudChecked) {
		cloudChecked = true;
		loading = true;
		void getCloudState(localStorage.token, selector).then((state) => {
			previewAsleep = state === 'sleeping';
			loading = false;
		});
	}
	$: if (
		expanded &&
		!unavailable &&
		path &&
		previewKey !== loadedKey &&
		!loading &&
		!previewAsleep
	) {
		void loadPreview(previewKey);
	}

	// loboo fork: the same preview over the whole screen, offered only while the card is showing one. Not while 萝卜云
	// sleeps or is still being asked (the copy must not be what wakes it), and not for a file with nothing to show.
	let fullScreen = false;
	$: hasPreview = [
		fileImageUrl,
		fileVideoUrl,
		fileAudioUrl,
		filePdfData,
		fileSqliteData,
		fileModelData,
		fileDocxData,
		fileContent,
		fileOfficeHtml,
		fileOfficeSlides
	].some((value) => value !== null);
	$: canFullScreen = expanded && !unavailable && !previewAsleep && !loading && !error && hasPreview;
	$: if (!canFullScreen) fullScreen = false;

	const getExt = (value: string) => value.split('.').pop()?.toLowerCase() ?? '';
	const isImage = (value: string) => IMAGE_EXTS.has(getExt(value));
	const isVideo = (value: string) => VIDEO_EXTS.has(getExt(value));
	const isAudio = (value: string) => AUDIO_EXTS.has(getExt(value));
	const isSqlite = (value: string) => SQLITE_EXTS.has(getExt(value));
	const isPdf = (value: string) => getExt(value) === 'pdf';
	const isOffice = (value: string) => OFFICE_EXTS.has(getExt(value));

	const t = (key: string, vars?: Record<string, unknown>) => $i18n?.t?.(key, vars) ?? key;

	// loboo fork: track whether the terminal is a same-origin system proxy (cookie-capable) or a direct URL.
	function resolveTerminal(): { url: string; key: string; system: boolean } | null {
		if (!selector || $selectedTerminalId !== selector) return null;

		const systemTerminal = ($terminalServers ?? []).find((server: any) => server.id === selector);
		if (systemTerminal?.url) {
			return { url: systemTerminal.url, key: localStorage.token, system: true };
		}

		const directTerminal = (($settings as any)?.terminalServers ?? []).find(
			(server: any) => server.url === selector && server.enabled
		);
		if (directTerminal?.url) {
			return { url: directTerminal.url, key: directTerminal.key ?? '', system: false };
		}

		return null;
	}

	function clearPreview() {
		for (const url of objectUrls) URL.revokeObjectURL(url);
		objectUrls = [];
		fileImageUrl = null;
		fileVideoUrl = null;
		fileAudioUrl = null;
		filePdfData = null;
		fileSqliteData = null;
		fileModelData = null;
		fileDocxData = null;
		fileContent = null;
		fileOfficeHtml = null;
		fileOfficeSlides = null;
		currentSlide = 0;
		excelSheetNames = [];
		selectedExcelSheet = '';
		excelWorkbook = null;
	}

	async function blobForPreview() {
		if (fileId) {
			const data = await getFileContentById(fileId).catch(() => null);
			return data
				? { blob: new Blob([data], { type: item?.content_type ?? '' }), filename: name }
				: null;
		}
		if (!terminal) return null;
		return downloadFileBlob(terminal.url, terminal.key, path, chatId || undefined);
	}

	async function loadExcelSheet(sheet: string) {
		if (!excelWorkbook) return;
		selectedExcelSheet = sheet;
		const { excelToTable } = await import('$lib/utils/excelToTable');
		const result = await excelToTable(excelWorkbook.Sheets[selectedExcelSheet]);
		const DOMPurify = (await import('dompurify')).default;
		fileOfficeHtml = DOMPurify.sanitize(result.html, { ADD_ATTR: ['target'] });
	}

	async function loadPreview(key: string) {
		loadedKey = key;
		loading = true;
		error = '';
		clearPreview();

		// loboo fork: in the mini program the card's <img> loads a same-origin image itself, so WeChat's long-press save
		// can fetch it again with the session cookie; loading stays on until that <img> fires load or error.
		const directImageUrl =
			miniProgram && isImage(path) ? miniProgramImageUrl({ fileId, terminal, path, chatId }) : null;
		try {
			if (directImageUrl) {
				fileImageUrl = directImageUrl;
			} else if (isImage(path) || isVideo(path) || isAudio(path)) {
				const result = await blobForPreview();
				if (!result) throw new Error(t('Preview failed'));
				const url = URL.createObjectURL(result.blob);
				objectUrls = [...objectUrls, url];
				if (isImage(path)) fileImageUrl = url;
				else if (isVideo(path)) fileVideoUrl = url;
				else fileAudioUrl = url;
			} else if (['glb', 'gltf', 'stl', 'obj', 'ply'].includes(getExt(path))) {
				const result = await blobForPreview();
				if (!result) throw new Error(t('Preview failed'));
				fileModelData = await result.blob.arrayBuffer();
			} else if (isPdf(path) || isSqlite(path) || isOffice(path)) {
				const ext = getExt(path);

				if (isPdf(path)) {
					const result = await blobForPreview();
					if (!result) throw new Error(t('Preview failed'));
					const arrayBuffer = await result.blob.arrayBuffer();
					filePdfData = arrayBuffer;
				} else if (isSqlite(path)) {
					const result = await blobForPreview();
					if (!result) throw new Error(t('Preview failed'));
					const arrayBuffer = await result.blob.arrayBuffer();
					fileSqliteData = arrayBuffer;
				} else if (ext === 'docx') {
					const preview = terminal
						? await downloadFilePreview(terminal.url, terminal.key, path, chatId || undefined)
						: null;
					if (preview) {
						filePdfData = await preview.blob.arrayBuffer();
					} else {
						const result = await blobForPreview();
						if (!result) throw new Error(t('Preview failed'));
						fileDocxData = await result.blob.arrayBuffer();
					}
				} else if (ext === 'xlsx' || ext === 'xls') {
					const result = await blobForPreview();
					if (!result) throw new Error(t('Preview failed'));
					const arrayBuffer = await result.blob.arrayBuffer();
					const { readExcelWorkbook } = await import('$lib/utils/excelToTable');
					excelWorkbook = await readExcelWorkbook(arrayBuffer);
					excelSheetNames = excelWorkbook.SheetNames;
					if (excelSheetNames.length > 0) {
						await loadExcelSheet(excelSheetNames[0]);
					}
				} else if (ext === 'pptx') {
					const preview = terminal
						? await downloadFilePreview(terminal.url, terminal.key, path, chatId || undefined)
						: null;
					if (preview) {
						filePdfData = await preview.blob.arrayBuffer();
					} else {
						const result = await blobForPreview();
						if (!result) throw new Error(t('Preview failed'));
						const arrayBuffer = await result.blob.arrayBuffer();
						const { pptxToImages } = await import('$lib/utils/pptxToHtml');
						const resultImages = await pptxToImages(arrayBuffer);
						fileOfficeSlides = resultImages.images;
					}
				}
			} else if (fileId) {
				const result = await blobForPreview();
				if (!result) throw new Error(t('Preview failed'));
				fileContent = await result.blob.text();
			} else if (terminal) {
				fileContent = await readFile(terminal.url, terminal.key, path, chatId || undefined);
			}
		} catch (e) {
			error = e instanceof Error ? e.message : t('Preview failed');
		} finally {
			if (!directImageUrl) loading = false;
		}
	}

	function openInFiles() {
		if (unavailable || !path) return;
		showTabs.set(true);
		showFileNavPath.set(targetPage ? { path, page: targetPage } : path);
	}

	async function downloadFile() {
		if (unavailable || !path) return;
		if (blockDownloadInMiniProgram()) return; // loboo fork: say so before fetching the file
		const result = await blobForPreview();
		if (!result) {
			toast.error(t('Download failed'));
			return;
		}

		const url = URL.createObjectURL(result.blob);
		const a = document.createElement('a');
		a.href = url;
		a.download = result.filename;
		a.click();
		URL.revokeObjectURL(url);
	}

	onDestroy(clearPreview);
</script>

<div
	class="my-2 w-full overflow-hidden rounded-xl border border-gray-200 bg-white dark:border-white/8 dark:bg-gray-950/20"
>
	<div
		class="flex h-8 items-center {expanded ? 'border-b border-gray-100 dark:border-white/8' : ''}"
	>
		<button
			type="button"
			class="flex h-full min-w-0 flex-1 items-center gap-2 px-2.5 text-left"
			on:click={() => (expanded = !expanded)}
			aria-expanded={expanded}
		>
			<div
				class="flex size-5 shrink-0 items-center justify-center text-gray-500 dark:text-gray-400"
			>
				<Icon name={fileIconName(name || path || '', 'file')} size={14} />
			</div>
			<div class="min-w-0 flex-1 truncate text-xs font-medium text-gray-800 dark:text-gray-100">
				{name}
			</div>
		</button>

		<button
			type="button"
			class="mr-1 flex size-6 shrink-0 items-center justify-center rounded text-gray-400 transition-colors hover:text-gray-700 disabled:opacity-40 disabled:hover:text-gray-400 dark:text-gray-500 dark:hover:text-gray-200 dark:disabled:hover:text-gray-500"
			disabled={unavailable}
			on:click|stopPropagation={downloadFile}
			aria-label={t('Download')}
		>
			<Icon name="download" size={13} />
		</button>
		<!-- loboo fork: see canFullScreen -->
		<button
			type="button"
			class="mr-1 flex size-6 shrink-0 items-center justify-center rounded text-gray-400 transition-colors hover:text-gray-700 disabled:opacity-40 disabled:hover:text-gray-400 dark:text-gray-500 dark:hover:text-gray-200 dark:disabled:hover:text-gray-500"
			disabled={!canFullScreen}
			on:click|stopPropagation={() => (fullScreen = true)}
			aria-label={t('Open in full screen')}
		>
			<Icon name="expand" size={13} />
		</button>
		{#if !fileId}
			<button
				type="button"
				class="mr-1 flex size-6 shrink-0 items-center justify-center rounded text-gray-400 transition-colors hover:text-gray-700 disabled:opacity-40 disabled:hover:text-gray-400 dark:text-gray-500 dark:hover:text-gray-200 dark:disabled:hover:text-gray-500"
				disabled={unavailable}
				on:click|stopPropagation={openInFiles}
				aria-label={t('Open')}
			>
				<Icon name="external-link" size={13} />
			</button>
		{/if}
	</div>

	{#if expanded}
		{#if unavailable}
			<div class="px-4 py-3 text-xs text-gray-500 dark:text-gray-400">
				{t('Terminal unavailable')}
			</div>
		{:else if previewAsleep}
			<!-- loboo fork: see previewAsleep -->
			<div class="flex items-center gap-2 px-4 py-3 text-xs text-gray-500 dark:text-gray-400">
				<span>{PREVIEW_ASLEEP_TEXT}</span>
				<button
					type="button"
					class="rounded-lg bg-gray-100 px-2 py-1 text-gray-800 transition hover:bg-gray-200 dark:bg-gray-850 dark:text-gray-200 dark:hover:bg-gray-800"
					on:click={() => (previewAsleep = false)}
				>
					{LOAD_PREVIEW_LABEL}
				</button>
			</div>
		{:else if error}
			<div class="px-4 py-3 text-xs text-red-500 dark:text-red-400">{error}</div>
		{:else if miniProgram && fileImageUrl !== null}
			<!-- loboo fork: a plain <img>, not FilePreview's zoom container (its touchstart calls preventDefault), so
				WeChat's long-press menu shows and the chat scrolls under a finger on the card. -->
			<div
				class="{previewClass} relative flex max-h-[75vh] min-h-24 resize-y items-center justify-center overflow-hidden bg-gray-50 dark:bg-gray-950"
			>
				{#if loading}
					<div class="absolute inset-0 flex items-center justify-center">
						<Spinner className="size-3.5 text-gray-400 dark:text-gray-500" />
					</div>
				{/if}
				{#key loadedKey}
					<img
						src={fileImageUrl}
						alt={name}
						class="max-h-full max-w-full object-contain p-3 {loading ? 'opacity-0' : ''}"
						on:load={() => {
							loading = false;
						}}
						on:error={() => {
							loading = false;
							fileImageUrl = null;
							error = t('Preview failed');
						}}
					/>
				{/key}
			</div>
		{:else}
			<div
				class="{previewClass} max-h-[75vh] min-h-24 resize-y overflow-hidden bg-gray-50 dark:bg-gray-950"
			>
				<FilePreview
					selectedFile={path}
					fileLoading={loading}
					{fileImageUrl}
					{fileVideoUrl}
					{fileAudioUrl}
					{filePdfData}
					{fileSqliteData}
					{fileModelData}
					{fileDocxData}
					{fileContent}
					baseUrl={fileId ? '' : previewBaseUrl}
					{chatId}
					apiKey={terminal?.key ?? ''}
					{fileOfficeHtml}
					{fileOfficeSlides}
					{currentSlide}
					{targetPage}
					{excelSheetNames}
					{selectedExcelSheet}
					onSheetChange={loadExcelSheet}
					readOnly={true}
				/>
				{#if !loading && fileImageUrl === null && fileVideoUrl === null && fileAudioUrl === null && filePdfData === null && fileSqliteData === null && fileModelData === null && fileDocxData === null && fileContent === null && fileOfficeHtml === null && fileOfficeSlides === null}
					<div
						class="flex h-full items-center justify-center px-3 text-xs text-gray-500 dark:text-gray-400"
					>
						{t('No preview available')}
					</div>
				{/if}
			</div>
		{/if}
	{/if}
</div>

<!-- loboo fork: see canFullScreen. A second preview of what the card has loaded, as tall as the screen; it takes the
	same props as the card's above, so a prop added there goes here too. -->
<FullScreenModal bind:show={fullScreen} title={name}>
	<div class="h-full overflow-hidden bg-gray-50 dark:bg-gray-950">
		<FilePreview
			selectedFile={path}
			fileLoading={loading}
			{fileImageUrl}
			{fileVideoUrl}
			{fileAudioUrl}
			{filePdfData}
			{fileSqliteData}
			{fileModelData}
			{fileDocxData}
			{fileContent}
			baseUrl={fileId ? '' : previewBaseUrl}
			{chatId}
			apiKey={terminal?.key ?? ''}
			{fileOfficeHtml}
			{fileOfficeSlides}
			{currentSlide}
			{targetPage}
			{excelSheetNames}
			{selectedExcelSheet}
			onSheetChange={loadExcelSheet}
			readOnly={true}
		/>
	</div>
</FullScreenModal>
