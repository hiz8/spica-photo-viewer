# Rune (anomalyco/rune) feature fit for a Spica rebuild on Windows (as of 2026-12-20)

Scope and provenance:
- **Rune** here means only `anomalyco/rune` (README title "Rune", About text "Rune: Native UI framework"). It is not the Rune scripting language for Rust (`rune-rs/rune`).
- Rune source was read from a shallow clone at **HEAD `f89a243c4c26616d73d5c2773ac441ced71c4ae3` (2026-12-20 11:02 +1100, branch `dev`)**. All Rune links below are pinned to that commit, written `R/<path>` = `https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/<path>`. The clone is shallow (50 commits), so per-file "last changed" dates were not available. Every file was read as it is at HEAD.
- The OpenCode desktop app (the real-world Rune app) was read from a sparse clone of `anomalyco/opencode` at **HEAD `748a86ceb73ba524a47c5334b8ccfa1f25358545` (2026-12-20 01:15 +0100)**, `packages/desktop`. Links are written `OC/<path>` = `https://github.com/anomalyco/opencode/blob/748a86ceb73ba524a47c5334b8ccfa1f25358545/packages/desktop/<path>`.
- Spica facts come from the earlier notes [spica_current_state.md](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md) (repo HEAD `52b4587`) and from repo paths given relative to this file (`../../` = repo root).
- Nothing was built or executed from the cloned repositories. All Rune statements come from its docs and source comments, not from running it.

---

## Q0. What Rune is, and is desktop development possible with it?

### Takeaway
Rune is a **native, GPU-rendered Rust UI framework** for macOS, Windows, Linux, iOS, Android and the web. It is not a terminal UI and not a WebView wrapper. It has its own first-party windowing (a Win32 backend on Windows), D3D12 rendering via wgpu, its own text, layout and animation engines, and a headless agent/test toolchain. Desktop development on Windows is clearly possible: OpenCode Desktop v2.6.0 (2026-12-17) replaced Electron with a Rune app and ships a Windows x64/arm64 setup EXE. However, Rune is **pre-release**: there are no tagged releases, consumers pin a git rev of `dev`, the code churns very fast, and the project does not accept pull requests.

