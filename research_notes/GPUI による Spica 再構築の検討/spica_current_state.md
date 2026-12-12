# Spica Photo Viewer: current architecture, features and performance (for a GPUI-rewrite assessment)

Scope: read-only analysis of the repository at `/home/user/spica-photo-viewer` (HEAD `52b4587`, 2026-12-12; shallow clone, 210 commits visible). All links are relative to this notes file (`../../` = repo root), and line numbers are as of HEAD. Most design records are in Japanese; quotes are translated or paraphrased unless marked.

---

## Q1. Feature inventory: what a GPUI rewrite would have to reproduce

### Takeaway
Spica is a single-window, Windows-first, Picasa-Photo-Viewer clone. Its feature list is small (JPEG/PNG/WebP/animated GIF, a thumbnail strip, zoom/pan, fullscreen, keyboard shortcuts, file association), but it has a lot of Picasa-faithful interaction detail and Win32 window work. That detail includes the auto-hiding thumbnail bar with flick gestures, the zoom indicator fades, click-outside-to-shrink-the-window-to-the-image, Explorer sort-order detection, Explorer's own "Open With" dialog, and z-order and first-show fixes at launch. It has no i18n, settings, updater, context menus, single-instance handling or working OS drag and drop.

### Cited Findings
**Formats and decoding scope**
- Supported formats are JPEG, PNG, WebP and GIF (with animation). PROJECT_SPEC lists JPEG/PNG/WebP as required and GIF as optional, with auto-play animation — [PROJECT_SPEC.md L14-17](../../PROJECT_SPEC.md); [README.md L9, L25-30](../../README.md).
- The extension allowlist is `jpg|jpeg|png|webp|gif` — [src-tauri/src/utils/image.rs L4-12](../../src-tauri/src/utils/image.rs). The `image` crate is built with only `jpeg, png, webp, gif` + `rayon`. The rest of its default codecs (avif/exr/tiff) were dropped to save LLVM build time — [src-tauri/Cargo.toml `image` dependency + comment](../../src-tauri/Cargo.toml).
- GIF has no preview tier. Animation is preserved by always loading GIFs into an `<img>` element. Only the first frame is decoded in Rust, for the thumbnail — [src/components/ImageViewer.tsx L299-300, L385-401](../../src/components/ImageViewer.tsx); [src-tauri/src/protocol.rs L81-85](../../src-tauri/src/protocol.rs); [src-tauri/src/utils/preview.rs L262-268](../../src-tauri/src/utils/preview.rs).
- Colour handling: the Rust preview applies EXIF orientation. It keeps the ICC profile only for RGB sources (it is dropped for CMYK/YCCK, rationale X1) and flattens alpha onto black — [src-tauri/src/utils/preview.rs L98-162, L224-260](../../src-tauri/src/utils/preview.rs); [docs/code-rationale.md §X1, §X2](../../docs/code-rationale.md).

**Navigation, thumbnail strip, zoom/pan**
- Keyboard shortcuts:
  - ←/→: previous/next image.
  - ↑/↓: zoom.
  - Ctrl+0: reset to 100%.
  - Ctrl+O: open file dialog.
  - Ctrl+Shift+O: Open With.
  - F11: fullscreen.
  - F1: About dialog.
  - Esc: closes About, else exits fullscreen, else closes the app.

  Sources: [src/hooks/useKeyboard.ts L57-124](../../src/hooks/useKeyboard.ts); [README.md L34-43](../../README.md).
- Mouse controls: wheel zooms around the cursor, drag pans, double-click resets zoom/fit, clicking a thumbnail jumps to it, and the wheel over the strip navigates — [PROJECT_SPEC.md L154-167](../../PROJECT_SPEC.md).
- Zoom range is 10%–2000% with a ×1.2 step per notch/key — [src/store/index.ts L308, L567, L582, L598](../../src/store/index.ts).
- Zoom is pointer-anchored and uses the CSS transform `translate(pan) scale(s)` with a 0.1 s ease-out transition. A proof of anchor invariance during interrupted transitions is documented in rationale Z1 — [src/components/ImageViewer.tsx L739-769](../../src/components/ImageViewer.tsx); [docs/code-rationale.md §Z1 L127-162](../../docs/code-rationale.md).
- Per-image zoom/pan state is kept in memory for the session and cleared on folder change. It is not saved during "rapid navigation" (<500 ms between navigations) — [PROJECT_SPEC.md L259-280](../../PROJECT_SPEC.md); [src/store/index.ts L384-409](../../src/store/index.ts); [src/constants/timing.ts L16-17](../../src/constants/timing.ts).
- Thumbnail bar:
  - 80 px band holding 30 px slots with 20 px thumbnails, plus a filename/dimensions line.
  - The current image is always centred, and empty slots are blank.
  - It auto-hides like Picasa: 500 ms fade; shown by hover or by a downward flick of ≥150 px at ≥800 px/s; hidden 2000 ms after activity stops; respects `prefers-reduced-motion`.
  - Its DOM is virtualized to the visible radius ±16 items.

  Sources: [PROJECT_SPEC.md L110-128](../../PROJECT_SPEC.md); [src/utils/thumbnailBarGesture.ts](../../src/utils/thumbnailBarGesture.ts); [src/components/ThumbnailBar.tsx L34-35, L209](../../src/components/ThumbnailBar.tsx); [src/constants/memory.ts L28-34](../../src/constants/memory.ts); [docs/superpowers/specs/2026-09-23-thumbnail-bar-auto-hide-design.md](../../docs/superpowers/specs/2026-09-23-thumbnail-bar-auto-hide-design.md).
- Zoom indicator: centred `{zoom}%` text on #65666c. It appears only after a user zoom (fade-in 100 ms, then fade-out over 400 ms starting 600 ms after the last zoom) — [PROJECT_SPEC.md L130-134](../../PROJECT_SPEC.md); [src/App.css L121-149](../../src/App.css).
- Thumbnail generation order: current image first, then +1, −1, +2, −2, … (initial range 10, then 30, then the whole folder). Cache lookups are batched 100 paths per IPC call — [src/hooks/useThumbnailGenerator.ts L16-21](../../src/hooks/useThumbnailGenerator.ts); [src/constants/timing.ts L31-47](../../src/constants/timing.ts).

**Window behaviour (Picasa parity)**
- Launching with a file creates the window full-size (maximized) from the first frame. A standalone launch opens an 800×600 window with a welcome screen. The title is `{filename} - Spica Photo Viewer` — [PROJECT_SPEC.md L96-102](../../PROJECT_SPEC.md); [src-tauri/src/lib.rs L50-129](../../src-tauri/src/lib.rs).
- Clicking outside the image while maximized un-maximizes the window, sizes it to the displayed image (image × zoom, minimum width 544 px) and keeps the image on screen at the same physical position. This is DPI-aware, uses `SetWindowPlacement`, disables DWM transitions and does no clamping — [PROJECT_SPEC.md L161-166](../../PROJECT_SPEC.md); [docs/code-rationale.md §W1](../../docs/code-rationale.md); [src-tauri/src/commands/window.rs L511-621](../../src-tauri/src/commands/window.rs).
- F11 fullscreen goes through the Tauri window API (`core:window:allow-set-fullscreen`) — [src-tauri/tauri.conf.json capabilities](../../src-tauri/tauri.conf.json); [src/hooks/useKeyboard.ts L80-83](../../src/hooks/useKeyboard.ts).
- About dialog: app version via `getVersion()`, a blurred backdrop, and an animated SVG logo (CSS keyframes inside the SVG, loaded through `<img>`) — [src/components/AboutDialog.tsx L1-15, L75-76](../../src/components/AboutDialog.tsx); [docs/superpowers/specs/2026-09-29-orbit-animation-design.md L20, L52](../../docs/superpowers/specs/2026-09-29-orbit-animation-design.md).

**Platform integrations (Windows)**
- Installer and file associations:
  - NSIS per-user installer.
  - File associations for .jpg/.jpeg/.png/.webp/.gif under `SpicaPhotoViewer.*` ProgIDs, with backup and restore of the previous owner.
  - A dedicated file-type icon written by NSIS hooks.

  Sources: [src-tauri/tauri.conf.json `bundle`](../../src-tauri/tauri.conf.json); [src-tauri/installer-hooks.nsh](../../src-tauri/installer-hooks.nsh); [PROJECT_SPEC.md L525-531](../../PROJECT_SPEC.md).
- CLI: the first argv entry that is an existing file with a supported extension becomes the startup image — [src-tauri/src/commands/file.rs L237-248](../../src-tauri/src/commands/file.rs).
- Explorer sort order: folder order follows the sort setting of the Explorer window the user launched from. Detection uses COM: `IShellWindows` / `IFolderView2` / `SORTCOLUMN`, a 300 ms budget, and at most one probe in flight. Name order uses `StrCmpLogicalW`, and other OSes get a pure-Rust fallback — [src-tauri/src/commands/explorer_sort.rs L1-40](../../src-tauri/src/commands/explorer_sort.rs); [src-tauri/src/utils/natural_sort.rs L1-25](../../src-tauri/src/utils/natural_sort.rs); [src-tauri/Cargo.toml `windows` features](../../src-tauri/Cargo.toml).
- "Open With": `ShellExecuteExW` with the `openas` verb on a separate STA thread, including UNC-path handling. Measured alternatives were slower: rundll32 took ~15 s, and `SHOpenWithDialog` took ~15 s for Win32 apps — [src-tauri/src/commands/file.rs L346-440](../../src-tauri/src/commands/file.rs).
- Launch-time window fixes (W2–W7):
  - W5: window placed on the maximized rect via a `WH_CALLWNDPROC` hook on `WM_CREATE`.
  - W3: z-order raise when the launching Explorer window rises above Spica (36/70 launches when the window was first shown with `SW_MAXIMIZE`).
  - W6: WebView2 hidden until page load.
  - W7: a cover window over maximize/restore transitions.

  Sources: [docs/code-rationale.md §W2–§W7](../../docs/code-rationale.md); [src-tauri/src/commands/window.rs](../../src-tauri/src/commands/window.rs); [src-tauri/src/commands/window_transition.rs](../../src-tauri/src/commands/window_transition.rs).
- Disk cache location and policy:
  - Location: `%APPDATA%/SpicaPhotoViewer/cache` on Windows (macOS and XDG paths also exist).
  - Expiry: 24 h TTL.
  - Preview cap: 2 GB, oldest evicted first.
  - Sweep: deferred until 5 s after mount.

  Sources: [src-tauri/src/commands/cache.rs L35-74, L297-372](../../src-tauri/src/commands/cache.rs).

**Missing or not implemented**
- No i18n: UI strings are hard-coded English, e.g. "Open an image file to get started", "Drop image here", "Loading..." — [src/App.tsx L72-79](../../src/App.tsx); [src/components/DropZone.tsx](../../src/components/DropZone.tsx). PROJECT_SPEC asks to "Prepare for i18n from the start" — [PROJECT_SPEC.md L548](../../PROJECT_SPEC.md).
- No updater plugin, no single-instance plugin, no persisted settings or window state, and no context menus. Only `tauri-plugin-opener`, `tauri-plugin-dialog` and the e2e-only WebDriver plugin are dependencies, and a grep for `localStorage`, `onContextMenu`, `updater` and `single_instance` found nothing — [src-tauri/Cargo.toml](../../src-tauri/Cargo.toml); [package.json](../../package.json).
- OS drag and drop does not work:
  - `DropZone.onDrop` shows "File drag & drop from file system not yet implemented. Please use a file dialog instead." — [src/components/DropZone.tsx](../../src/components/DropZone.tsx).
  - The unused `useFileDrop` hook listens to the Tauri v1 event name `tauri://file-drop` — [src/hooks/useFileDrop.ts L20](../../src/hooks/useFileDrop.ts).
  - PROJECT_SPEC "Known Limitations" #3 says D&D is disabled — [PROJECT_SPEC.md L613](../../PROJECT_SPEC.md).

  PROJECT_SPEC still lists D&D as a key feature — [PROJECT_SPEC.md L28](../../PROJECT_SPEC.md).
- Error handling: an error message is shown in the viewer, failed thumbnails get an error placeholder, and error toasts are used — [PROJECT_SPEC.md L282-302](../../PROJECT_SPEC.md); [src/components/ImageViewer.tsx L778-786](../../src/components/ImageViewer.tsx).

### Inferences
- The functional surface is small. Most of the rewrite effort would go into reproducing interaction polish: pointer-anchored zoom transitions, the bar's flick/fade gestures, the 0.1 s transform transition, indicator fades and the welcome/About overlays. That polish is currently written as CSS and React state.
- Animated GIF playback and the animated SVG logo are features the WebView provides for free. A native GPU UI would need explicit frame decoding and timing for GIF, and something other than SMIL/CSS for the logo.
- Drag and drop, i18n and single-instance are gaps today, so a rewrite does not have to match them, but could add them.

### Gaps
- No user-facing settings or documentation of planned features (slideshow, rotate, delete and so on) was found, so the "future feature" scope is unknown.
- Multi-monitor behaviour beyond the preview-box choice and W1/W7 geometry was not reviewed in depth.

---

## Q2. Architecture: how an image gets from disk to screen

### Takeaway
There are three tiers.
- **thumbnail**: a 20 px base64 JPEG sent over JSON IPC and shown as a data URL.
- **preview**: a screen-box JPEG at quality 85, generated in Rust and disk-cached, served over the custom `spica-img` protocol, then decoded in the WebView with `createImageBitmap` and painted to a `<canvas>`.
- **full**: the original file bytes served by the protocol, decoded by Chromium (`<img>.decode()` or `createImageBitmap`).

Rust decodes with the `image` crate (zune-jpeg for JPEG), resizes with `fast_image_resize` (Lanczos3, rayon) and encodes with `jpeg-encoder` (SIMD, 4:2:0). The WebView never receives raw pixels; every display path ends in a browser-side decode of encoded bytes.

### Cited Findings
**Rust side**
- The `spica-img` URI scheme is registered with `register_asynchronous_uri_scheme_protocol` and handled on `spawn_blocking` threads.
  - `/preview/<W>x<H>/<path>` calls `ensure_preview`: a cache read, or generation on a cache miss (self-healing).
  - Any other path is read whole with `std::fs::read` and returned with a MIME type and a CORS `*` header.
  - On WebView2 the URL is `http://spica-img.localhost/<encodeURIComponent(path)>`.

  Sources: [src-tauri/src/lib.rs L164-214](../../src-tauri/src/lib.rs); [src-tauri/src/protocol.rs L1-152](../../src-tauri/src/protocol.rs); [src/utils/imageSrc.ts L5-15](../../src/utils/imageSrc.ts).