### Cited Findings
**Identity**
- README: "A native GPU-rendered Rust UI framework for macOS, Windows, Linux, iOS, Android and the web, with its own renderer, text, layout and springs. Every app can run headless, so an agent can render to PNG, dump the element tree and drive it with scripted input." — [R/README.md L1-5](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md)
- UI code is plain Rust: `fn view(s: &State, cx: &mut Cx<State>) -> El` builder trees (`col()`, `row()`, `el()`, `text()`) with `.on_press(|s: &mut State| …)` handlers — [R/README.md code sample](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md); [R/crates/rune/README.md §Views, state, and background work L86-107](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- Windows windowing is first-party: "First-party Win32 windowing backend replacing vendored `winit` on Windows (all 6 platforms now host directly without `winit`)" — [R/crates/rune/Cargo.toml L581-584](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/Cargo.toml).
  - Internally the crate is still aliased as `winit` (`extern crate rune_window as winit;`) — [R/crates/rune/src/lib.rs L20](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/src/lib.rs).
  - Its Win32 backend is ~11.9k lines — `wc -l crates/rune-window/src/win32/*.rs` on the clone.
- GPU backend on Windows is wgpu D3D12 with a WARP software fallback. Windows ships precompiled DXBC uber-shaders — [R/ARCHITECTURE.md §GPU backends L141-146, §Shaders](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).
- Frame model: a single UI thread runs input, view, layout, animation sampling and instance painting. Image decode, `rune::task::spawn` jobs, media decode and GPU prewarm run on worker threads — [R/ARCHITECTURE.md §Single-thread frame model L72-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).
- The workspace has ~100 crates (`ls crates`), including `rune-win32` and `rune-win-com` (own Win32/COM bindings), `rune-jpeg`, `rune-webp` and `rune-codecs` (own decoders), `rune-update`, `rune-cli`, `rune-a11y` and `rune-headless` — [R/ARCHITECTURE.md §Workspace crates](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).

**Real-world use (OpenCode)**
- OpenCode v2.6.0 changelog (Dec 17, 2026): "OpenCode Desktop and the embedded Web UI now run on Rune instead of Electron and SolidJS". It claims "Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers" and "zero Chromium at launch". Desktop requires Windows 10 1803+ — [opencode.ai/changelog/v2.6.0](https://opencode.ai/changelog/v2.6.0). These are vendor claims and were not verified here.
- The switch-over PR "delete electron and welcome opencode rune" (#70567, opened 2026-12-13, merged) removed the Electron `packages/desktop` and SolidJS packages. It paused desktop release jobs "until the unified Rune desktop release workflow lands" — [anomalyco/opencode#70567](https://github.com/anomalyco/opencode/pull/70567).
- OpenCode (Rune) README: "OpenCode Desktop, rewritten from scratch in Rust on Rune". Windows downloads are "x64 setup · arm64 setup" EXEs that "auto-update in the background" — [OC/README.md](https://github.com/anomalyco/opencode/blob/748a86ceb73ba524a47c5334b8ccfa1f25358545/packages/desktop/README.md).

**Maturity signals**
- "Rune is pre-release. Pin a rev of `dev`; `dev` is never rewritten" — [R/README.md §Add it](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md). "Rune has no releases yet; consumers pin `dev` revs" — [R/CHANGELOG.md L1-4](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md). Development snapshots `0.0.0-dev.N` are published to crates.io as `rune-ui` — [R/README.md §Development builds on crates.io](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md).
- "We don't take pull requests. Have your agent open an issue … our agents usually turn it around fast." — [R/README.md §Contributing](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md)
- GitHub page (fetched 2026-12-20): 12.9k stars, 580 forks, 8,835 commits on `dev`, 67 open issues, 23 open PRs, MIT licence, no releases listed — [github.com/anomalyco/rune](https://github.com/anomalyco/rune).
- Churn: the 50 most recent commits span 2026-12-20 01:12 → 11:02 (+1100), about 10 hours. 49 are by one author and 1 by a bot — `git log` on the clone.
- The toolchain is pinned to Rust `1.99.1` — [R/rust-toolchain.toml](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/rust-toolchain.toml).
- The Electron-parity docs and demo come from an issue opened only on 2026-12-10 (#5273, "Docs + demo: moving an Electron app to Rune") — [anomalyco/rune#5273](https://github.com/anomalyco/rune/issues/5273).

### Inferences
- Rune fits Spica's category (a native Rust desktop app with a Rust backend) far better than a terminal approach would. It is the same kind of candidate as GPUI, but with much more out-of-the-box desktop OS integration and test tooling.
- Its maturity profile is the main risk: no semver, roughly 5 commits an hour, and a single dominant author. API stability for a long-lived small project like Spica would depend on pinning a rev and doing periodic, possibly painful bumps. The CLI even ships `rune pins sync` / `rune check` for exactly this, which suggests bumps are routine work ([R/crates/rune-cli/README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-cli/README.md)).

### Gaps
- No independent (non-Anomaly) production Windows app built on Rune was found. OpenCode is first-party.
- The repository creation date was not obtained: the GitHub REST API was blocked for this repo in this session, and the clone is shallow.

---

## Q1. Windowing on Windows (creation, chrome, fullscreen, resize/move, maximise, DPI, HWND, transparency)

### Takeaway
Most of what Spica needs is built in: open maximized, F11 borderless fullscreen, maximise/restore toggle, programmatic resize and move, custom or borderless chrome, per-monitor-v2 DPI, transparency and Mica. Rune also builds in a DWM-cloak "show only once the first frame is ready" path that covers the problem class of Spica's W6. However, its `set_window_frame` **clamps to the display work area**, while Spica's W1 explicitly does not clamp and uses `SetWindowPlacement`. The only route to the HWND is `#[doc(hidden)]`. W1/W3/W5-style Win32 fixes would therefore need an unofficial escape hatch, plus re-validation against Rune's own show/activation sequence.

### Cited Findings
**Launch and fullscreen**
- **Open maximized**: `App::maximized(true)` — "Open the window maximized, as a window saved maximized reopens"; `App::full_screen(true)` also exists — [R/crates/rune-host/src/app/options/window_policy.rs L295-309](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/app/options/window_policy.rs).
- **First show is cloaked**: "Windows opens it hidden, then shows it cloaked until its first frame lands (`Cloak`), so it never comes on screen empty. The show doesn't activate it: the cloak does as it lifts" — [R/crates/rune-host/src/window/host/create/plan.rs L171-177](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/host/create/plan.rs).
  - The module explains the cause: DWM paints the empty client area white for a frame or more. It cloaks with `DWMWA_CLOAK` + `DWMWA_TRANSITIONS_FORCEDISABLED` for fullscreen toggles, and defers activation because starting TSF costs "about 7,500 µs on the UI thread" — [R/crates/rune-host/src/platform/win32/cloak.rs L1-11](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/platform/win32/cloak.rs).
  - Maximized and fullscreen opens are also cloaked ("Maximizing (or full screen) shows a window: cloaked, so it shows only with its frame") — [R/crates/rune-host/src/window/win32/cpu_frame.rs L538](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/win32/cpu_frame.rs).
- **CPU-first start**: opaque Windows windows paint frame 1 on a CPU painter while the GPU initialises in the background (`CpuFirst::Auto`) — [R/crates/rune/README.md §Launching fast L384-400](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- **Fullscreen**: `Tx::toggle_full_screen` / `Tx::set_full_screen`: "on Windows and Linux a borderless window over its display". State is read via `Cx::is_full_screen`, which flips on OS confirmation on Windows — [R/crates/rune-el/src/el/tx/window.rs L107-141](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs).
  - Latest changelog: "Windows: borderless fullscreen now covers the taskbar and clears `WS_MAXIMIZE` when entered from maximized" — [R/CHANGELOG.md §dev](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md).

**Maximise, resize and move**
- `Tx::toggle_maximized()` exists; the confirmed state comes from `Cx::is_maximized` / `Tx::window_maximized()`, never flipped optimistically — [R/crates/rune-el/src/el/tx/window.rs L99-105, L700-716](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs). There are also `App::on_window_geometry` (applied size, scale, maximized/fullscreen state) and `App::on_placement` (placement whenever it moves, resizes, changes scale, or enters or leaves maximized/minimized/fullscreen) — [R/docs/api-index.md L1894, L1918](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md).
- `Tx::resize_window` / `resize_window_instant` and `Tx::set_window_frame([x,y,w,h])`: "Negative x/y coordinates are valid for secondary displays … Size and position are **clamped to the target display's usable work area**". On Windows it "applies atomically (`SetWindowPos`)" — [R/crates/rune-el/src/el/tx/window.rs L530-584](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs).
  - Spica's W1 does "no clamping" and uses `SetWindowPlacement` with DWM transitions disabled — [spica_current_state.md Q1 "Window behaviour"](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md); [../../docs/code-rationale.md §W1](../../docs/code-rationale.md).

**HWND access and Win32 hooks**
- The low-level `rune_window::Window` implements `raw_window_handle::HasWindowHandle` and the Windows extension trait `WindowExtWindows::win32_hwnd()` — [R/crates/rune-window/src/window.rs L489](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/window.rs); [R/crates/rune-window/src/platform/windows.rs L207-263](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/platform/windows.rs).
  - The same trait has many Win32 message hooks (`set_win32_chrome_hook`, `set_win32_resize_modal_hook`, `set_win32_overlay_hook`, …), but those are internal plumbing.
- From app code, the native window is reachable only through `WindowHandle::native_window()` / `window()`, both marked `#[doc(hidden)]` — [R/crates/rune-host/src/window/handle.rs L464-466](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/handle.rs).
  - The generated public API index has no HWND/raw-handle accessor. The only HWND mention is `El::native_view` for hosting a child HWND — [R/docs/api-index.md L523](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md) (grep for `hwnd|raw_window|native_window`).
- Rune's own Win32 show logic plans `ShowWindow` transitions explicitly and installs a "`WH_CBT` non-activating maximize guard" — [R/crates/rune-window/src/win32/show_plan.rs L1-40](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/win32/show_plan.rs).
  - Spica's W3 (Explorer rising above Spica in 36/70 launches with `SW_MAXIMIZE`) and W5 (`WH_CALLWNDPROC` placement on `WM_CREATE`) sit at exactly this layer — [spica_current_state.md Q1](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

**Chrome, DPI, transparency, multi-monitor**
- Custom or frameless chrome: `App::titlebar`, `WindowOptions::borderless`, `El::window_drag`, `El::window_resize` ("Custom titlebar keeps Windows resize edges, Aero Snap, and snap layouts") — [R/ELECTRON.md L52](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Windows-only options: `exclude_from_capture`, `no_activate`, `tool_window`, `skip_taskbar`, `undecorated_shadow`, and DWM border, caption and corner colours — [R/crates/rune-host/src/window/spec/options/windows.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/spec/options/windows.rs); [R/crates/rune-window/src/platform/windows.rs L172-204](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/platform/windows.rs).
- Per-monitor DPI: the Win32 backend uses `DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2` — [R/crates/rune-window/src/win32/dpi.rs L14](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/win32/dpi.rs).
- Placement persistence uses "physical desktop pixels + `restore` rect on Windows" — [R/ELECTRON.md L53](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Transparency and backdrops: `Tx::set_window_transparent`, `Tx::set_window_opacity`, `WindowBackdrop`, and Mica/Acrylic on Windows 11 (`windows-system-material` feature) — [R/crates/rune-el/src/el/tx/window.rs L204-260](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs); [R/crates/rune/README.md §Motion, rendering, and materials](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- Multi-monitor: `WindowHandle::display()` and `scale()`; `rune_window::Window::current_monitor` / `available_monitors` — [R/crates/rune-host/src/window/handle.rs L492-527](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/handle.rs); [R/crates/rune-window/src/window.rs L482-486](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/window.rs).

**Presentation model (relevant to Spica's W7)**
- Windows presentation goes through DirectComposition (`DxgiFromVisual`, flip model).
- A synchronized-resize path exists only for interactive **border drags** (`WM_ENTERSIZEMOVE` → `WM_EXITSIZEMOVE`). It uses a D3D11 copy-model swap chain presented in `WM_PAINT`, and its own docs call it "disabled (the default today)". It does nothing for windows that are transparent, on WARP, or still in CPU-first handover — [R/crates/rune-host/src/window/resize_sync.rs L1-70](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/resize_sync.rs).

### Inferences
- **W6-class problem (flash before first paint)**: Rune handles this in the framework (cloaked first show). Spica's W6 workaround code would go away.
- **W7-class problem (stale frame at the new origin after programmatic maximize/restore)**: not clearly solved.
  - Rune also presents asynchronously through DirectComposition, the same class of compositor path the W7 note blames.
  - Its cloak covers first show and fullscreen toggles, but no maximize/restore-specific handling was found.
  - Whether a Rune frame for the new size lands in the same DWM frame as the geometry change is **unknown**, and would need a W7-style capture test. Being in-process removes the cross-process lag, but not DWM's asynchrony.
- **W1 (shrink to image, keep position, no clamp)**: needs either a Rune feature request (an unclamped frame / `SetWindowPlacement`) or the doc-hidden `native_window()` → `win32_hwnd()` escape hatch, followed by Spica's existing `SetWindowPlacement` code. A sturdier fallback that touches no Rune internals is `EnumThreadWindows(GetCurrentThreadId())` on the UI thread.
- **W3/W5**: Rune's launch sequence (hidden → cloaked non-activating show → activate when the cloak lifts, plus its own `WH_CBT` guard) differs from tao's. It may avoid, change or re-introduce Spica's z-order and placement bugs. All of them must be re-measured. Spica's hook-based fixes might also conflict with Rune's own hooks.

### Gaps
- No Rune documentation on z-order when launched from Explorer (the W3 scenario) was found.
- No documentation on frame/geometry sync for programmatic maximize/restore on Windows was found.
- The resize-sync doc contradicts itself on whether `ResizeSync::Auto` is effectively on for Windows ("Defaults to `ResizeSync::Auto`" versus "disabled (the default today)").

---

## Q2. Input (keyboard, wheel zoom at the pointer, drag-pan, gestures/flicks, cursors, IME)

### Takeaway
Everything Spica uses is built in:
- keyboard routing, including a window-wide capture hook and a fallback for unfocused keys;
- `El::on_wheel` with pointer coordinates;
- `on_drag` with drag deltas and a `velocity()` (enough for the ≥150 px / ≥800 px/s flick rule);
- `on_double_press`, `on_magnify` (pinch), per-element cursors, and IME.

### Cited Findings
- **Keyboard routing**: 13 ordered steps, including `App::on_key_capture` (window-wide, before focus routing) and `App::on_key` for unfocused windows. Escape closes the topmost `El::on_escape` surface (useful for Spica's About → fullscreen → close Esc chain) — [R/crates/rune/README.md §Key routing L303-337](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- **Wheel**: `El::on_wheel(|s, WheelEvent, tx| -> bool)`, "before any scroll view around or under the pointer moves". `WheelEvent` has `x`/`y` in the element's layout points. Wheel smoothing and glide are configurable (`App::wheel_glide`, `App::wheel_line`) — [R/docs/api-index.md L765, L739, L1977-1979](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md).
- **Pinch**: `El::on_magnify` for trackpad/touch pinches; `on_smart_magnify` (two-finger double tap) — [R/docs/api-index.md L671, L739](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md).
- **Drag**: `El::on_drag(|s, drag, tx|)` with `Drag { phase, x, y, start_x, start_y, dx, dy, clicks, escaped, … }` and `Drag::velocity() -> [f32; 2]` — [R/crates/rune-el/src/el/handlers.rs L93-122, L272](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/handlers.rs).
- **Other handlers**: `on_double_press`, `on_secondary_press`, `on_middle_press`, `on_hover_change`, `on_pointer_move`, `on_background_press` — [R/crates/rune-el/src/el/handlers/press_drag.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/handlers/press_drag.rs); [R/crates/rune-el/src/el/layout/pointer.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/layout/pointer.rs).
- **Cursors**: `El::cursor(Cursor)` per element, `Tx::set_cursor(Option<Cursor>)` programmatically, plus pointer lock/confine modes — [R/docs/api-index.md L195](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md); [R/crates/rune-el/src/el/tx/window.rs L627, L746](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs).
- **High-frequency pan and zoom** without rebuilding the view: `Live<f32>` bindings (`El::live_scale`, `El::live_offset`) and `Tx::live_only()`, "with zero view commits per frame" — [R/crates/rune/README.md §Views L93-99](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md); [R/docs/api-index.md L454, L462](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md).
- **IME**: native IMM32 composition/reconversion on Windows — [R/crates/rune/README.md §Text, editing L268-290](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md). Spica has no text inputs.

### Inferences
- Spica's pointer-anchored zoom (Z1 maths) and flick detection port directly as Rust state updates. `live_scale`/`live_offset` fit continuous pan; the 0.1 s transform transition maps to a tween (see Q6).
- Wheel glide is on by default (Chromium-like notch easing). Spica's ×1.2 per-notch zoom should consume wheel events in `on_wheel` (return `true`) so glide does not interfere. This needs testing.

### Gaps
- No Rune sample implements pointer-anchored image zoom. The `sketch` example (right-button pan) and `cache_pan_zoom` (a headless pan/zoom benchmark of text cards) are the nearest — [R/examples/README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/examples/README.md); [R/crates/rune/examples/cache_pan_zoom.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/examples/cache_pan_zoom.rs).

---

## Q3. OS integration (CLI args, drag and drop, file associations, single instance, clipboard, dialogs, COM/native calls, file system)

### Takeaway
Because a Rune app is an ordinary Rust binary, all of Spica's native integrations are just Rust code in the same process: `std::env::args` for the startup image, the `windows` crate for Explorer sort-order COM (`IShellWindows`/`IFolderView2`) and `ShellExecuteExW("openas")`, plus `walkdir`/`rayon`. No FFI layer, IPC or plugin system is needed. Rune adds built-in file drop from Explorer (which Spica currently lacks), native open-file dialogs, message dialogs, clipboard and context menus. Two Windows caveats:
- `App::on_open_files` is **never called on Windows**; apps parse argv themselves.
- Single-instance forwarding is documented for URLs ("links"), not for file paths.

### Cited Findings
**Command line, file associations and single instance**
- `App::on_open_files`: "Never called on Windows, which passes opened files to a new process as launch arguments" — [R/crates/rune-host/src/app/hooks.rs L396-423](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/app/hooks.rs). ELECTRON.md marks file associations / `open-file` as "partial" and says Windows `open-file` forwarding is tracked in #5273 — [R/ELECTRON.md L61](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Spica already takes the startup image from argv (the first existing file with a supported extension) — [../../src-tauri/src/commands/file.rs L237-248](../../src-tauri/src/commands/file.rs).
- `rune::single_instance(id)`: "Makes this process the app's only running one, before it opens a window (Windows, Linux)". The second launch's "links went to its `App::on_open_url`, or, without links, it brought its front window forward" — [R/crates/rune-shell/src/open_url/instance.rs L45-73](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-shell/src/open_url/instance.rs). Spica has no single-instance handling today — [spica_current_state.md Q1](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

**Drag and drop**
- File drop: `El::on_drop_files(|s, &[PathBuf], tx|)`, `El::accepts_files`, `on_drop_hover`, `on_drop_move`, and app-level `App::on_file_drag`. "Inbound drops and outbound file/MIME/promised drags across macOS, Windows, Wayland, and X11" (status: exists) — [R/docs/api-index.md L33, L574-580](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md); [R/ELECTRON.md L66](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Spica's OS drag and drop is unimplemented ("File drag & drop from file system not yet implemented") — [../../src/components/DropZone.tsx](../../src/components/DropZone.tsx).

**Dialogs, clipboard, menus, shell**
- Dialogs: `Tx::open_file`, `open_files`, `open_folder`, `save_file` (`native-file-dialog` feature, non-blocking), and `MessageDialog` (dynamically loaded `TaskDialogIndirect` with a `MessageBoxW` fallback on Windows) — [R/ELECTRON.md L67](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md); [R/CHANGELOG.md §dev (MessageDialog entry)](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md).
- Clipboard (text, HTML, RTF, images, files), Windows context menus (`TrackPopupMenuEx`), `Tx::open_path` / `reveal_path`, and Windows Jump Lists — [R/ELECTRON.md L57, L64-65, L68](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- There is no built-in "Open With" dialog. Spica's `ShellExecuteExW` `openas` on its own STA thread is plain Rust/Win32 — [../../src-tauri/src/commands/file.rs L346-440](../../src-tauri/src/commands/file.rs).

**Native calls and background work**
- "Rune runs one native process … Direct state mutations replace IPC … no serialization boundary". Background work uses `rune::task::spawn` and comes back to the UI with `AppHandle::update(|s, tx| …)` from any thread — [R/ELECTRON.md L9-20, L73-74](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md); [R/crates/rune-host/src/app/handle.rs L260-272](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/app/handle.rs).
- "Preload scripts, Node APIs → Rust `std` and crates … Call Rust libraries directly" — [R/ELECTRON.md L74](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Rune uses its own `rune-win32` / `rune-win-com` bindings internally ([R/crates/rune/Cargo.toml L584-585](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/Cargo.toml)). Spica's `explorer_sort.rs` uses the `windows` crate on its own threads — [../../src-tauri/src/commands/explorer_sort.rs](../../src-tauri/src/commands/explorer_sort.rs).
- File-system watching: Rune has a `rune-fs-watch` crate (`ls crates`). Spica does not watch folders today.

### Inferences
- Spica's native backend logic (scan, natural sort, Explorer COM probe, Open With, cache) needs no bridging at all. Tauri `#[command]` wrappers and JSON serialisation disappear, and results go straight into app state via `AppHandle::update`. This is simpler than Tauri.
- The two different Win32 binding crates (`windows` from Spica, `rune-win32` from Rune) should coexist, because they are independent crates. The cost is build time and binary size.
- COM apartment state on the UI thread (Rune's drag-drop/clipboard likely initialises OLE/STA there) is a potential pitfall. Spica already runs its COM calls on dedicated STA threads, which avoids it. This is inferred from Spica's design, not verified in Rune.

### Gaps
- Whether `single_instance` on Windows forwards file-path argv (as opposed to URL "links") to the first instance is unclear from the docs. It is irrelevant to current Spica features.
- No statement was found on whether Rune initialises COM/OLE on the UI thread on Windows.

---

## Q4. Image display path (decode, large images, GIF, colour, GPU residency): can Spica's tiers be reproduced?

### Takeaway
Rune has a full image stack: off-thread decode with its **own** JPEG/PNG/GIF/WebP decoders, embedded-ICC → sRGB conversion, linear-light mips, animated GIF/WebP playback, and a `Pixels` type for app-supplied RGBA. Spica could therefore either use Rune's `ImageCache` or keep its own Rust decode/resize (zune-jpeg, `fast_image_resize`) and hand RGBA to `Pixels`. Two hard constraints:
- Rune's raster ceiling is **8192 px per side / 8192×8192 pixels / 256 MiB per decoded image**. Larger photos (e.g. 50 MP 8688×5792 or panoramas) cannot be shown at full resolution through the normal path.
- GPU textures of images that are not on screen are evicted after ~90 frames (and on idle). "Preloaded" therefore means CPU-resident RGBA plus an upload on first show, not GPU-resident.

### Cited Findings
**Formats and colour**
- `ImageCache::load` supports PNG/APNG, JPEG, GIF and WebP (both animate), BMP, ICO, AVIF/JXL/EXR/HEIF behind features, and SVG.
  - Embedded RGB ICC profiles (JPEG `APP2` …) "are converted to sRGB with relative colorimetric intent … before mip generation; untagged, sRGB-equivalent, **non-RGB**, oversized, or unreadable profiles leave pixels unchanged".
  - Animations "play only while an element draws it in a shown window".

  Source: [R/crates/rune-image/src/cache/load.rs L56-76](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs).
- Default features include `animated`, `gif`, `icc`, `jpeg`, `png`, `webp`.
  - "Native JPEG decoding directly via first-party `rune-jpeg` (zero external JPEG deps)".
  - GIF and WebP use first-party `rune-codecs` and `rune-webp`.

  Source: [R/crates/rune-image/Cargo.toml `[features]`](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/Cargo.toml).
- The still-JPEG path handles EXIF orientation: "Direct JPEG decoding via first-party `rune-jpeg` … preserving EXIF orientation, APP2 ICC profile extraction, bounded allocation, mid-decode cancellation polling, and direct RGB8 downsampling (or direct RGBA8 decode when unscaled)" — [R/crates/rune-image/src/decode/jpeg.rs L1-3, L80-84](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/decode/jpeg.rs). PNG and WebP EXIF orientation are also parsed ([R/crates/rune-image/src/scaled.rs L267-307](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/scaled.rs)).

**Size limits and downscaling**
- "Defaults to Rune's global raster ceiling (8192 px per side, 8192 × 8192 total pixels, and 256 MiB decoded RGBA8 buffer) … values above Rune's global ceiling are clamped".
  - For "panoramas, 50–200 MP camera photos, scans", only **scaled** loads may accept larger sources (`with_max_source_side` etc.). "Unscaled loads always enforce the output limits" — [R/crates/rune-image/src/limits.rs L18-27, L56](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs).
- Scaled/resized loads (`load_scaled`, `load_resized` with `SurfaceFit`) decode "directly to exact … physical dimensions while preserving the oriented source dimensions on `Image::intrinsic_size`". `max_px` is clamped to 8192 — [R/crates/rune-image/src/cache/load.rs L224-280](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs).
- `ImageLimits` has a `mips: bool` and a `gpu_only` retention flag — [R/crates/rune-image/src/limits.rs L41-71](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs).

**GPU residency**
- Atlas: 1024×1024 shelf pages, at most 12 pages (48 MiB) and 128 standalone per-image pages.
  - "A decoded image draws from its largest mip that fits" the GPU limit.
  - Unshown live slots stay resident for 90 frames ("~0.75 s at 120 Hz, ~1.5 s at 60 Hz") and are "released immediately on `ImageAtlas::rest`".

  Source: [R/crates/rune-image/src/atlas.rs L30-65](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/atlas.rs).
- "Resting windows release spare layouts, images, and GPU targets after 10 s idle" — [R/crates/rune/README.md §Launching fast](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).

**Pixels and display**
- `Pixels` is "A replaceable RGBA image, shared between the producer and the view". It is shown with `El::pixels`, `pixels_fit(SurfaceFit)` and `pixels_tile`, with `El::image_filter` for sampling — [R/crates/rune-image/src/pixels.rs L297-310](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/pixels.rs); [R/crates/rune-el/src/el/visuals/image.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/visuals/image.rs). "`Pixels` updates dynamic RGBA buffers without re-running `view`" — [R/crates/rune/README.md §Windows, trays, overlays, and media](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- Custom GPU passes are possible through `Compositor<S>` (`App::compositor`), "to take over frame encoding … while keeping Rune's layout, animation, input, windows, and headless tooling" — [R/ARCHITECTURE.md §Hosts (Custom Compositor)](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).
- Image decoding runs on `rune_core::task::spawn`, never on the UI thread — [R/ARCHITECTURE.md L84-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).

**Spica's current tiers, for comparison**
- thumbnail (20 px base64), preview (screen-box JPEG q85, disk-cached), full (original decoded by Chromium). Preview boxes are 1920×1080 / 2560×1440 / 3840×2160. GIF is always shown via `<img>` to keep animation — [spica_current_state.md Q2](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

### Inferences
- **Previews (≤3840 px) and the typical 20 MP full tier (5472×3648)** fit under the 8192 ceiling and can be drawn natively. The ImageBitmap cache, canvas, `<img>`↔`<canvas>` switching and the `spica-img` protocol all disappear.
- **Full-resolution display of images >8192 px on a side** is a feature risk. The options are:
  - cap the full tier at 8192 (a visible quality loss when zooming past 100% on such files);
  - draw tiles as several `Pixels` elements;
  - write a custom `Compositor` that uploads tiled textures.

  All are app-side work. Chromium's `<img>` path currently shows such files, but its limits were not measured in the repo.
- **Rune's own decoders vs Spica's**: Spica's Rust-side decode/resize (zune-jpeg ~170–205 ms per 20 MP image, Lanczos3 via `fast_image_resize`) can stay. Its output would be pushed into `Pixels`, which avoids depending on `rune-jpeg`'s unmeasured speed and on `rune-image`'s colour policy.
  - Spica drops CMYK ICC on purpose (X1). Rune leaves non-RGB profiles unconverted, so the behaviour is similar but needs checking.
  - Rune's JPEG path does apply EXIF orientation and ICC. The reasons to keep Spica's decoder are measured speed and identical output, not missing features.
- **Mip generation** on a 20 MP `Pixels`/`ImageCache` image is extra CPU work on top of decode. Its cost is unknown. Disabling mips (`ImageLimits::mips`) when the preview tier already matches screen density looks reasonable.
- **Preload semantics change**: with GPU eviction after ~90 unshown frames, navigation hits will include a texture upload of ~14.7 MB (2560×1440 RGBA) or more. This is likely only a few ms, but NAV_visible's 10 ms median leaves little headroom, so it must be benchmarked.
- **GIF**: built-in animated playback replaces the `<img>` special case.

### Gaps
- No published decode-speed numbers for `rune-jpeg` versus zune-jpeg or libjpeg-turbo were found.
- No published cost for linear-light mip generation was found.
- No published upload latency for large `Pixels` on D3D12 was found.
- No documented way to pin an image's GPU texture against the 90-frame eviction was found.
- Behaviour of `Pixels` above 8192 px was not traced in the source (only `ImageCache` limits were read).

---

## Q5. Packaging and distribution on Windows (exe, runtime, installer, signing, auto-update)

### Takeaway
A Rune app is one native Rust executable, with no Node/Bun/Chromium runtime and no WebView2. `rune bundle` produces a portable directory, a `.zip`, an `.msix`, or Rune's own self-extracting **per-user `setup.exe`** (`RNWINSETUP_V1`). The setup EXE writes `HKCU` file associations (`OpenWithProgids` + ProgID), Start-menu shortcuts and an Apps & Features uninstall entry, and signs with `signtool`. `rune-update` provides Authenticode-checked auto-update. **NSIS is not supported.** Spica's NSIS hooks depend on Tauri's NSIS template (`APP_ASSOCIATE`), so they would have to be rewritten as a standalone `.nsi`, or Spica would move to Rune's setup EXE with its different association policy.

### Cited Findings
**Runtime and footprint**
- "a Rune app ships as one native binary and runs one process" — [R/ELECTRON.md §Memory and startup footprint L88-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Measured private working set on Windows 11 (`hello-floor`, one window with text):
  - 9.5–9.7 MB CPU-only.
  - 22.2 MB with a D3D12 GPU window on Intel Iris Xe, 69.6 MB on an RTX 3080 Ti ("Bare frameworkless D3D12 frame takes 5.4 MB (Intel) / 60.2 MB (RTX)").

  Source: [R/ELECTRON.md L92-98](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Same harness and day, for comparison: "GPUI's own hello … 37.5 MB on Intel, 31.9 MB on the RTX" — [R/examples/hello-floor/README.md L62-65](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/examples/hello-floor/README.md).

**`rune bundle`**
- "builds deterministic, signed, installable desktop app packages for … Windows (portable dir, `.zip`, `.msix`) … invokes native signing … (`makeappx`, `signtool` …)" — [R/crates/rune-cli/README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-cli/README.md).
- Newer code also has a "Self-extracting Windows `win-setup` (`RNWINSETUP_V1` PE overlay) bundler" with a `file_types` field — [R/crates/rune-cli/src/bundle/windows/setup.rs L1-11, L333-357](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-cli/src/bundle/windows/setup.rs).
- The `rune-cli` sources contain no NSIS/MSI/WiX support (grep).

**Per-user install contract (`rune-update`)**
- Install root `%LOCALAPPDATA%\Programs\<folder>`, an `install.json` receipt, `HKCU\…\Uninstall\<app_id>`, Start-menu `.lnk` stamped with the AppUserModelID, and "every `WinFileAssoc` (`HKCU\Software\Classes\.<ext>\OpenWithProgids` + `HKCU\Software\Classes\<prog_id>\shell\open\command`), removed on unregister ONLY when the registered command points inside `root`" — [R/crates/rune-update/src/win_install/mod.rs L1-40](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-update/src/win_install/mod.rs); [R/crates/rune-update/src/win_install/assoc.rs L1-3, L152-170](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-update/src/win_install/assoc.rs).

**Auto-update**
- `rune-update`: "Cross-OS atomic self-updater (… Windows TxF/plain/thin-launcher + Authenticode …), Ed25519 manifest signing, dual-magic binary deltas". "Downstream consumer validation tracked in #6142" — [R/ELECTRON.md L77](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Crash reporting is partial: Rust panics are caught, but there is no native SEH/minidump capture — [R/ELECTRON.md L76](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).

**OpenCode's real pipeline**
- Windows artefacts are a `windows-x64-setup` EXE, an update `.tar.zst` and a ZIP, with "Azure Authenticode signing; background delta/full auto-updates" — [OC/docs/releasing.md L27-28, L47](https://github.com/anomalyco/opencode/blob/748a86ceb73ba524a47c5334b8ccfa1f25358545/packages/desktop/docs/releasing.md).
- OpenCode keeps app-specific crates `win-install`, `authenticode`, `update-delta` and an `apps/installer` — `ls OC/crates OC/apps` on the sparse clone.

**Spica today**
- NSIS per-user installer. The hooks run after Tauri's `APP_ASSOCIATE` macro, overwrite `DefaultIcon`, and back up and restore the previous owner of each extension — [../../src-tauri/installer-hooks.nsh L1-12](../../src-tauri/installer-hooks.nsh); [spica_current_state.md Q1 "Platform integrations"](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

**Build prerequisites on Windows**
- MSVC needs only the VS C++ build tools. The GNU toolchain additionally needs MSYS2 binutils (`dlltool`) — [R/README.md §Add it](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md).

### Inferences
- Distribution gets simpler: no WebView2 dependency or bootstrapper, and one exe. Spica's binary size, which today is not measured, would likely change. No Rune binary-size figure was found.
- Keeping NSIS is possible (`makensis` is independent of the UI framework), but the Tauri-provided NSIS template and `APP_ASSOCIATE` macro would have to be replaced by a hand-written script. Alternatively, Rune's `setup.exe` covers per-user install and associations, but only registers `OpenWithProgids`. It does not take the default or do Spica's backup/restore dance, so file-association UX would change.

### Gaps
- No Rune release-binary size (MB) for a minimal or typical Windows app was found. OpenCode's "up to 40% smaller installers" is relative to its old Electron build.
- No first-frame time on Windows (ms) was found in Rune's docs. Only the mechanisms (CPU-first, cloak, launch marks) are documented.

---

## Q6. Programming model and code reuse (language, state, animation, styling, TS reuse)

### Takeaway
UI code is Rust: one owned state struct, one pure `view` function, and `&mut S` handlers. Styling uses builder methods over a Flexbox/Grid engine (CSS-like but with different defaults). Animation uses springs and timed tweens with presence transitions and built-in reduced motion. **None of Spica's ~5k lines of React/TypeScript or 614 lines of CSS is directly reusable**; the logic (store, Z1 zoom maths, preloader, gesture state machine) must be ported to Rust. Rune's embedded JS VM ("Psychoscript", which accepts JSX/TSX) is meant for sandboxed plugin panels, not for running React/Zustand code, and OpenCode itself was "rewritten from scratch in Rust".

### Cited Findings
**Model**
- "One owned state `S`, one pure view `fn(&S, &mut Cx<S>) -> El`. Components do not own local hook instances or mount lifecycles". `useState`/`useReducer` become fields on `S`; `useEffect` becomes `App::on_ready`, `poll`, `Latest<T>` or `task::spawn`; Jest + Testing Library becomes `Runtime`/`App::headless_runtime` — [R/REACT.md L7-30](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/REACT.md).
- Modal and timed behaviour is modelled with `rune::machine` (pure `step(state, event) -> Effects`, with `Attempt` fencing tokens against stale timers) — [R/ARCHITECTURE.md §Explicit state machines](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).
  - This matches Spica's thumbnail-bar visibility machine and the preloader's supersession logic.

**JavaScript escape hatch**
- REACT.md lists "JSX as-is (escape hatch): `rune-psychoscript`'s zero-build JSX/TSX runtime (`ui.h`, `ui.Fragment`) for script-driven panels" — [R/REACT.md concept map](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/REACT.md).
- Psychoscript is "Pure-Rust JavaScript … A `Script` is one sandboxed PsychoScript VM". It has a default per-entry time budget of 250 ms and a heap limit of 64 MB, and builds nodes via `require("@rune/ui")` — [R/crates/rune-psychoscript/README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-psychoscript/README.md).
- OpenCode: "rewritten from scratch in Rust on Rune". JS is used only for "Built-in Psychoscript JS plugins (`plugins/*`)" — [OC/README.md](https://github.com/anomalyco/opencode/blob/748a86ceb73ba524a47c5334b8ccfa1f25358545/packages/desktop/README.md); "GUI plugins move to Psychoscript" — [opencode.ai/changelog/v2.6.0](https://opencode.ai/changelog/v2.6.0).

**Styling**
- `rune-layout` implements Flexbox, CSS Grid and Block layout, but "Items do not shrink by default (`flex-shrink: 0`)", "Text stays single-line until `.wrap()`", and borders take 0 pt unless `.border_layout()` is set — [R/crates/rune/README.md §Layout rules / Layout differences from CSS L155-200](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- There is no CSS parser. Hover and press styles use `.hover_fill(..)` / `.press_fill(..)` without a view commit — [R/REACT.md concept map](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/REACT.md).

**Animation**
- Analytic springs (`Spring::new(duration, bounce)`), "Nothing animates on frame 1", and "Reduce Motion replaces spatial travel with `REDUCED_FADE`" — [R/crates/rune/README.md §Motion L247-255](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- Timed curves: `Curve::tween` accepted by `El::frame_motion`, `transition_motion`, `transition_opacity_motion`, …; `Easing::EASE_OUT = cubic(0, 0, 0.58, 1)` — [R/docs/api-index.md L289, L1170-1172](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md); [R/crates/rune-motion/src/easing.rs L29](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-motion/src/easing.rs).
- The default `El::transition` is "`Transition::opacity()` — a 0.3 s enter and 0.24 s exit fade" — [R/docs/api-index.md L1170](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md).

**Effects, components, lists**
- `El::backdrop_blur` (the About dialog's blurred backdrop) and Lottie / animated monochrome SVG icon playback — [R/crates/rune/README.md §Motion, rendering, and materials](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md); [R/crates/rune-image/Cargo.toml `lottie`](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/Cargo.toml); [R/CHANGELOG.md §dev (icon_playback)](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md).
- `rune-kit` provides `Spinner`, `Loader`, `Toast` / `ToastRegion` and `Tooltip` — [R/crates/rune-kit/README.md L61, L75](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-kit/README.md).
- Virtualised lists: `El::virtual_rows` "for long vertical/horizontal lists" — [R/REACT.md concept map](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/REACT.md).

**i18n**
- `rune-i18n` (compile-time-checked catalogs, CLDR plurals) — [R/ARCHITECTURE.md §Crates above and beside `rune`](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md). Spica has no i18n today.

**What would need porting**
- Spica's frontend is 5,537 lines of production TS/TSX (store 1,054; ImageViewer 845; …), 614 lines of CSS and 8,784 lines of Vitest tests — [spica_current_state.md Q5](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

### Inferences
**How Spica's UI behaviours would map**
- The 0.1 s ease-out zoom transition becomes a `Curve::tween(0.1, EASE_OUT)` on the transform. Live pan during a drag uses `Live`/`Tx::instant`.
- The bar fade (500 ms) and indicator fades (100 ms in, 400 ms out after 600 ms) become opacity tweens plus `Tx::wake_after` timers.
- `prefers-reduced-motion` comes for free.

**What is lost and what is gained**
- Spica's Z1 proof of anchor invariance under interrupted CSS transitions would have to be redone against Rune's retargeting semantics. Rune springs and tweens retarget "keeping exact position and velocity", which differs from CSS transition interruption.
- The animated About logo (CSS keyframes inside an SVG loaded via `<img>`) is not supported as-is. It would need re-authoring as Rune motion, Lottie, or an animated icon. This is inferred from Rune's SVG/icon docs; no CSS-in-SVG animation support was found.
- Reuse is limited to specifications, constants and test cases. The ~8.8k Vitest tests are the behavioural spec to re-express as Rust headless tests.

### Gaps
- Whether Psychoscript strips TypeScript type annotations (i.e. could run `.ts` modules unchanged) was not verified. Only the REACT.md "JSX/TSX" phrase was found.
- No CSS-subset or stylesheet import exists in Rune.

---

## Q7. Connecting Spica's Rust backend (~4k lines) to a Rune app

### Takeaway
There is nothing to connect: the backend is linked into the same Rust binary. About 2,000 production lines are pure Rust and would move almost unchanged: preview/cache/scan/sort, Explorer COM, Open With and startup prefetch. About 1–1.2k lines would be deleted: `spica-img` protocol, W6 page-load hide/reveal, most of W7, and Tauri wiring. The W1/W3/W5 Win32 helpers survive only if HWND access (Q1) is solved.

### Cited Findings
**Reuse assessment of Spica's Rust**
- Pure Rust with no WebView coupling: `utils/preview.rs`, `image.rs`, `natural_sort.rs`, `perf.rs`, `commands/cache.rs`, `explorer_sort.rs`, most of `file.rs` and `startup.rs`. That is ≈2,000 production lines, where "only the `#[tauri::command]` wrappers and `tauri::async_runtime::spawn_blocking` would change".
- Tauri/WebView-bound: `lib.rs` 251, `protocol.rs` 153, `window_transition.rs` 771 and parts of `window.rs`.

Source: [spica_current_state.md Q5 "Rust reuse assessment"](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

**Rune's threading and data-flow primitives**
- `rune::task::spawn` (shared worker pool), `rune::task::serve` (dedicated service threads), `rune::Latest<T>` (debounced latest-wins with stale-result dropping), and `AppHandle::update`/`update_if` from workers — [R/ARCHITECTURE.md L80-86](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md); [R/crates/rune/README.md §Views L100-103](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- "Keep filesystem I/O, network requests, credential store calls, and slow startup work off the UI thread. Start post-launch work from `App::on_ready` (after frame 1)" — [R/ELECTRON.md L17](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Startup work can also run "in `main` before `App::run`" (launch marks distinguish app-controlled phases) — [R/crates/rune/README.md §Launching fast L405-421](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
  - This matches Spica's startup prefetch threads, which start in `setup` before the window exists — [../../src-tauri/src/commands/startup.rs](../../src-tauri/src/commands/startup.rs).

### Inferences
- Startup prefetch can start before `App::run` (or in `AppSpec::init`), as today. Without WebView2's ~500 ms init to hide behind, the 150 ms bounded wait in `get_startup_file` may become the visible critical path. It should be re-tuned, possibly by painting a thumbnail placeholder first.
- The preview disk cache (JPEG q85 previews + JSON sidecars) can stay as-is. The cache could optionally move to raw/compressed RGBA to avoid the second JPEG decode, but that is a separate design decision with a disk-size trade-off.
- The preloader, the `bitmapCache` Map and the thumbnail queue move into Rust app state and become `task::spawn`/`Latest` jobs. Their invariants (I1–I4, budgets) carry over.

### Gaps
- Compile-time impact of adding Rune (~100 workspace crates) to Spica's build was not measured, and no Rune build-time numbers were found apart from the hot-reload tooling docs.

---

## Q8. Testing: unit tests, headless rendering, screenshots/visual regression, WebDriver-like automation

### Takeaway
Rune's testing story is strong and arguably better suited to Spica's harness than WebView automation:
- `App::headless_runtime` / `Runtime` for `cargo test` interaction tests (click, keys, find, accessibility assertions);
- `--snap` PNG and `--tree` JSON dumps on a deterministic virtual clock without a display server;
- JSON input scripts (`--script`);
- a live **`--inspect-socket` JSON-RPC 2.0** endpoint over a Windows named pipe (`tree`, `find`, `action`, `input`, `snap`, `capture.save`, `wait`, `clock`) with a `rune inspect` CLI and an MCP bridge;
- real present timestamps on Windows (`App::on_frame_presented` via DXGI frame statistics), which would replace Spica's double-rAF paint approximation.

There is no WebDriver, so the ~4.3k-line WebdriverIO harness would be rewritten against these interfaces.

### Cited Findings
**Headless runs**
- "Headless integration tests: `App::headless_runtime` drives clicks, keys, `TextEdit` input, timers, and layout/a11y assertions in `cargo test` without opening windows" — [R/crates/rune/README.md §Agent tooling L425-450](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- CLI flags: `--snap out.png [--scene] [--at] [--settle] [--size] [--scale]`, `--tree tree.json` ("elements, layout/drawn rects, styles, a11y tree"), `--script … --strip/--video`, `--trace`. "Headless runs use the real renderer and layout engine on a deterministic virtual clock with no display server". These are always present in debug builds; release builds need `features = ["tooling"]` — [same section](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- Headless scripts can also deliver opened files: `{"open_files": [...]}` — [R/crates/rune-host/src/app/hooks.rs L409-410](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/app/hooks.rs).

**Live inspection socket**
- Rune "exposes the desktop `--inspect-socket` (`rune-inspect` v2 JSON-RPC) command vocabulary (`hello`, `windows`, `tree`, `tree.diff`, `find`, `action`, `input`, `snap`, `capture.save`, `wait`, `clock`, `window.appearance`)". Binding "is refused in release builds unless compiled with `--features rune/tooling`" — [R/ANDROID.md L434-445](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ANDROID.md).
- The `rune inspect` CLI client reuses a "Windows named-pipe JSON-RPC 2.0 transport" — [R/crates/rune-cli/src/inspect.rs L1-4](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-cli/src/inspect.rs).
  - The pipe has an owner-only DACL, and `rune capture` / `rune replay` / `rune inspect mcp` exist — [R/changelog/unreleased/2026-12-09-capture-replay-inspect-v2.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/changelog/unreleased/2026-12-09-capture-replay-inspect-v2.md).

**Golden images and timing**
- Golden-image practice inside Rune: `kit-gallery` pins 44 stories × themes (176 combinations) against goldens — [R/CHANGELOG.md L1149](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md).
- `rune-preview` contains a "per-viewport diff engine" — [R/ARCHITECTURE.md §Zero-Rune-dependency base crates](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).
- Windows present timing: "Windows DX12 / DXGI actual presentation timestamps for `App::on_frame_presented` … `GetFrameStatistics` … hardware `SyncQPCTime`" — [R/crates/rune-host/src/window/win32/present_time.rs L1-6](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/win32/present_time.rs); [R/docs/api-index.md L1878](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md).
- Launch marks (`rune::marks`): `frame.first.presented`, `frame.first.on_display`, `window.shown` — [R/crates/rune/README.md §Launching fast L405-424](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).

**OpenCode's practice and Spica's current harness**
- OpenCode's workspace deliberately has "no automated tests or mocks". It relies on `--snap`, `--tree` and `--script` — [OC/README.md "Headless eyes, zero tests"](https://github.com/anomalyco/opencode/blob/748a86ceb73ba524a47c5334b8ccfa1f25358545/packages/desktop/README.md).
- Spica's current harness:
  - Vitest/jsdom with 8,784 test lines.
  - WebdriverIO + embedded WebDriver (`e2e` cargo feature) with 4,335 lines, using `window.__SPICA_TEST__` / `window.__PERF__` hooks and a `sharp` screenshot visual gate.
  - CI on ubuntu only.

  Source: [spica_current_state.md Q5](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

### Inferences
**How Spica's harness would map**
- **Unit and behaviour tests** → `cargo test` with `Runtime`/`headless_runtime`. These could run on Linux CI as now; headless needs no display server, and the CPU painter is the fallback.
- **e2e, visual gate and bench** → a Windows-only driver over `--inspect-socket`:
  - `input`/`action` replace WebDriver clicks and keys;
  - `snap`/`capture.save` replace screenshots;
  - `tree` replaces DOM attribute checks such as `data-tier`/`data-natural-width`, provided the app exposes these through keys, labels or roles.

  The bench would need the `tooling` feature in its release build. This is analogous to Spica's current `e2e` feature.
- **Paint metric**: the bench's paint mark could move from double-rAF to real DXGI present time. That is more accurate, but it means **re-baselining** every metric, because old and new numbers would not be comparable under CLAUDE.md's gate.
- The UIA tree (Q9) is a secondary automation surface (FlaUI/WinAppDriver-style tools) if the inspect socket is not wanted.

### Gaps
- No public documentation of `--inspect-socket` request/response schemas was read in detail; only the command list was.
- Whether `snap` captures the real swap-chain image or a re-render was not verified.
- No visual-diff tool for app goldens is documented for third-party apps. `rune-preview`'s diff engine is aimed at story previews.

---

## Q9. Accessibility and theming

### Takeaway
UI Automation (Narrator/NVDA) support is built in by default and fed from element roles and labels. `.key(..)` becomes the automation ID. Light/dark follows the OS (`ColorScheme`, `Cx::system_dark`), and there are design tokens and themes.

### Cited Findings
- "Every window and overlay exposes its tree through Rune's owned `rune-a11y` bridges (… Windows UI Automation / Narrator & NVDA …) via the default `accessibility` feature". It is lazy ("nothing builds until an assistive client queries") and uses "`.key(..)` as the automation ID" — [R/crates/rune/README.md §Accessibility L365-382](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- `nativeTheme` → `ColorScheme`, `App::color_scheme`, `Tx::set_color_scheme`, `Cx::system_dark`, `Cx::accent` ("Follows OS appearance or overrides per app/window") — [R/ELECTRON.md L69](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- `rune-core` holds "design tokens, themes". `rune-kit` is the themable component library with `themes/opencode` as the reference theme — [R/ARCHITECTURE.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md); [R/PLAN.md L16-25](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/PLAN.md).

### Inferences
- Spica's fixed dark UI (#65666c indicator and so on) is easy to express with explicit colours. Accessibility would improve over today's largely unlabelled DOM essentially for free, if roles and labels are added.

### Gaps
- None material for Spica.

---

## Q10. Feature-by-feature mapping (Spica → Rune), with status

### Takeaway
Of ~35 Spica features and integrations:
- **built in**: the majority, including several Spica lacks today (OS drag and drop, single instance, native a11y);
- **escape hatch**: W1 unclamped shrink-to-image placement and the W3/W5 Win32 launch fixes, which need the doc-hidden native window/HWND;
- **app-side work**: >8192 px full-resolution zoom, the animated SVG logo, NSIS-specific association behaviour;
- **unknown until measured**: the W7-class maximize/restore stale-frame behaviour, plus first-frame and navigation latency on Windows.

### Cited Findings
Status legend: **B** = built-in · **E** = possible via escape hatch / app code on raw Win32 · **A** = achievable with app-side reimplementation (no framework support) · **N** = not supported · **U** = unknown.

**Viewer and UI features**

| Spica feature (source) | Rune mapping | Status | Rune source |
|---|---|---|---|
| JPEG/PNG/WebP display | `ImageCache` (own decoders) or app-decoded RGBA → `Pixels` | B | [load.rs L56-76](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs) |
| Animated GIF ([ImageViewer.tsx](../../src/components/ImageViewer.tsx)) | `animated` + `gif` default features | B | [rune-image Cargo.toml](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/Cargo.toml) |
| ICC handling (RGB kept, CMYK dropped, X1) | ICC→sRGB for RGB; non-RGB left unchanged (or keep Spica's own pipeline) | B / E | [load.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs) |
| EXIF orientation | Applied in Rune's JPEG/PNG/WebP decode (or keep Spica's `preview.rs` decode) | B | [decode/jpeg.rs L1-3, L80-84](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/decode/jpeg.rs) |
| Full-resolution zoom of 20 MP (5472×3648) | Under the 8192 ceiling | B | [limits.rs L18-27](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs) |
| Full-resolution zoom of >8192 px images | Ceiling 8192/side; tile via several `Pixels` or a custom `Compositor` | A | [limits.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs); [ARCHITECTURE.md Compositor](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md) |
| Preview tier + preloaded window (±23–31) | CPU-retained `Pixels`; GPU upload on show (90-frame eviction) | B (semantics differ) | [atlas.rs L30-65](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/atlas.rs) |
| Wheel zoom at the pointer, ×1.2 steps, 10–2000% | `El::on_wheel` with `x`/`y`; app maths | B | [api-index L765](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md) |
| 0.1 s ease-out zoom transition | `Curve::tween` + `Easing::EASE_OUT`; `live_scale`/`live_offset` | B | [easing.rs L29](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-motion/src/easing.rs) |
| Drag to pan, grab cursor | `on_drag`, `El::cursor` | B | [handlers.rs L93-122](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/handlers.rs) |
| Double-click to reset | `on_double_press` | B | [api-index L559](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md) |
| Keyboard shortcuts (←→↑↓, Ctrl+0, Ctrl+O, Ctrl+Shift+O, F11, F1, Esc) | `App::on_key` / `on_key_capture`, `on_escape` | B | [README §Key routing](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md) |
| Thumbnail strip (virtualised, centred current, wheel navigates) | `virtual_rows` (horizontal), `on_wheel` | B | [REACT.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/REACT.md) |
| Bar auto-hide (500 ms fade, flick ≥150 px / ≥800 px/s, 2 s idle hide, reduced motion) | opacity tween + `Drag::velocity()` + `wake_after`; Reduce Motion built in | B | [handlers.rs L272](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/handlers.rs); [README §Motion](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md) |
| Zoom indicator fades | opacity tweens / `transition_opacity_motion` | B | [api-index L1172](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/api-index.md) |
| About dialog: blurred backdrop, version | `El::backdrop_blur`; `env!("CARGO_PKG_VERSION")` | B | [README §Motion, rendering](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md) |
| About dialog: animated SVG logo (CSS keyframes inside SVG) | Re-author as Rune motion / Lottie / icon playback | A | [CHANGELOG §dev icon_playback](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md) |
| Welcome screen, spinner, error toasts | `rune-kit` `Spinner`/`Loader`/`Toast` | B | [rune-kit README L61-75](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-kit/README.md) |

**Window behaviour (Picasa parity)**

| Spica feature (source) | Rune mapping | Status | Rune source |
|---|---|---|---|
| Open maximized with an image; 800×600 standalone | `App::maximized(true)`; `AppSpec` size | B | [window_policy.rs L295-309](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/app/options/window_policy.rs) |
| Title `{file} - Spica Photo Viewer` | `Tx::set_title` | B | [tx/window.rs L152](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs) |
| F11 fullscreen | `Tx::toggle_full_screen` (borderless) | B | [tx/window.rs L107-141](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs) |
| W1 click-outside → unmaximize + shrink to image, same physical position, no clamp, DWM transitions off | `toggle_maximized` + `set_window_frame` exist but clamp to the work area; exact W1 needs HWND + `SetWindowPlacement` | E | [tx/window.rs L548-584](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/tx/window.rs); [handle.rs L464-466](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/handle.rs) |
| W3 z-order raise after launch from Explorer | Rune's own non-activating cloaked show plus `WH_CBT` guard; fix only via HWND | E / U | [show_plan.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/win32/show_plan.rs); [plan.rs L171-177](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/host/create/plan.rs) |
| W5 maximized-rect placement on `WM_CREATE` | Rune controls creation; hooking `WM_CREATE` from app code is not exposed | E / U | same |
| W6 hide until first paint | Built-in DWM cloak until the first frame | B | [cloak.rs L1-11](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/platform/win32/cloak.rs) |
| W7 stale frame on maximize/restore | Still DirectComposition (async); cloak covers fullscreen and first show only; resize-sync covers border drags only | U | [resize_sync.rs L1-70](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/resize_sync.rs) |
| Per-monitor DPI, multi-monitor | PMv2, `WindowHandle::display/scale` | B | [dpi.rs L14](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-window/src/win32/dpi.rs) |

**Windows integration and distribution**

| Spica feature (source) | Rune mapping | Status | Rune source |
|---|---|---|---|
| Startup image from argv ([file.rs L237-248](../../src-tauri/src/commands/file.rs)) | `std::env::args`; `on_open_files` is never called on Windows | B (std) | [hooks.rs L396-423](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/app/hooks.rs) |
| Ctrl+O open dialog | `Tx::open_file` (`native-file-dialog`) | B | [ELECTRON.md L67](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md) |
| Ctrl+Shift+O Explorer "Open With" | Existing `ShellExecuteExW` `openas` Rust code | E (plain Win32) | — |
| Explorer sort-order detection (COM) | Existing `explorer_sort.rs` (`windows` crate) | E (plain Win32) | — |
| Folder scan, natural sort, disk cache, sweep | Existing Rust, unchanged | B (reuse) | — |
| NSIS per-user installer + associations with backup/restore | `rune bundle` → setup EXE (HKCU `OpenWithProgids`) / MSIX / zip; NSIS only via a hand-written `.nsi` | A | [setup.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-cli/src/bundle/windows/setup.rs); [assoc.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-update/src/win_install/assoc.rs) |
| File-type icon (NSIS hook) | `WinFileAssoc` writes `DefaultIcon` | B (via setup EXE) | [assoc.rs L152-156](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-update/src/win_install/assoc.rs) |
| OS drag and drop (not implemented in Spica) | `El::on_drop_files` | B (new) | [ELECTRON.md L66](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md) |
| Single instance (absent in Spica) | `rune::single_instance` | B (new; file-path forwarding unclear) | [instance.rs L45-73](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-shell/src/open_url/instance.rs) |
| Auto-update (absent in Spica) | `rune-update` | B (new, validation pending) | [ELECTRON.md L77](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md) |
| i18n (absent in Spica) | `rune-i18n` | B (new) | [ARCHITECTURE.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md) |

**Tooling**

| Spica feature (source) | Rune mapping | Status | Rune source |
|---|---|---|---|
| Vitest unit tests | `cargo test` + `Runtime`/`headless_runtime` | A (rewrite) | [README §Agent tooling](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md) |
| WebdriverIO e2e / visual gate / bench | `--inspect-socket` (named pipe JSON-RPC), `--snap`, `on_frame_presented`, launch marks | A (rewrite) | [ANDROID.md L434-445](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ANDROID.md); [present_time.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/win32/present_time.rs) |

### Inferences
- The "possible" verdict for a full-feature rebuild holds, with two conditions:
  - W1/W3/W5 rely on an undocumented native-window accessor, or on Win32 window enumeration, and must be re-validated against Rune's own show logic.
  - >8192 px full-resolution zoom needs custom tiling, or an accepted quality cap.

### Gaps
- The W7-class behaviour and Windows first-frame time cannot be settled from documentation. A spike (minimal Rune window + Spica's W1/W7 capture scripts + a 20 MP `Pixels` navigation loop) is the only way to resolve them.

---

## Q11. Migration cost and expected performance effect (keeping features)

### Takeaway
**Cost**:
- the full UI layer (~5.5k lines TS/TSX + 614 CSS) rewritten in Rust;
- ~8.8k lines of Vitest specs re-expressed as Rust headless tests;
- the ~4.3k-line e2e/bench/visual harness rebuilt on inspect-socket/snap;
- the installer redone;
- an ongoing cost of tracking a pre-release, very-high-churn dependency.

**Benefit**:
- WebView2 creation (~500 ms) disappears, as do the cross-process decode path (Chromium 20 MP decode ~381–422 ms versus Rust ~170–205 ms), the protocol, the ImageBitmap/canvas machinery and the W6 workaround.
- Cold paths (TTFI_cold 465 ms, ZOOM_full 422 ms, startup) plausibly improve substantially.
- Warm navigation (already ~10–16 ms) has little to gain and could even regress slightly because of GPU-texture eviction and re-upload.

### Cited Findings
**Spica's baseline**
- NAV_visible median 10.0 ms, NAV_rapid 11.4, NAV_warm 16.3, NAV_cold 62.1, TTFI_cold 465.4, ZOOM_full 422.1, fetch_decode_cold 381.0. The Rust decode of the same 20 MP JPEG is ~170–205 ms. WebView2 init is ~480–550 ms — [spica_current_state.md Q3](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).
- WebView-specific code (protocol, bitmap cache, W6, W7 with 771 lines, IPC round-trips, two-process perf alignment) exists only because of the out-of-process renderer — [spica_current_state.md Q4](../GPUI%20による%20Spica%20再構築の検討/spica_current_state.md).

**Rune's performance-relevant mechanisms**
- Single process, CPU-first frame 1, a cloaked first show, and "Idle Rune windows draw zero frames" — [R/ELECTRON.md L100-107](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md).
- Off-UI-thread decode — [R/ARCHITECTURE.md L84-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md).
- `Live<T>` transforms without view commits — [R/crates/rune/README.md L93-99](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).
- OpenCode's claims ("Up to 100× faster", "40 MB CPU / 90 MB GPU") are for an editor and chat UI, not an image viewer — [opencode.ai/changelog/v2.6.0](https://opencode.ai/changelog/v2.6.0).

**Dev loop and dependency upkeep**
- Hot patching is not the Windows default: `rune dev` falls back "by default on Windows, where stock upstream `dx` 0.7.10 has known patching bugs" to watch-and-restart — [R/crates/rune-cli/README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-cli/README.md).
- Rune bumps require aligning `rev` and checking pins (`rune pins sync`, `check_rune_pins.py`) — [R/crates/rune/README.md §Bumping Rune L47-61](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md).

### Inferences
**Per-metric outlook** (extrapolations, not measurements)
- **TTFI_cold / ZOOM_full**: replacing Chromium decode (~381–422 ms) with Spica's Rust decode (~170–205 ms) plus upload could roughly halve these paths. Mip generation, if left on, eats into the gain.
- **Startup (spawn → first paint, ~650 ms estimated on a quiet machine)**: the WebView2 ~500 ms disappears. Rune's CPU-first frame + cloak should show the window quickly, but the GPU device/swap-chain cost on Windows is unmeasured.
- **NAV_visible / NAV_rapid (~10–11 ms)**: already about frame-bound. Expect parity at best, and a possible small regression from texture re-upload after the 90-frame eviction. CLAUDE.md's gate (≥10% median improvement, no p95 regression) would likely fail for these metrics.
- **NAV_cold (62 ms)**: loses the protocol hop and the canvas round-trip. The 2–3 MP preview JPEG decode remains unless the cache format changes.

**Cost versus benefit**
- Net code: about 2k Rust lines reused and about 1–1.2k deleted. Rewritten: ~5.5k (UI) + ~8.8k (tests) + ~4.3k (harness), plus installer work. This is of the same order as the GPUI option. Rune offers far more ready-made Windows integration (dialogs, drag and drop, installer, updater, a11y, inspector) and test tooling, but has weaker API stability guarantees.
- The decisive unknowns are W7-class presentation sync, W3/W5 behaviour and Windows first-frame time. They argue for a time-boxed spike before any rewrite decision. Per CLAUDE.md, every claimed improvement must come out of the same bench (which itself would have to be rebuilt and re-baselined).

### Gaps
- No Rune-based image viewer exists to benchmark against. No Windows numbers exist for Rune's first-frame time, binary size, D3D12 texture upload of 15–80 MB images, or `rune-jpeg` decode speed.
- No effort estimate (person-days) can be grounded in sources. The line counts above are the only quantitative basis.