- Preview responses carry `X-Spica-Natural-Width/Height` headers so the frontend knows the full-resolution geometry — [src-tauri/src/protocol.rs L65, L142-152](../../src-tauri/src/protocol.rs).
- `preview::generate` does one decode (`ImageReader::open` → `with_guessed_format` → `into_decoder` → orientation/ICC → `DynamicImage::from_decoder` → `apply_orientation`). It then runs `into_rgb8` (no copy, rationale M1). If the image is larger than the box, it does a Lanczos3 resize through `fast_image_resize`'s typed API. It encodes the preview with `jpeg-encoder` (q85, 4:2:0, ICC attached). The 20 px thumbnail comes from the preview through `image::thumbnail` + JPEG + base64 — [src-tauri/src/utils/preview.rs L90-260](../../src-tauri/src/utils/preview.rs).
- Preview boxes are bucketed to 1920×1080, 2560×1440 and 3840×2160 (either orientation), chosen once per session from screen size × DPR — [src-tauri/src/utils/preview.rs L26-54](../../src-tauri/src/utils/preview.rs); [src/utils/previewBox.ts L8-40](../../src/utils/previewBox.ts); [src/constants/memory.ts L16-20](../../src/constants/memory.ts).
- Invariant I1 ("a thumbnail exists ⇒ its preview exists"): `generate_thumbnail_with_dimensions` writes the preview JPEG, a sidecar JSON and the thumbnail JSON entry atomically (temp file + rename) before it returns — [src-tauri/src/commands/file.rs L257-344](../../src-tauri/src/commands/file.rs); [src-tauri/src/commands/cache.rs L128-152, L250-266](../../src-tauri/src/commands/cache.rs).
- Disk cache layout:
  - `{hash(path,size)}.json`: base64 thumbnail, natural w/h, source mtime/size, preview box.
  - `{hash(path,box)}_p.jpg` plus a `_p.json` sidecar.
  - Freshness is checked against the source mtime and size.

  Sources: [src-tauri/src/commands/cache.rs L9-33, L96-106, L162-234](../../src-tauri/src/commands/cache.rs).
- Folder scan: `walkdir` at depth 1, using directory-entry metadata (no per-file open) and a rayon `par_iter`, then a sort following the detected Explorer setting — [src-tauri/src/commands/file.rs L119-190](../../src-tauri/src/commands/file.rs).
- Startup prefetch: in `setup`, before the window and WebView2 exist, two threads start. One generates or looks up the startup image's thumbnail and preview; the other scans the folder. `get_startup_file` waits at most 150 ms for the thumbnail — [src-tauri/src/commands/startup.rs L1-139](../../src-tauri/src/commands/startup.rs); [src-tauri/src/lib.rs L55-66](../../src-tauri/src/lib.rs).
- IPC commands: 16 `invoke` handlers for folder listing, thumbnails, cache, window state/geometry and Open With — [src-tauri/src/lib.rs L221-239](../../src-tauri/src/lib.rs).

**Frontend side**
- Navigation (`navigateToImage`):
  - The view state is computed synchronously.
  - If `cache.preloaded` hits (it has a decoded `ImageBitmap`), the image shows immediately.
  - Otherwise, if a thumbnail exists, a stretched 20 px thumbnail is shown as a placeholder (`thumbnailDisplayed = true`).
  - Otherwise `data` is null and a loading spinner appears.

  Sources: [src/store/index.ts L384-500](../../src/store/index.ts); [PROJECT_SPEC.md L206-210](../../PROJECT_SPEC.md).
- The ImageViewer `loadImage` paths, after a 50 ms debounce (0 for fresh opens and thumbnail upgrades):
  1. Preview route: `fetch(previewSrc)` → `blob()` → `createImageBitmap` → `setBitmap(…, "preview")`.
  2. Full route (cold, no thumbnail): an off-DOM `new Image()` → `img.decode()`, then `retainElementAsBitmap` (`createImageBitmap(element)`).
  3. GIF: `<img>` only.

  Sources: [src/components/ImageViewer.tsx L88-153, L193-458](../../src/components/ImageViewer.tsx); [src/utils/bitmapLoader.ts L16-113](../../src/utils/bitmapLoader.ts); [src/utils/protocolLoader.ts L12-39](../../src/utils/protocolLoader.ts); [src/constants/timing.ts L8](../../src/constants/timing.ts).
- Paint: when a retained bitmap exists, a `<canvas>` sized to the bitmap gets `drawImage` in `useLayoutEffect`, and the canvas then owns its own copy of the pixels. Otherwise an `<img src=…>` is used. Either element is laid out at full natural size with CSS `translate/scale` (a preview canvas is scaled up by CSS) — [src/utils/canvasDraw.ts L1-17](../../src/utils/canvasDraw.ts); [src/components/ImageViewer.tsx L537-547, L703-769, L800-829](../../src/components/ImageViewer.tsx).
- Zoom upgrade: once zoom exceeds the preview density × 1.02, and after a 150 ms debounce, the original is fetched and decoded with `createImageBitmap` into the "full" tier, then the canvas is redrawn — [src/components/ImageViewer.tsx L460-523](../../src/components/ImageViewer.tsx); [src/constants/memory.ts L45-46](../../src/constants/memory.ts).
- Preloader (`useImagePreloader`):
  - Keeps decoded preview-tier `ImageBitmap`s for every thumbnail visible in the bar: radius `floor((innerWidth−40)/80)`, clamped to 4–48; ±23 at 1920 px and ±31 at 2560 px.
  - Allows 3 concurrent loads under a 500 MB budget, evicting farthest-first.
  - Keeps the full tier for the current image only.
  - Fills only after the current image shows at non-placeholder quality, and only for paths whose thumbnail (and therefore preview) exists.

  Sources: [src/hooks/useImagePreloader.ts L28-249](../../src/hooks/useImagePreloader.ts); [src/utils/preloadWindow.ts L18-55](../../src/utils/preloadWindow.ts); [src/constants/memory.ts L10, L36-43](../../src/constants/memory.ts).
- `bitmapCache` is a module-level `Map<path, {preview?, full?}>` with explicit `close()`, kept outside Zustand because "ImageBitmap objects are large mutable resources" — [src/utils/bitmapCache.ts L1-144](../../src/utils/bitmapCache.ts).
- The thumbnail strip renders `<img src="data:image/jpeg;base64,…">` — [src/components/ThumbnailBar.tsx L34-35](../../src/components/ThumbnailBar.tsx).
- State: one Zustand store (1,054 lines) holding navigation, view (zoom/pan/fit/centering), caches (thumbnail Map, preloaded Map, per-image view states), UI flags and the `resizeToImage` IPC choreography — [src/store/index.ts](../../src/store/index.ts).
- History: until 2026-08-16 the pipeline was "Rust full decode → re-encode (source format, JPEG default) → base64 → JSON IPC → data URL". It was replaced by the `spica-img` protocol — [docs/superpowers/plans/2026-08-16-image-protocol-pipeline.md L5-7](../../docs/superpowers/plans/2026-08-16-image-protocol-pipeline.md); [docs/superpowers/plans/2026-08-15-perf-measurement-harness.md L699](../../docs/superpowers/plans/2026-08-15-perf-measurement-harness.md).
- The onboarding architecture chapter still describes the base64 path, so it is outdated — [docs/onboarding/02-architecture.md](../../docs/onboarding/02-architecture.md).

### Inferences
- In the steady state, the hot navigation path is: Rust disk read of a ~0.3–1.5 MB preview JPEG → HTTP-like protocol hop into WebView2 → Chromium JPEG decode → `ImageBitmap` → canvas `drawImage` → CSS-scaled composite. In a native GPU UI, the last four steps would collapse into "Rust decode (or keep RGBA in memory) → GPU texture upload".
- Pixels are decoded in two places: Rust decodes each original once to build the preview, and Chromium decodes the preview JPEG (and the original on cold/zoom paths) again. A single-process native app could reuse the Rust decode and, if memory allows, keep RGBA or GPU textures directly.

### Gaps
- No measurement isolates the WebView-side protocol transfer cost (bytes crossing from the Rust handler into the renderer) from the decode. `fetch_decode` lumps serve, transfer and decode together, and only the Rust `serve` time (~9 ms) is measured separately.
- Canvas memory duplication (bitmap plus canvas backing store) and Chromium's own image-cache memory are not measured anywhere.

---

## Q3. Performance data: current metrics, targets, and where the latency comes from

### Takeaway
The committed baseline (2026-08-22, release build, N=7) meets every navigation target. NAV_visible has a median of 10 ms with hit_rate 1.0, NAV_rapid 11.4 ms, NAV_warm 16.3 ms and NAV_cold 62.1 ms. The costs that remain are all dominated by decoding a 20 MP JPEG:

| Path | Median |
|---|---|
| TTFI_cold | 465 ms |
| fetch_decode_cold | 381 ms |
| ZOOM_full | 422 ms |
| Rust thumbnail + preview generation | ~288 ms per 20 MP image |

Startup adds ~500 ms of WebView2 initialization, which Spica hides with parallel prefetch. Historically the WebView/IPC architecture was the dominant cost: base64 IPC took 71% of a 1.77 s TTFI, and Chromium's decoded-image cache eviction caused ~0.5 s "slow hits". Both were engineered away.

### Cited Findings
**Current baseline** (`bench-results/baseline.json`, gitSha 593a9ae, 2026-08-22T01:59:50Z, runs=7, corpora small/medium/large; large = 16 synthetic 5472×3648 q88 JPEGs, medium = 30 at 3264×2448) — [bench-results/baseline.json](../../bench-results/baseline.json); [e2e/scripts/generate-corpus.mjs L21-26](../../e2e/scripts/generate-corpus.mjs)

| Metric | Median ms | p95 ms | n | Notes |
|---|---|---|---|---|
| TTFI_cold (first paint, which is full tier) | 465.4 | 659.3 | 7 | fresh process + empty disk cache per sample |
| NAV_warm | 16.3 | 28.2 | 7 | preload hit |
| NAV_cold (redefined 2026-08-21: memory cold, disk warm → preview served) | 62.1 | 97.5 | 7 | |
| NAV_rapid | 11.4 | 25.2 | 84 | 12 steps × 7; hit_rate 1.0 |
| PLACEHOLDER_dur | 0 | 0 | 84 | |
| NAV_visible | 10.0 | 23.3 | 84 | non-monotonic sequence [5,2,9,1,12,7,3,14,6,11,0,8]; hit_rate 1.0; tiers {preview: 84} |
| PLACEHOLDER_dur_visible | 0 | 0 | 84 | |
| ZOOM_full (preview → full 20 MP decode) | 422.1 | 520.5 | 7 | |
| breakdown fetch_decode_cold (`src:set`→`decode:done`) | 381.0 | 562.6 | 7 | |
| fetch_decode_rapid_miss / _visible_miss | — | — | 0 | no misses |

- No startup (spawn→paint) metric and no memory metric are stored in `baseline.json`.
- The baseline has not been updated since 2026-08-22. Later commits, through 2026-09-26, only re-touched the file with the same content.
- A 2026-09-05 run gave TTFI_cold 519, NAV_rapid 19.8, NAV_visible 19.7 and fetch_decode_cold 481. These were attributed to machine drift, because a same-day control build showed the same values, and the baseline was deliberately left unchanged — [docs/superpowers/specs/2026-09-05-startup-latency-design.md §6.3](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md); `git log -- bench-results/baseline.json`.

**Targets**
- CLAUDE.md:
  - NAV_rapid median < 100 ms and PLACEHOLDER_dur median < 80 ms (or 0).
  - NAV_visible median < 100 ms, hit_rate = 1.0 and PLACEHOLDER_dur_visible p95 < 80 ms.
  - ZOOM_full is a monitor only (median ≤ 500 ms).
  - Improvement gate ≥ 10% on the median, plus regression, unit and e2e/visual gates. n=7 p95 equals the maximum, so the median is primary.

  Source: [CLAUDE.md "Performance changes"](../../CLAUDE.md).
- PROJECT_SPEC targets: startup < 500 ms to first image; image switch < 100 ms when preloaded; thumbnail generation < 50 ms each; memory < 500 MB; zoom/pan at ≥60 fps — [PROJECT_SPEC.md L533-539](../../PROJECT_SPEC.md).

**Startup timeline** (spawn-based, `e2e/scripts/profile-startup.mjs`, not part of the bench) — [docs/superpowers/specs/2026-09-05-startup-latency-design.md §2, §4.2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md)
- Before the fixes, `run()` → window + WebView2 created (`setup`) took 547 / 545 / 483 ms in scenarios A (16 images, 20 MP, cold), B (16 images, warm) and C (2000 images, cold). With a 4000-file cache (D2) it took 2617 ms, because the cache sweep competed for I/O.
- First paint took 1102 ms in A and 3800 ms in D2.
- After the 2026-09-05 changes (cumulative, alternating A/B runs):

  | Scenario | spawn → first paint | Tier |
  |---|---|---|
  | A (16 images, 20 MP, cold) | 1425 → 1031 ms | preview |
  | B (16 images, warm) | 1417 → 851 ms | preview |
  | D2 (2000 images, full cache) | 1218 → 591 ms | preview |

  - `open:request` → first paint dropped from 400–490 ms to 50–70 ms.
  - Estimated quiet-machine values are ~650 ms (A) and ~590 ms (D2).
  - Proposed STARTUP_paint targets: A < 700 ms, D2 < 1500 ms.
- WebView2 init alone is "~500ms" — [src-tauri/src/commands/startup.rs L3-7](../../src-tauri/src/commands/startup.rs). Release page load is ~85 ms after the window build — [src-tauri/src/commands/window.rs L671-676](../../src-tauri/src/commands/window.rs).
- The first launches of a freshly built exe are slowed by AV scanning: WebView2 init takes 0.9–2.5 s — [startup-latency-design §1](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md).

**History of the optimization cycles** (all release builds, same machine) — [docs/PERFORMANCE_AUTONOMY_PLAN.md §4 L142-146, §8 L270-309](../../docs/PERFORMANCE_AUTONOMY_PLAN.md)
1. **base64 IPC era** (08caaee, 2026-08-15):
   - TTFI_cold 1771.4 / 2106.6 ms; NAV_warm 162.0; NAV_cold 515.6.
   - Frontend breakdown: **ipc 1266.5 ms (71% of TTFI)**, browser decode 266.3 ms.
   - Rust `load_image` 1728.9 ms per 20 MP image: decode 294.9, **re-encode 1454.3 (84%)**, base64 6.8.
2. **`spica-img` custom protocol** (11c01ca, 2026-08-16): TTFI_cold 483.8; NAV_warm 23.1; NAV_cold 179.9; fetch_decode_cold 395.4.
3. **NAV_rapid profiling** (2026-08-16, n=84) reproduced the "~1 s" complaint: median 377–410 ms, hit_rate 0.71–0.81.
   - The largest class was **hit-slow**: 40/84 steps, median 495.6 ms.
   - 34 of those 40 had **no Rust serve** (the bytes came from the WebView2 HTTP cache). Open→`decode:done` was 459 ms, so the cost was **Chromium re-decoding the 20 MP JPEG** after its decoded-image cache had dropped it. The cache flipped between all-slow and mostly-fast runs.
   - Rust `serve` took median 8.9 / p95 18.7 ms (≈2% of miss cost), and serve contention was ruled out.

   Source: [docs/PERFORMANCE_NAV_RAPID_PHASE2_PROFILING.md §A–§E](../../docs/PERFORMANCE_NAV_RAPID_PHASE2_PROFILING.md).
4. **Explicit ImageBitmap window + canvas paint** (c4dc4d8): NAV_rapid 377.25 → 33.7 ms (−91%), p95 260.4, hit_rate 1.0, PLACEHOLDER p95 0. TTFI_cold 454.6 — [PERFORMANCE_AUTONOMY_PLAN §8 L301](../../docs/PERFORMANCE_AUTONOMY_PLAN.md).
5. **Preview tier, Phases 1–3** (52650ab → ab5b223 → 593a9ae):
   - NAV_visible 531.4 (Phase 1; 457.5 at the Phase 2 re-anchor) → **10.0 ms**, hit 0 → 1.0.
   - PLACEHOLDER_dur_visible 405.1 → 0.
   - ZOOM_full 0 → 422.1 ms, an accepted trade-off (D1).
   - Rust generation cost `thumb_preview` = 287.6 ms per 20 MP image: decode ~170–205, resize ~30–35 (after rayon; 57 → 30), encode ~37–45 (`jpeg-encoder`; the `image` crate's encoder took 96–120). Before the preview tier, thumbnail-only generation took 231.3 ms (1.24×).

   Sources: [PERFORMANCE_AUTONOMY_PLAN §2 L64, §8 L288-292](../../docs/PERFORMANCE_AUTONOMY_PLAN.md); [docs/superpowers/specs/2026-08-21-thumbnail-implies-cached-preview-tier-design.md §6.1 L103-104](../../docs/superpowers/specs/2026-08-21-thumbnail-implies-cached-preview-tier-design.md).
6. **Startup latency work** (2026-09-05), in commits e695fe3 … 8cf1c07:
   - Window born maximized (`create: false`).
   - Prefetch during WebView2 init.
   - Cache sweep made mtime-only and deferred 5 s. A 4000-file sweep previously cost up to ~2 s, and `get_cache_stats` ~1.9 s.
   - Debounces removed for fresh opens (−50 ms / −500 ms).
   - Scan without per-file opens: walk+meta for 2000 files went from 102/15 ms to 2.8/1.5 ms.
   - Thumbnail-bar virtualization plus batched cache lookups. For N=2000, the bar commit had taken 86–340 ms with ~10 ms per thumbnail re-render; after the change, `thumbgen` → 21st thumbnail went 117 → 71 → 31 ms.

   Source: [startup-latency-design §2-§4, §7.1](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md).

**Latency decomposition: what we can quantify** (20 MP 5472×3648 JPEG)
| Component | Measured cost | Source |
|---|---|---|
| Disk read + protocol serve of the original (Rust side) | median 8.9 ms / p95 18.7 | [NAV_RAPID_PHASE2_PROFILING §C-D](../../docs/PERFORMANCE_NAV_RAPID_PHASE2_PROFILING.md) |
| Chromium decode of the 20 MP original (fetch + decode) | 381 ms median (baseline); 340–450 ms; ~390 ms | [baseline.json](../../bench-results/baseline.json); [startup spec §2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md); [profiling §C](../../docs/PERFORMANCE_NAV_RAPID_PHASE2_PROFILING.md) |
| Rust decode of the same image (`image`/zune-jpeg) | ~170–205 ms (preview_decode); 294.9 ms under concurrent load (2026-08-16) | [PERFORMANCE_AUTONOMY_PLAN §8 L291, §4 L144](../../docs/PERFORMANCE_AUTONOMY_PLAN.md) |
| Rust resize 20 MP → screen box (Lanczos3, rayon) | ~30–35 ms | same |
| Rust JPEG encode of the preview (q85, 4:2:0) | ~37–45 ms | same |
| Preview fetch + browser decode (~1.7–3.1 MP JPEG) | estimated ~30–50 ms (serve ~9 + decode 20–30); "fetch 10 ms + decode 20–50 ms"; NAV_cold measured 62.1 ms end to end including placeholder and paint | [preview-tier spec §0 L20](../../docs/superpowers/specs/2026-08-21-thumbnail-implies-cached-preview-tier-design.md); [startup spec §3 W2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md); [baseline.json](../../bench-results/baseline.json) |
| Canvas paint from a retained bitmap | NAV_visible / NAV_rapid ≈ 10–11 ms median, which is roughly 1 frame plus double-rAF measurement | [baseline.json](../../bench-results/baseline.json); [ImageViewer.tsx L549-598](../../src/components/ImageViewer.tsx) |
| Browser downscale-on-decode (`createImageBitmap(blob,{resizeWidth})`) | not faster than a full decode (1.3× slower at 1/2 "high") | [startup spec §2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md); [e2e/scripts/experiment-decode.mjs](../../e2e/scripts/experiment-decode.mjs) |
| WebView2 creation at startup | ~480–550 ms (2.6 s under cache-sweep contention) | [startup spec §2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md) |
| Historical base64 IPC transfer | 1266.5 ms (71% of TTFI_cold) | [PERFORMANCE_AUTONOMY_PLAN §8 L307](../../docs/PERFORMANCE_AUTONOMY_PLAN.md) |
| React/DOM: thumbnail bar for N=2000 | commit 86–340 ms; ~10 ms per re-render (before virtualization) | [startup spec §2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md) |

- Measurement noise: machine-condition drift of +35–49% on decode-bound paths was seen several times and led to re-anchoring. NAV_warm clustered in narrow bands that shifted by ~15 ms, attributed to vsync quantization of the double-rAF paint mark — [PERFORMANCE_AUTONOMY_PLAN §8 L298-305](../../docs/PERFORMANCE_AUTONOMY_PLAN.md).
- "Paint" is approximated by a double `requestAnimationFrame` after the data change; there is no true present timestamp — [src/components/ImageViewer.tsx L549-598](../../src/components/ImageViewer.tsx).
- Memory: the only figures are design budgets. 500 MB of retained `ImageBitmap`s (20 MP RGBA ≈ 80 MB; a 1080p-box preview ≈ 7 MB; the visible window at 1920 px ≈ 48 × 7 MB ≈ 336 MB). Previews take 0.3–1.5 MB each on disk, capped at 2 GB — [src/constants/memory.ts L5-10](../../src/constants/memory.ts); [preview-tier spec §0, appendix](../../docs/superpowers/specs/2026-08-21-thumbnail-implies-cached-preview-tier-design.md); [src-tauri/src/commands/cache.rs L36-38](../../src-tauri/src/commands/cache.rs). A plan mentions WorkingSet as an optional PR note only — [docs/superpowers/plans/2026-08-22-preview-tier-phase3-frontend.md L236](../../docs/superpowers/plans/2026-08-22-preview-tier-phase3-frontend.md).

### Inferences
- What remains of today's latency splits as follows:
  - **Paths that hit retained bitmaps** (≈10–16 ms) are already close to frame-bound, so a native UI could only gain a few milliseconds there.
  - **Cold full-resolution paths** (TTFI_cold 465 ms, ZOOM_full 422 ms) are dominated by Chromium's 20 MP decode (~380–420 ms). Rust measured ~170–205 ms for the same decode, so a native pipeline decoding in Rust and uploading RGBA to the GPU could plausibly halve these paths. This is an extrapolation from the two decode measurements; no direct A/B exists.
  - **Preview misses** (NAV_cold 62 ms) are a mix of disk read (~9 ms), a 2–3 MP JPEG decode (20–50 ms) and paint. A native UI removes the protocol hop and the canvas/bitmap round-trip, but the 2–3 MP decode remains if previews stay disk-cached as JPEG.
- Costs that would remain in any architecture:
  - Rust thumbnail/preview generation (~288 ms per 20 MP image, decode-dominated). Only DCT-scaled decoding (libjpeg-turbo) or EXIF embedded thumbnails would cut it, and the startup spec already lists both as future work.
  - Folder scan and the Explorer COM probe (70–130 ms, overlapped).
  - Disk cache I/O.
- The startup cost of creating WebView2 (~500 ms) is purely architectural. A native GPUI window would not pay it, although GPU device/swapchain creation has its own (unmeasured here) cost.

### Gaps
- There is no stored measurement of process memory (WorkingSet / private bytes across the Spica process and the `msedgewebview2.exe` children), CPU usage, or installer/binary size.
- There is no frame-time or fps measurement for zoom/pan, despite the 60 fps target.
- `baseline.json` has no spawn-to-first-paint metric. STARTUP_paint/STARTUP_thumb1 exist only in the spec's manual `profile-startup` runs.
- The bench runs on the author's single Windows machine (2560×1440, NVMe). There is no CI performance data and no data from other GPUs/CPUs.

---

## Q4. Optimizations that exist to work around WebView/IPC limits (what native rendering could simplify)

### Takeaway
A large share of the code and design records exists only because pixels have to cross into, and be decoded inside, a separate Chromium (WebView2) process with its own uncontrollable caches and asynchronous compositor. The main examples are the custom protocol, the module-level ImageBitmap cache with canvas painting, JPEG re-encoding of previews for transfer, hide/reveal of the WebView at startup (W6), the maximize/restore cover window (W7), and IPC batching. Other optimizations would carry over in some form to any architecture: the preview tier itself, disk caching, prefetch, and scan/sweep I/O fixes.

### Cited Findings
**Clearly WebView/IPC-driven**
- **`spica-img` protocol**: it replaced base64-over-IPC, cutting TTFI_cold 1771 → 484 ms. It needs CORS headers because the page origin (`http://tauri.localhost`) differs from `http://spica-img.localhost`, and it passes metadata in custom HTTP headers (`X-Spica-Natural-*`) — [src-tauri/src/protocol.rs L1-18, L65, L142-152](../../src-tauri/src/protocol.rs); [PERFORMANCE_AUTONOMY_PLAN §8](../../docs/PERFORMANCE_AUTONOMY_PLAN.md).
- **Explicit `ImageBitmap` retention + `<canvas>` paint**: this exists because Chromium's renderer decoded-image cache "cannot hold 20MP×13" and drops decodes non-deterministically, which caused ~495 ms "slow hits". The canvas also keeps a second copy of the pixels ("the canvas owns its own backing pixels") — [docs/superpowers/specs/2026-08-16-nav-rapid-bitmap-window-design.md L1-30](../../docs/superpowers/specs/2026-08-16-nav-rapid-bitmap-window-design.md); [src/utils/bitmapCache.ts L8-14](../../src/utils/bitmapCache.ts); [src/utils/canvasDraw.ts L1-6](../../src/utils/canvasDraw.ts).
- **img-vs-canvas switching**: the element type changes between `<img>` and `<canvas>`, which has caused bugs. The centering fix (PR #271) and the W1 note say "`querySelector('.image-viewer img')` is null on a hit". The same element type change forces a memoized ref callback to avoid reallocating the canvas backing store on every mouse move — [docs/code-rationale.md §W1 L174-180](../../docs/code-rationale.md); [src/components/ImageViewer.tsx L703-737](../../src/components/ImageViewer.tsx); [docs/HANDOFF_IMAGE_CENTERING_FIX.md](../../docs/HANDOFF_IMAGE_CENTERING_FIX.md).
- **Preview JPEG re-encode (q85, 4:2:0, ICC re-attach, alpha flattened to black)**: the browser only accepts encoded images, and its downscale-on-decode is not faster. Rust therefore produces an encoded preview that the WebView decodes a second time — [src-tauri/src/utils/preview.rs L121-212](../../src-tauri/src/utils/preview.rs); [startup spec §2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md). The preview-tier spec rejected a frontend-only `createImageBitmap(..., {resizeWidth})` approach because a miss would still cost the ~390 ms full decode — [preview-tier spec §4 案B](../../docs/superpowers/specs/2026-08-21-thumbnail-implies-cached-preview-tier-design.md).
- **Base64 thumbnails in JSON / data URLs** (thumbnails cached as base64 strings inside JSON files, sent over IPC, rendered as `data:` URLs) plus **batched lookups** (`get_cached_thumbnails`, 100 per call) to cut IPC round-trips and React re-renders — [src-tauri/src/commands/cache.rs L9-24, L434-455](../../src-tauri/src/commands/cache.rs); [src/constants/timing.ts L42-47](../../src/constants/timing.ts); [src/components/ThumbnailBar.tsx L34-35](../../src/components/ThumbnailBar.tsx).
- **Startup prefetch during WebView2 init (~500 ms)**: it exists to hide WebView2 creation and page load (thumbnail, preview and folder scan start before the WebView exists). It includes a 150 ms bounded wait in `get_startup_file` and one-shot static slots — [src-tauri/src/commands/startup.rs L1-41, L131-152](../../src-tauri/src/commands/startup.rs).
- **W6: hide WebView2 until page load**. Chromium's dark-theme about:blank (#121212) flashed for ~3 frames. The fix is best effort ("nothing serializes the two"), with a 10 s fallback reveal — [docs/code-rationale.md §W6](../../docs/code-rationale.md); [src-tauri/src/commands/window.rs L660-725](../../src-tauri/src/commands/window.rs).
- **W7: cover window for maximize/restore** (771 non-test lines in `window_transition.rs`).
  - Why it is needed: DWM composites the new window rect at the next vblank, but the WebView2 (separate Chromium process) frame for the new size arrives one frame later. The stale frame is shown at the new origin.
  - The fix: subclass `WM_WINDOWPOSCHANGING`, `BitBlt` the screen into a layered owned popup, and have the frontend signal "painted" two rAFs after sizes match. Capture costs 15–54 ms, with outliers up to 622 ms.
  - The doc states this is "the kind of problem that does not occur if drawing is synchronous in the same process as the window, as in Picasa" (翻訳: 「Picasa のように描画が窓と同じプロセスで同期していれば起きない種類の問題」).
  - A child-HWND cover was rejected because WebView2 content is a DirectComposition visual composited above GDI siblings.

  Sources: [docs/code-rationale.md §W7 L532-659](../../docs/code-rationale.md); [src-tauri/src/commands/window_transition.rs L1-7](../../src-tauri/src/commands/window_transition.rs); [src/hooks/useWindowTransition.ts](../../src/hooks/useWindowTransition.ts).
- **Window state via IPC round-trips**: Tauri 2 has no maximize event (the `tauri://maximize` listener in `useWindowState` never fires). The store learns the state through `tauri://resize` → `get_window_state` IPC, which caused a two-step 40 px jump. W7's `window-transition` event was added partly to push the state before the round-trip completes, and only the latest response is applied — [docs/code-rationale.md §W1 L248-255, §W7](../../docs/code-rationale.md); [src/hooks/useWindowState.ts L21-52](../../src/hooks/useWindowState.ts).
- **Coordinate conversion CSS px ↔ physical px**: resizing to the image needs the frontend's CSS-px client box to be converted by Rust using `scale_factor` and the measured frame offsets — [docs/code-rationale.md §W1 L181-187](../../docs/code-rationale.md).
- **Perf instrumentation split across two processes**: Rust stderr JSON and the JS `window.__PERF__` array are aligned offline through `performance.timeOrigin` (skew 0.8 ms), and paint is approximated by double-rAF — [src/utils/perf.ts L1-56](../../src/utils/perf.ts); [src-tauri/src/utils/perf.rs L70-78](../../src-tauri/src/utils/perf.rs); [docs/PERFORMANCE_NAV_RAPID_PHASE2_PROFILING.md L5](../../docs/PERFORMANCE_NAV_RAPID_PHASE2_PROFILING.md).

**Needed in any architecture (but simpler without a WebView)**
- **Preview tier as a concept**: Picasa-style screen-resolution previews keep the visible-range memory within budget (48 × 80 MB ≈ 3.8 GB at full resolution is impossible) and cut a miss from ~390 to ~40 ms. The spec frames it as "the same structure as Picasa" — [preview-tier spec §0, §4 案A](../../docs/superpowers/specs/2026-08-21-thumbnail-implies-cached-preview-tier-design.md).
- **Disk cache, mtime freshness checks, sweep fixes, scan without per-file opens, Explorer probe overlap**: these are OS/I/O issues (AV hooks, `fs::metadata` opening handles on Windows) — [src-tauri/src/commands/file.rs L130-149](../../src-tauri/src/commands/file.rs); [src-tauri/src/commands/cache.rs L297-372](../../src-tauri/src/commands/cache.rs).
- **W1/W3/W5 window placement fixes**: these are tao/Win32/Explorer behaviours. W5 is triggered by a first show via `SW_MAXIMIZE`, and tao drops negative positions. They would need re-validation against whatever window layer GPUI uses — [docs/code-rationale.md §W1, §W3, §W5](../../docs/code-rationale.md).

### Inferences
- In a single-process native GPU UI:
  - Could be removed or collapsed: the protocol, CORS/header metadata, base64 thumbnails, ImageBitmap/canvas duplication, W6, most of W7, the IPC window-state round-trips and the two-process perf alignment.
  - The preview tier could hold Rust-decoded RGBA, or GPU textures directly, with no JPEG decode in a second process.
  - Disk-cached previews would still be JPEG-encoded and decoded on a cold start, so per-image encode (~40 ms) and decode costs survive wherever persistence is wanted.
- W7 is the clearest case of a cost that native rendering eliminates by construction, because frame presentation becomes synchronous with window geometry. This depends on how the GPUI Windows backend presents frames, which this repo cannot verify.

### Gaps
- The repository has no measurement of how much of `fetch_decode` is the protocol/IPC transfer into the renderer versus pure decode, beyond the Rust-side serve time.
- No experiment exists of a native decode-to-texture path for comparison.

---

## Q5. Test/quality infrastructure tied to the web stack; code size; reusable Rust

### Takeaway
The frontend is about 5.0k lines of production TS/TSX plus 614 lines of CSS, with ~8.8k lines of Vitest tests (~451 cases). The e2e/bench harness is ~4.3k lines of WebdriverIO code that drives the WebView through an embedded WebDriver server and DOM/`window` hooks. All of it is web-stack-specific and would need to be rewritten. The Rust backend is ~4.05k production lines plus ~2.46k test lines (150 tests). Roughly half of it is the image/cache/scan/sort/shell logic, which is reusable almost as-is. The rest is Tauri plumbing or WebView-specific window work.

### Cited Findings
**Line counts** (`wc -l`, including comments and blank lines; Rust split at the first `#[cfg(test)]`) — measured from the repo files listed:
- `src/`: 14,935 lines total.
  - Production TS/TSX: 5,537, of which ~533 are test-support (`testUtils.tsx` 253, `testFactories.ts` 172, `testHooks.ts` 108).
  - Tests: 8,784.
  - CSS: 614 ([src/App.css](../../src/App.css)).
  - Largest production files: `store/index.ts` 1,054; `ImageViewer.tsx` 845; `useThumbnailGenerator.ts` 377; `useImagePreloader.ts` 325; `ThumbnailBar.tsx` 257.
- `src-tauri/src`: 6,512 lines total, of which ~4,054 are production.
  - `window.rs` 860 + 369 test; `window_transition.rs` 771 + 113 test; `cache.rs` 513 + 305; `file.rs` 499 + 717; `explorer_sort.rs` 340 + 127; `preview.rs` 269 + 273; `lib.rs` 251; `protocol.rs` 153 + 125; `startup.rs` 153 + 44; `perf.rs` 128 + 87; `natural_sort.rs` 71 + 53; `image.rs` 30 + 85; `test_utils.rs` 160.
- `e2e/`: 4,335 lines. Specs: smoke, centering, preview, preview-display, zoom, visual, window-fit, plus the `bench.perf.ts` and `ttfi-cold.perf.ts` benchmarks. 31 e2e `it` cases.
- `scripts/`: 1,795 lines (PowerShell diagnostics, icon/SVG builders, comment verifier).
- `tokei`, `cloc` and `scc` were not installed, so these are raw `wc -l` counts.

**Web-stack-dependent tooling**
- Unit tests: Vitest with jsdom and Testing Library. jsdom has no 2D context or ImageBitmap, so modules such as `canvasDraw` exist partly so they can be mocked — [package.json](../../package.json); [src/utils/canvasDraw.ts L1-6](../../src/utils/canvasDraw.ts); [src/utils/protocolLoader.ts L5-6](../../src/utils/protocolLoader.ts).
- E2E, bench and visual gate:
  - WebdriverIO with `@wdio/tauri-service` in the "embedded" provider, which compiles a W3C WebDriver server into the app under the `e2e` cargo feature (`tauri-plugin-wdio-webdriver`).
  - Tests drive the app through `window.__SPICA_TEST__` hooks and read `window.__PERF__` marks via `browser.execute`.
  - The visual gate checks screenshots with `sharp` and DOM attributes such as `data-natural-width` and `data-tier`.

  Sources: [e2e/wdio.conf.ts](../../e2e/wdio.conf.ts); [src-tauri/Cargo.toml `[features] e2e`](../../src-tauri/Cargo.toml); [src/utils/testHooks.ts](../../src/utils/testHooks.ts); [e2e/specs/visual.e2e.ts L1-40](../../e2e/specs/visual.e2e.ts).
- Bench orchestration launches a fresh app process per TTFI_cold sample and wipes `%APPDATA%\SpicaPhotoViewer\cache`. It requires the Windows release `.exe` — [e2e/scripts/run-bench.mjs](../../e2e/scripts/run-bench.mjs).
- CI runs only on `ubuntu-latest`: type-check, type-check:test, oxlint, oxfmt, vitest, cargo fmt, clippy `-D warnings` and `cargo test --lib`. The e2e, bench and visual gates run manually on the author's Windows machine — [.github/workflows/ci.yml](../../.github/workflows/ci.yml); [CLAUDE.md](../../CLAUDE.md).
- Lint and format use oxlint/oxfmt with comment-policy tooling (`verify:comments`, which uses esbuild for TS) — [CLAUDE.md](../../CLAUDE.md); [package.json](../../package.json).

**Rust reuse assessment** (based on reading the code)
- Pure Rust with no WebView coupling. Only the `#[tauri::command]` wrappers and `tauri::async_runtime::spawn_blocking` would change:
  - `utils/preview.rs` (269 lines): decode, orientation, ICC, resize, encode.
  - `utils/image.rs` (30), `utils/natural_sort.rs` (71), `utils/perf.rs` (128).
  - `commands/cache.rs` (513): disk cache, sweep, stats.
  - `commands/explorer_sort.rs` (340): COM sort detection.
  - Most of `commands/file.rs` (499): scan, sort, `generate_and_cache`, Open With.
  - `commands/startup.rs` (153): prefetch slots.
  - Together this is ≈2,000 production lines, plus most of the ~2.2k lines of tests in those modules.

  Sources: [src-tauri/src/commands/cache.rs L416-512](../../src-tauri/src/commands/cache.rs); [src-tauri/src/commands/file.rs L98-117, L328-344](../../src-tauri/src/commands/file.rs).
- Tauri/WebView-bound:
  - `lib.rs` (Tauri builder, protocol registration, page-load hooks; 251).
  - `protocol.rs` (153).
  - W6 hide/reveal webview and the `tauri::WebviewWindow` plumbing in `window.rs`.
  - `window_transition.rs` (771), which exists only because of WebView2's asynchronous compositing.
  - `window.rs`'s pure geometry helpers and Win32 `native` module (W1/W3/W5) take a `tauri::WebviewWindow` → HWND but are otherwise framework-independent.

  Sources: [src-tauri/src/commands/window.rs L53-227, L330-340, L660-725](../../src-tauri/src/commands/window.rs); [src-tauri/src/commands/window_transition.rs L137-166](../../src-tauri/src/commands/window_transition.rs).
- Frontend logic that would need porting to Rust (not reusable):
  - Zustand store: navigation, fit/centre math, pointer-anchored zoom, view-state map, `resizeToImage` choreography.
  - The preloader scheduler (window computation, budget, abort/supersession handling).
  - The thumbnail generator queue.
  - Thumbnail-bar gestures and visibility state machine.
  - Keyboard map, About/welcome overlays, CSS transitions.

  Sources: [src/store/index.ts](../../src/store/index.ts); [src/hooks/useImagePreloader.ts](../../src/hooks/useImagePreloader.ts); [src/hooks/useThumbnailGenerator.ts](../../src/hooks/useThumbnailGenerator.ts); [src/utils/thumbnailBarGesture.ts](../../src/utils/thumbnailBarGesture.ts).

### Inferences
- About 50% of production Rust carries over almost unchanged. Window code (W1/W3/W5) is partially reusable if the GPUI window exposes an HWND. Roughly 1–1.2k lines (protocol, W6, W7, Tauri wiring) would be deleted rather than ported.
- The ~5k lines of TS logic and ~8.8k lines of Vitest specs encode many subtle behaviours (Z1 anchoring, W1 layout rules, preloader invariants I1–I4). They are effectively the executable specification a rewrite must match.
- The entire measurement and e2e harness (~4.3k lines plus the `__PERF__`/test-hook design) would have to be rebuilt around a different automation surface. GPUI does not expose WebDriver, and that tooling question is outside this repo.

### Gaps
- No coverage reports are committed, so the share of behaviour under test is unknown.
- Comment-only lines were not separated from code lines in these counts.

---

## Q6. Existing repository documents on alternative UI frameworks / native rendering / WebView limits

### Takeaway
No document proposes or evaluates GPUI, egui, iced, Slint, wgpu, WinUI or any other UI framework. The repository does document WebView2's limits in detail in the context of specific workarounds (W6, W7, renderer decode cache, browser decode speed, startup init cost). W7 explicitly contrasts this with Picasa's same-process synchronous drawing.

### Cited Findings
- A grep for `gpui|egui|iced|slint|wgpu|direct2d|direct3d|winui|wpf|electron|ネイティブ` in docs, PROJECT_SPEC, README and CLAUDE.md found only unrelated mentions: "native file dialog", "Rust native" in the onboarding diagram, and native dependencies for libjpeg-turbo — [docs/onboarding/02-architecture.md L23](../../docs/onboarding/02-architecture.md); [docs/onboarding/04-tauri-basics.md L144](../../docs/onboarding/04-tauri-basics.md); [startup spec §3](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md).
- WebView limit statements on record:
  - Renderer decoded-image cache: "renderer のデコード済みキャッシュは 20MP×13 枚を保持できず run 単位で振動する" (the renderer's decoded cache cannot hold 13 images of 20 MP and oscillates from run to run) — [nav-rapid-bitmap-window-design L4](../../docs/superpowers/specs/2026-08-16-nav-rapid-bitmap-window-design.md).
  - Browser downscale-on-decode is not faster — [startup spec §2](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md).
  - WebView2 init (~500 ms) — [src-tauri/src/commands/startup.rs L3-4](../../src-tauri/src/commands/startup.rs).
  - about:blank dark flash — [docs/code-rationale.md §W6](../../docs/code-rationale.md).
  - Stale frame on resize, "Picasa のように描画が窓と同じプロセスで同期していれば起きない" (would not happen if drawing were synchronous in the window's process, as in Picasa) — [docs/code-rationale.md §W7 L543-553](../../docs/code-rationale.md).
  - DirectComposition visuals cannot be covered by sibling child HWNDs — [§W7 L646-648](../../docs/code-rationale.md).
  - No Tauri maximize event — [§W7](../../docs/code-rationale.md).
- The only alternative-technology idea recorded for decode speed is libjpeg-turbo DCT-scaled decoding (`turbojpeg`/`mozjpeg` crate, "1/2 で ~1/4 のコスト" (about 1/4 the cost at 1/2 scale)). It was deferred because of the native dependency and build time. EXIF embedded thumbnails are a second idea — [startup spec §3 table, §7.8](../../docs/superpowers/specs/2026-09-05-startup-latency-design.md).
- PROJECT_SPEC "Known Limitations" #2 lists passive-event-listener console warnings, a web-stack artefact — [PROJECT_SPEC.md L612](../../PROJECT_SPEC.md).
- The Performance Autonomy Plan frames the project goal as matching Picasa's speed: "Picasa Photo Viewer と比較して現状 Spica が遅い" (Spica is currently slow compared with Picasa) — [docs/PERFORMANCE_AUTONOMY_PLAN.md §0 L11-16](../../docs/PERFORMANCE_AUTONOMY_PLAN.md).

### Inferences
- The project's own records make the case that several remaining complexities stem from the out-of-process, asynchronous WebView2 renderer: W6, W7, the bitmap/canvas cache, the protocol and the startup prefetch. They are the strongest repository-internal evidence for a native-rendering motive.
- No one has yet weighed the cost of rewriting the ~5k-line UI layer and ~13k lines of web-stack tests and harness against those benefits.

### Gaps
- There are no recorded user complaints or issues about memory use, binary size or GPU usage. The recorded complaints are about latency (open, navigation, placeholder visibility, startup) and visual glitches (flash, stale frames, z-order).
- Issue/PR discussions on GitHub were not consulted (out of scope: repository-only analysis).
