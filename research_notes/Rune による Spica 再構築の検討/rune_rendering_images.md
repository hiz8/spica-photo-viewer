# Rune (anomalyco/rune): rendering stack, image pipeline and performance, as they apply to a high-performance Windows photo viewer (Spica), as of 2026-12-20

Provenance and conventions
- **Source snapshot.** Rune was read from a shallow clone of `dev` at commit `f89a243c4c26616d73d5c2773ac441ced71c4ae3` (2026-12-20 11:02 +1100, "fix(web): scope split-loader __runeBuildId ownership…"). Every code link below is pinned to that commit. Base URL: `https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/` (written as `B/` in the reasoning, expanded in links).
- **Tags.** **[code]** = I verified it in source at f89a243. **[official]** = stated by Anomaly/OpenCode in docs, changelog, issues or release notes, not reproduced by me. **[third-party]** = an outside article or a user-filed issue. **[inference]** = my reasoning from the cited facts.
- **Disambiguation.** This is `anomalyco/rune` ("Rune: Native UI framework", 12.9k stars, 580 forks, 8,835 commits, no releases, default branch `dev`) ([repo page](https://github.com/anomalyco/rune)). It is **not** the `rune-rs/rune` scripting language.
- **Volatility warning (important).** The codebase changes daily (three perf commits landed on 2026-12-20 alone), and the docs lag the code. `ARCHITECTURE.md` still says Windows draws through **wgpu → D3D12** and windows through **winit** ([ARCHITECTURE.md L139-143](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md#L139-L143)). The code says wgpu, wgpu-hal and naga are **retired**, replaced by a first-party direct DX12 backend and a first-party Win32 windowing backend ([rune-gpu/Cargo.toml L8-56](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/Cargo.toml#L8-L56); [rune/Cargo.toml L582-583](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/Cargo.toml#L582-L583)). `Cargo.lock` contains no `wgpu`, `naga`, `winit`, `windows` (only `windows-sys`/`windows-link`), `image`, `zune-*` or `moxcms` packages [code]. As late as 2026-12-14/15, issue #7215's discussion still referred to "`wgpu-hal` sets sRGB-family colour spaces" and "`moxcms` already existed behind the `icc` feature" ([#7215](https://github.com/anomalyco/rune/issues/7215)). So the backend and the ICC engine were both swapped out within about the last week. Re-verify anything below before acting on it.

---

# Rune: how pixels reach the screen, and what a photo viewer gains or loses vs. WebView2

## Q0. What kind of project is Rune? (scope check)

### Takeaway
Rune is a **native, GPU-rendered, retained-mode Rust UI framework** with its own renderer, text stack, layout engine and windowing, targeting macOS, Windows, Linux, iOS, Android and the web. It is **not** terminal-only. It draws raster images in desktop windows as a first-class feature, so it can host a photo viewer.

### Cited Findings
- README: "A native GPU-rendered Rust UI framework for macOS, Windows, Linux, iOS, Android and the web, with its own renderer, text, layout and springs." Every app can also run headless (render to PNG, dump the element tree, script input) [official] ([README.md L1-5](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md#L1-L5)).
- Pre-release. Consumers pin a `dev` git rev ("`dev` is never rewritten"); `0.0.0-dev.N` snapshots are published to crates.io as `rune-ui`. The project takes **no pull requests**: "Have your agent open an issue … our agents usually turn it around fast" [official] ([README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md)).
- OpenCode v2.6.0 (2026-12-17): "OpenCode Desktop and the embedded Web UI now run on Rune instead of Electron and SolidJS", "zero Chromium at launch" [official] ([opencode changelog v2.6.0](https://opencode.ai/changelog/v2.6.0)).
- App code is Rust: one owned state `S` plus a pure `view(&S, &mut Cx<S>) -> El`. Handlers mutate `&mut S` and retained identity lives on `.key(..)` [official] ([REACT.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/REACT.md)).
- The workspace has ~98 first-party crates. Image work lives in `rune-image`; codecs are first-party: `rune-jpeg`, `rune-webp`, `rune-codecs` (PNG/GIF) and `rune-exr`. GPU work lives in `rune-gpu` (DX12/Vulkan/Metal/WebGPU) and `rune-render-core`; windowing in `rune-win32`/`rune-window` [code] (`ls crates` at f89a243; [ARCHITECTURE.md L1-70](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md#L1-L70)).

### Inferences
- Rune is a peer of GPUI (Zed) and of Flutter-style engines, not of WebView2/Tauri. Moving Spica to it means **rewriting the React UI in Rust**, not porting it.

### Gaps
- There is no stable release, and the public API is still being renamed (e.g. `Gpu::try_from_wgpu` keeps its name although wgpu is gone; [rune-host/src/render/device.rs L129-142](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/render/device.rs#L129-L142)).

## Q1. Rendering stack on Windows: CPU/GPU, backend, retained vs immediate, damage tracking, vsync/pacing, threading

### Takeaway
On Windows Rune renders on the **GPU through its own direct Direct3D 12 backend** (no wgpu). It presents with a **DXGI flip-model swap chain hosted in DirectComposition** and supports `Present1` dirty rects and a frame-latency waitable object. A **CPU software painter** draws the first frame and serves as the GPU-less fallback. The UI model is **retained**: one 128-byte instance per primitive, an instanced uber-shader, and partial redraw. Layout, paint and GPU submit all run on **one UI thread**; image decode and texture upload run on worker threads.

### Cited Findings
- **Direct DX12, no wgpu** [code]: "Direct static Windows DX12 backend (`windows 0.62`, zero `wgpu` vtables)". It loads `d3d12.dll`/`dxgi.dll` from System32 only, with lazy `dcomp.dll` and lazy `d3dcompiler_47.dll`. Other features: persistently mapped UPLOAD/READBACK buffers with 2 MiB upload slabs; 4 MiB TLSF placed DEFAULT heaps; a root signature matching precompiled `.dxbc` shaders; and explicit state machines for swap chain, DirectComposition, command encoding and allocator trimming ([rune-gpu/src/dx12/mod.rs L1-10](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/mod.rs#L1-L10)). `rune-gpu` features call `direct-dx12`, `direct-vulkan` and `wgpu-*` "deprecated no-op compatibility aliases … after retiring `wgpu`, `wgpu-hal`, and `naga`" ([rune-gpu/Cargo.toml L47-56](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/Cargo.toml#L47-L56)).
- **The switch is recent** [third-party/official issue titles]: #8134 "Embedding a third-party wgpu renderer under the direct backends (#7994)" was closed 2026-12-16, and #9785 "rune::wgpu: RenderBundle removed in #8098" was closed 2026-12-18 ([#8134](https://github.com/anomalyco/rune/issues/8134), [#9785](https://github.com/anomalyco/rune/issues/9785)). Rune's own research note #35, written while wgpu was still in use, measured that a native backend "would save about 70k instructions and 0.06 to 0.09 ms of CPU per window frame, under 1.1% of a 120 Hz frame" (software drivers only) and recommended keeping wgpu. They replaced it anyway [official] ([research/35-wgpu-vulkan-dx12-cost.md L1-15](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/research/35-wgpu-vulkan-dx12-cost.md#L1-L15)).
- **Swap chain and presentation** [code]: "DXGI flip-model swapchain (`FLIP_SEQUENTIAL` / `FLIP_DISCARD`), `FRAME_LATENCY_WAITABLE_OBJECT`, `ALLOW_TEARING` (strictly for `PresentMode::Immediate`), `Present1` clamped dirty rects, exact `SetColorSpace1` mapping … lazy System32 `dcomp.dll` DirectComposition hosting" ([dx12/swapchain.rs L1-4](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/swapchain.rs#L1-L4)). `FLIP_SEQUENTIAL` is chosen when callers may pass `Present1` dirty rectangles, and `FLIP_DISCARD` otherwise ([swapchain/policy.rs L62-71](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/swapchain/policy.rs#L62-L71)). `SetMaximumFrameLatency` is clamped to 1..=15 ([swapchain.rs L457](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/swapchain.rs#L457)).
- **DirectComposition is the normal Windows path**, not only for transparency [code]. The `ResizeSync` docs say the default "resolves to off so Windows windows stay on DirectComposition flip-model presentation" ([rune-host/src/window/resize_sync.rs L76-86](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/resize_sync.rs#L76-L86)). `dcomp.rs` creates `CreateSwapChainForComposition` swap chains for transparent, Mica and Acrylic windows ([dx12/dcomp.rs L1-7](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/dcomp.rs#L1-L7)).
- **Live-resize handling** (relevant to Spica's maximise/restore glitches) [code]. An opt-in `ResizeSync::On` path renders drag frames into a 2-slot D3D12 shared-texture ring. Shared fences sync it into a D3D11 `DXGI_SWAP_EFFECT_DISCARD` copy-model HWND swap chain presented inside `WM_PAINT`, with the DirectComposition root detached and `WM_NCCALCSIZE`/`WVR_VALIDRECTS` used so content tracks left and top-edge drags. The documented limit: "an occasional step that straddles a refresh boundary (~5% on fast 239 Hz drags) can still appear one step out of place". It is off by default, and maximise/restore are not border drags ([resize_sync.rs L1-45](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/resize_sync.rs#L1-L45)).
- **Driver safeguards** [code]: legacy Intel Haswell / pre-DCH drivers, WARP and Windows 10 builds below 2004 are forced to whole frames, because they corrupt `Present1` partial updates or DirectComposition handover ([rune-gpu/src/present_policy.rs L1-20](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/present_policy.rs#L1-L20)).
- **Frame pacing** [code/issue titles]: a Win32 compositor-pacing module provides "Win11 1-per-tick DWM-commit-aligned pacing" for `PresentMode::Mailbox`, plus a vblank-clock fallback for Windows 10 ([rune-host/src/window/win32/compositor_pace.rs L472](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/win32/compositor_pace.rs#L472); [#6911 "Prefer PresentMode::Mailbox … over Fifo by default to avoid the 2× VSync FPS cliff"](https://github.com/anomalyco/rune/issues/6911); [#6930 "Support Windows 10 vblank clock fallback for DX12 Mailbox"](https://github.com/anomalyco/rune/issues/6930)).
- **Retained mode and instancing** [official doc + code]: most UI draws through "one instanced uber-quad pipeline consuming 128-byte `Instance` records: rounded rects, borders, analytic Gaussian … shadows, gradients, … RGBA images, glyph-atlas or outline text, and layer composites". Windows ships precompiled DXBC uber shaders ([ARCHITECTURE.md "Shaders and uber-quad variants"](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md); [memory.md "Instance == 128 B"](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/memory.md)). Views don't re-run to animate: "between commits, retained tracks, scroll physics … live bindings … advance without calling the view function" ([ARCHITECTURE.md L72-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md#L72-L90)).
- **Damage tracking** [official doc]: "Defer allocating the full-window `"last frame"` damage texture until 2 consecutive matching partial frames" ([docs/memory.md L81](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/memory.md#L81)). Partial-damage and `ScrollBlit` fast paths are cited as reasons to reject an extra full-screen LUT pass ([#7215](https://github.com/anomalyco/rune/issues/7215)).
- **Threading model** [official doc]: "Rune has no general render thread today. Input dispatch, `poll`, view functions, layout, default animation sampling, and instance painting run synchronously on the caller's thread (the platform UI/main thread…)". Off-thread exceptions: Android Vulkan submit, macOS overlays, the opt-in `retained_layer` `ThreadedPresenter`, and a macOS-only Metal "PoseOnly" lease. Image decoding, media pipelines and GPU prewarming run on background pools. A two-thread app/render split is still "Target" ([ARCHITECTURE.md L72-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md#L72-L90); [PLAN.md L75-114](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/PLAN.md#L75-L114)).
- **CPU-first startup on Windows** [official doc]: "on Windows, Linux, and full-window web pages, opaque windows paint frame 1 immediately on `CpuPainter` … and hand over to the GPU in the background (`CpuFirst::Auto`, overridable via `RUNE_CPU_FIRST`), staying on `CpuPainter` at idle when only software adapters (WARP, lavapipe) exist" ([crates/rune/README.md L384-400](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md#L384-L400)).
- **Rest behaviour** [official doc]: idle windows draw zero frames and release spare layouts, images and GPU targets after 10 s idle ([crates/rune/README.md L384-405](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md#L384-L405); [docs/memory.md L39-50](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/memory.md#L39-L50)).
- **DPI**: per-monitor-aware v2 is used for display queries [code] ([rune-host/src/window/displays.rs L236-243](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/window/displays.rs#L236-L243)).

### Inferences
- Unlike GPUI on Windows (D3D11 only, no escape hatch; see the GPUI notes), Rune owns a D3D12 + DirectComposition presentation path with dirty-rect support. That is architecturally a good fit for a mostly static photo canvas: zero frames at rest, and only the changed region redrawn on hover or strip updates.
- The single UI thread means any heavy synchronous work in `view`/paint (or a large synchronous texture write, see Q2) blocks input. Decode and upload, however, are designed to stay off that thread.
- Maximise/restore glitches: Rune controls its own swap chain and DirectComposition tree, so Spica would no longer fight WebView2's compositor. But Rune's own resize sync is opt-in and documented as imperfect, and Windows maximise bugs have recently landed and been fixed (Q6). Whether maximise/restore is glitch-free on Spica's target hardware has to be tested; it is not proven.

### Gaps
- I found no Windows-specific frame-time or latency measurements for the new direct DX12 backend; the backend is days old.
- Whether `Present1` runs off the UI thread on Windows by default is unclear. A code comment mentions "`Present1` ran off the UI thread" as a possibility ([swapchain/policy.rs L133-134](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/swapchain/policy.rs#L133-L134)), while ARCHITECTURE.md lists no Windows off-thread present path.

## Q2. Image API: elements, inputs, decode thread, upload path, size limits, tiling, mips/filtering, caching/eviction, budgets, animation, ICC, HDR, EXIF

### Takeaway
Rune has a full image subsystem: a content-addressed `ImageCache` that yields `Image` handles whose `Pixels` an element draws with `El::pixels`/`pixels_fit`. It is far closer to a photo viewer's needs than GPUI's default path:
- decode, ICC conversion and linear-light mip generation all run **off the UI thread**;
- textures for images over 512 px are created and **every mip level is uploaded on background upload workers**;
- `Image::warm()` pre-uploads images that are not yet drawn;
- an optional process-wide **GPU residency budget** with global LRU;
- EXIF orientation, embedded-ICC→sRGB, and animated GIF/WebP/APNG;
- **Nearest** filtering for pixel peeping.

The main limits:
- a hard **8192 px per side** ceiling;
- a pure-Rust **scalar** JPEG decoder with no DCT-domain downscale;
- **no monitor ICC**;
- 8-bit SDR still images only;
- a default upload-worker LRU of **96 MiB**, which a single 20 MP image with mips already exceeds.

### Cited Findings
**Element API** [code]
- `El::pixels(&Pixels)` "scaled into the element's rect and clipped to its corner radius. The image can change without the view re-running". `pixels_fit(&Pixels, SurfaceFit::{Fit, Fill})` letterboxes or crops. `pixels_wrap` places the image at an arbitrary `[x,y,w,h]` rect that may extend outside the element. `surface_anchor` and `surface_unscaled` (1 texel = 1 device px) are also available ([rune-el/src/el/visuals/image.rs L1-130](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/visuals/image.rs#L1-L130)).
- `El::image_filter(ImageFilter::Linear | Nearest)`. Linear = "bilinear with prefiltered mips" (default); Nearest = "nearest-neighbour from mip level 0, matching CSS `image-rendering: pixelated`" ([image.rs L113-131](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/visuals/image.rs#L113-L131); [rune-image/src/place.rs L218-238](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/place.rs#L218-L238)).
- A ready-made zoom/pan component exists. `rune-kit-core::ImageZoom`/`Preview`/`Stage` (a port of OpenCode's `image-preview`) supports pinch or Ctrl+wheel zoom about the pointer, drag pan, double-click to 100%, √2 steps and a 0.3 s spring glide. It zooms by **re-laying out the image element** (`.absolute(x, y).size(w, h).live_offset(&zoom.pan)`), not by a layer transform. The default zoom range is `0.25..8.0` ([rune-kit-core/src/image_zoom/mod.rs L1-10, L622](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-kit-core/src/image_zoom/mod.rs#L1-L10); [image_zoom/stage.rs L177-180](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-kit-core/src/image_zoom/stage.rs#L177-L180)).

**How images are supplied** [code]
- `ImageCache::load(bytes)` (content-hashed with BLAKE3), `file(path, size_pt, scale)`, and `file_scaled`/`file_resized`, which decode then downsample to the display box in device pixels. Also `load_with_limits`, `svg`, `url`, `fetch_persistent`, and KTX2/`blocks` for BC7/ASTC block-compressed input ([rune-image/src/cache/load.rs L55-600](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs#L55-L600)).
- Raw pixels:
  - `ImageCache::rgba(w, h, Arc<[u8]>)` takes "Straight-alpha sRGB RGBA8. Validation, premultiplication and mips happen off-thread". It **hashes the full buffer** with BLAKE3 on the calling thread ([cache.rs L400-412](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache.rs#L400-L412)).
  - `ImageCache::rgba_into(&Pixels, …)` updates in place with no hashing. Images up to 64×64 finish inline; larger ones build mips on decoder workers, latest-wins per handle ([cache.rs L421-445](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache.rs#L421-L445)).
  - `Pixels::set/set_shared/replace/update_rects` is "the streaming path: no decoding or mip generation"; "their next frame uploads it" ([pixels/update.rs L60-75, L90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/pixels/update.rs#L60-L75)).
  - `Pixels::from_shared`/`set_shared(Arc<[u8]>)`: the maintainer says "cached `Arc<[u8]>` buffers upload straight into GPU staging with zero CPU memcpy" [official] ([#2545](https://github.com/anomalyco/rune/issues/2545)).
  - The only accepted pixel layout is straight-alpha RGBA8 (with a gamut tag); there is no BGRA input API [code] ([pixels/update.rs](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/pixels/update.rs)).
- Zero-copy GPU surfaces are supported for video: Windows D3D shared textures, NV12/P010 via `NativeSurface` ([ARCHITECTURE.md rune-media-surface](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md); [crates/rune/README.md L360-362](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md#L360-L362)).

**Decoders and threads** [code]
- `rune-image`: "Decode, ICC conversion and mip generation run off the UI thread on shared decoder workers, never in a view or a render frame" ([rune-image/src/lib.rs L1-5](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/lib.rs#L1-L5)). Jobs run on `rune_core::task::spawn` ([ARCHITECTURE.md L82](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md#L82)).
- JPEG uses first-party `rune-jpeg`: "Zero-dependency, `#![forbid(unsafe_code)]`, `#![no_std]` + `alloc` JPEG decoder". It handles baseline, extended and progressive DCT, with an "Exact 13-bit fixed-point Loeffler/LLM 8×8 integer IDCT (with DC-only fast path)", libjpeg-compatible fancy upsampling, and CMYK/YCCK ([rune-jpeg/src/lib.rs L1-26](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-jpeg/src/lib.rs#L1-L26)). A grep of `rune-jpeg/src` finds **no SIMD (`core::arch`), no threading and no scaled (1/2, 1/4, 1/8) IDCT**. The crate is ~3.8k lines.
- PNG/APNG and GIF use `rune-codecs`; WebP uses `rune-webp`. AVIF goes `dav1d.dll` → `heif.dll` → WIC on Windows; HEIF needs system libheif; JPEG XL uses `jxl-oxide`; EXR is clamped to [0,1] ([rune-image/Cargo.toml L56-129](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/Cargo.toml#L56-L129)).
- The scaled JPEG path decodes the **full-resolution RGB8** image, applies ICC, area-downsamples in linear light, then applies EXIF orientation. The unscaled path decodes straight to RGBA8. Both poll an `alive()` cancellation callback between stages ([rune-image/src/decode/jpeg.rs L1-4, L33-200](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/decode/jpeg.rs#L33-L200)).

**Size limits and tiling** [code]
- "Largest image side Rune decodes or accepts on native and web: 8192 pixels"; `MAX_PIXELS = 8192×8192`; `MAX_ALLOC = 256 MiB` ([rune-image/src/lib.rs L473-480](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/lib.rs#L473-L480)). `rgba*` rejects dimensions over 8192 ([cache.rs `RgbaError::DimensionsTooLarge`](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache.rs)).
- Larger sources are allowed **only for scaled loads**. `ImageLimits::with_max_source_side`/`_pixels`/`_alloc` let "trusted large rasters (panoramas, 50–200 MP camera photos, scans)" decode into "a bounded display-sized texture"; output is still capped at 8192 ([limits.rs L1-29, L130-160](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs#L1-L29); [cache/load.rs L499-535](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs#L499-L535)).
- The atlas also clamps to the device's `max_texture_dimension_2d` (`limit_side`) and "a decoded image draws from its largest mip that fits" ([atlas.rs L37-47](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/atlas.rs#L37-L47); [render-core upload/worker.rs L736-737](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-render-core/src/upload/worker.rs#L736-L737)).
- I found **no built-in tiling** of a single image across several textures.

**Upload path** [code]
- "Decoded still images with `width > 512 || height > 512`, images explicitly warmed with `Image::warm`, and all block-compressed images receive a dedicated per-image multi-mip GPU texture uploaded off the UI thread." Images of 512 px or less are packed onto shared 1024² shelf-atlas pages, batched into "a handful of instanced draw calls" ([rune-image/src/gpu_upload.rs L1-8, L97-112](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/gpu_upload.rs#L97-L112)).
- `ImageUploadWorker`: "Worker tasks … create multi-mip GPU textures and write every mip level off the UI thread, then atomically publish the finished `UploadedImageTexture` … so `Renderer::upload_images` binds it in O(1) with zero texture creation, clearing, or pixel writes on the UI thread". Its constants are `MAX_UPLOAD_WORKERS = 2` and `MAX_BATCH_JOBS = 16`, with a **LIFO** queue that "prioritiz[es] newest viewport requests" ([rune-render-core/src/upload/worker.rs L1-8, L88-140](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-render-core/src/upload/worker.rs#L1-L8)).
- `Image::warm()`: "Requests background decoding and off-UI-thread GPU texture upload for this still image ahead of drawing … wake the app when resident" ([rune-image/src/image.rs L213-220](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/image.rs#L213-L220)).
- The `Pixels::set` streaming path is uploaded by the renderer "by dirty rows, like the glyph atlas" during the frame ([pixels.rs L1-3](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/pixels.rs#L1-L3)). The frame's GPU step (on the UI thread) "uploads dirty glyph-atlas pages, image-atlas regions…" ([ARCHITECTURE.md L94](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ARCHITECTURE.md#L94)). The DX12 queue stages texture writes through the 2 MiB persistently mapped upload-slab ring ([dx12/upload/ring.rs L1-3](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/upload/ring.rs#L1-L3)).

**Mipmaps and filtering quality** [code]
- Mips are CPU-built **linear-light** area downsamples ("Linear-light mip chains, built whole on a cache worker") ([mips.rs L1-2](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/mips.rs#L1-L2)).
  - Images over 1024×1024 "build the full pyramid eagerly off-thread so painting never stalls".
  - Opaque images of 1024×1024 or less drawn 1:1 never allocate CPU sub-mips ([decoded.rs L18-24](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/decoded.rs#L18-L24)).
  - `ImageLimits::with_mips(false)` builds only level 0 ([limits.rs L227](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs#L227)).
- The CPU picks per element "the smallest prefiltered mip level … whose dimensions still cover both axes of `drawn`" (Linear), or level 0 for Nearest ([mips.rs L291-311, L703-720](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/mips.rs#L291-L311)). The shader then does "Hardware single-tap bilinear clamped" with `textureSampleLevel(…, 0.0)`, i.e. no trilinear and no anisotropy. Atlas UVs are clamped so neighbouring slots never bleed ([rune-render-core/src/shaders/shader.wgsl L311-340](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-render-core/src/shaders/shader.wgsl#L311-L340)).
- **Transformed layers are different**: content under `scale_xy`, `rotate_y` or `transform_matrix` is composited with a hand-written 4-tap bilinear from mip 0, with no Nearest and no mips. Issue #6372 is open; `layer_filter`/`layer_mips` are planned ([#6372](https://github.com/anomalyco/rune/issues/6372)). `ImageZoom` avoids this by resizing the element rather than transforming it (see above).

**Caching, eviction and budgets** [code]
- Shelf atlas (images of 512 px or less): `IMAGE_ATLAS_SIZE = 1024`, `IMAGE_ATLAS_MAX_PAGES = 12` (48 MiB), 3,072 slots. Unshown slots are evicted after a 90-frame grace (~0.75 s at 120 Hz). Off-screen incremental shelf writes are budgeted at 2 MiB/frame, while visible writes upload immediately ([atlas.rs L30-65](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/atlas.rs#L30-L65)).
- Upload-worker resident LRU: `DEFAULT_MAX_RESIDENT_BYTES = 96 MiB` on desktop (32 MiB on mobile) and `DEFAULT_MAX_RESIDENT_ENTRIES = 128`. Eviction pops oldest-first and always keeps the newest entry (`keep_newest`); stale entries are evicted after 2 s at rest ([worker.rs L88-99, L397-421](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-render-core/src/upload/worker.rs#L397-L421)).
- Optional process-wide `GpuBudget { resident, volatile }` (`ImageCache::set_gpu_budget` / `App::image_gpu_budget`): "retain off-screen image textures in global least-recently-used order up to `budget.resident` bytes". Mip levels of 64 px or less live on shared "tail" pages, so a low-res tail can stand in while the head is missing. "Backends without purgeable memory treat volatile textures as freed immediately" ([residency/types.rs L11-60](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/residency/types.rs#L11-L60); [cache.rs L361-376](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache.rs#L361-L376)). A grep finds no `OfferResources`/`ReclaimResources`/`MakeResident` in the DX12 backend.
- `ImageLimits::with_gpu_only(true)` "Releases decoded CPU pixel buffers for still images once uploaded to the GPU", re-decoding from the file or bytes after device loss, hide/wake, or a second window ([limits.rs L251](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs#L251)).
- Image memory is released at rest. If real image memos trigger `drop_images()`, it "clears the entire memo cache" ([docs/memory.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/docs/memory.md)).

**Animated images** [code]
- GIF, WebP and APNG animate. "An animation decodes every frame on the worker, and plays only while an element draws it in a shown window" ([cache/load.rs L55-77](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs#L55-L77)).
- By default all frames decode eagerly up to `max_alloc` (256 MiB). `with_stream_animations_over(bytes)` keeps frame 0, the encoded bytes and "at most two decoded frames driven by a shared background decoder thread"; `with_first_frame_only(true)` is also available ([limits.rs L160-215](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/limits.rs#L160-L215)).
- An `AnimationControl` transport exists ([#3817](https://github.com/anomalyco/rune/issues/3817)).

**Colour, HDR and orientation** [code unless noted]
- Embedded RGB ICC profiles (JPEG APP2, PNG `iCCP`, WebP `ICCP`, AVIF `colr`) are "converted to sRGB with relative colorimetric intent … untagged, sRGB-equivalent, non-RGB, oversized, or unreadable profiles leave pixels unchanged". This uses a first-party pure-Rust ICC engine ([cache/load.rs L55-77](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/cache/load.rs#L55-L77); [Cargo.toml L84 `icc`](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/Cargo.toml#L84)). Display P3 and BT.2020 images keep their gamut tag (`ColorGamut`) on 8-bit sRGB-transfer storage. The shader converts P3/BT.2020 to sRGB-linear when the frame blends in linear space ([lib.rs `ColorGamut`](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/lib.rs#L484-L500); [shader.wgsl L311-330](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-render-core/src/shaders/shader.wgsl#L311-L330)). CMYK profiles are not applied ("non-RGB … leave pixels unchanged").
- **Monitor ICC is explicitly not supported.** #7215 "colour-manage windows to the monitor's ICC profile" was closed as not planned on 2026-12-15. The maintainer argued that Windows 11 ACM, macOS and Wayland already map display colour, and that a LUT pass would bypass partial damage. Suggested workaround: a custom `Compositor` final pass [official] ([#7215](https://github.com/anomalyco/rune/issues/7215)).
- **HDR**: still images are 8-bit only, and EXR is clamped to [0,1] ([Cargo.toml exr](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/Cargo.toml)). Windows can opt into `App::wide_color(true)` with an `Rgba16Float` drawable; "non-Metal backends … keep `Rgba16Float`" ([rune-el/src/window/wide_color.rs L26-52](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/window/wide_color.rs#L26-L52)). HDR10/P010 video goes through `NativeSurface` ([#4940](https://github.com/anomalyco/rune/issues/4940)). I found no gain-map (Ultra HDR / ISO 21496) support in `rune-image` (grep).
- **EXIF orientation** is applied ("Pure-Rust EXIF orientation parsing and dihedral (D4) RGBA8 transforms"), and `intrinsic_size` reports oriented dimensions ([decode/orient.rs L1](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/decode/orient.rs#L1); [decode/jpeg.rs L78-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/decode/jpeg.rs#L78-L90)).

### Inferences
- **Point-by-point vs. GPUI's default image path** (from the earlier study):

  | Concern | GPUI default (Windows) | Rune (f89a243) |
  |---|---|---|
  | Upload thread | Full-size upload on the UI thread | Images over 512 px: texture creation and all mips uploaded on 2 background workers. `Pixels::set` streaming is uploaded in-frame on the UI thread |
  | Mipmaps | None | Linear-light CPU mip pyramid; CPU picks a level per draw, then bilinear |
  | Pre-warming neighbours | Not possible through the public API | `Image::warm()` |
  | Off-screen budget | 64 MiB | 96 MiB upload-worker LRU (keeps newest) + 48 MiB shelf atlas + optional `GpuBudget` global LRU |
  | ICC | None | Embedded RGB ICC → sRGB; P3/BT.2020 gamut tags; no monitor ICC |
  | Nearest for pixel peeping | No | `ImageFilter::Nearest` |
  | Raw GPU access | None on Windows | `Compositor`, `El::shader`, `rune::wgpu` facade (Q3) |

- **Memory arithmetic** for a 20 MP photo (5472×3648) at full resolution: 79.8 MB RGBA8, and ~106 MB with a full mip chain. That **alone exceeds the 96 MiB default upload-worker LRU**. Thanks to `keep_newest`, the newest image survives, but older full-res textures are evicted as soon as another lands. Spica's tier model therefore matters even more here than in WebView2. Use screen-sized preview images, e.g. 2560×1440 ≈ 14.7 MB, or ~19.6 MB with mips. About 4 of those fit the default worker LRU, so neighbour warming of ±2 images is realistic. Load full-resolution only on zoom.
- **Full-resolution decode will probably be slower than Spica's current Rust decode** if Rune's own `rune-jpeg` is used: it is scalar, single-threaded and `forbid(unsafe)`, whereas zune-jpeg has SIMD paths. After decode, a >1024 px image also gets a full linear-light mip pyramid on the CPU. Spica should keep its own decode (zune-jpeg + fast_image_resize) and feed `ImageCache::rgba_into` (mips off-thread) or `Pixels::set_shared` (no mips, zero-copy staging, but uploaded in-frame on the UI thread). This avoids the codec but not Rune's mip pass on the `rgba_into` route.
- **Pixel peeping above 8192 px per side** (e.g. a 61 MP 9504×6336 sensor, panoramas) is impossible as one Rune image. The app would have to cut the source into tiles of 8192 px or less and lay out several `El::pixels` children. That is doable with absolute positioning, but it is custom work.
- **10–2000% zoom**: the element-resize approach (as in `ImageZoom`) gets Nearest at high zoom and proper mips when zoomed out. The 8.0 maximum in `ImageZoom` is a policy constant in app-level kit code.

### Gaps
- No measured numbers for native Rune image decode, mip-build or upload latency on Windows (I searched the repo, changelog and issues). Specifically, a 20 MP `rune-jpeg` decode time, the linear-light mip-build time, and the D3D12 upload time on the worker are all unknown. Spica would have to benchmark them.
- I did not determine how the 96 MiB upload-worker LRU and the optional `GpuBudget` interact when both are active, or what the element draws while a warmed or evicted head is still uploading (a tail, the previous frame, or nothing). That matters for Spica's PLACEHOLDER_dur metric.
- I did not confirm whether `Pixels::set` of a >512 px frame goes to a standalone texture or the shelf atlas. `atlas/standalone.rs` mentions a "synchronous fallback upload handoff", so a large in-frame UI-thread copy is likely but unmeasured.

## Q3. Can application code drop down to custom GPU drawing?

### Takeaway
Yes, more than in GPUI. Rune exposes:
- a `Compositor` hook that takes over frame encoding;
- per-element WGSL fragment shaders (`El::shader`) with up to 4 auxiliary `Pixels` textures;
- `El::effect` slots painted by app code;
- `rune::wgpu`, a wgpu-shaped facade over Rune's own GPU API (`rune_gpu::*`);
- D3D12↔D3D11 shared-texture/fence interop and zero-copy `NativeSurface` import.

### Cited Findings
- `Compositor`: "an app takes over drawing each frame (lighting, effect layers) while Rune keeps layout, animation, input, the window and the headless tooling". To paint at `El::effect` slots, the app draws the frame with `Renderer::draw_with` and paints in its hook "in painter order, inside the slot's isolated layers" [code] ([rune-host/src/compose.rs L1-40](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/compose.rs#L1-L40)).
- `rune::wgpu` is now just `pub use rune_gpu::*` (plus WGSL compiler registration): "`wgpu` types for `Compositor`, `Frame` and `GpuHandle`" [code] ([crates/rune/src/lib.rs L1046-1052](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/src/lib.rs#L1046-L1052)). Rune-gpu ships facade-parity tests (`facade_parity_tests.rs`) and runtime WGSL compilation hooks (`rune-wgsl`, lazily `d3dcompiler_47.dll` on Windows) [code] ([rune-gpu/Cargo.toml L36-39](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/Cargo.toml#L36-L39); [dx12/mod.rs L4](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/mod.rs#L4)).
- `El::shader(ElementShader)`: WGSL fragment shaders with helpers `rune_sample(uv)`, `rune_sample_srgb`, `rune_tex0..3` (auxiliary `Pixels` slots), and `params: array<vec4<f32>, 16>`. "When shaders cannot run (on `CpuPainter`, … or if WGSL compilation/validation fails), Rune draws the element unshaded" [code] ([rune-el/src/el/shader.rs L488-525](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-el/src/el/shader.rs#L488-L525)).
- Windows interop: "lazy System32-only D3D11 device creation on Rune's active D3D12 adapter, cross-API shared fences … and cross-API shared 2D render-target textures", used by Media Foundation video and by resize sync [code] ([rune-gpu/src/d3d11_interop.rs L1-7](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/d3d11_interop.rs#L1-L7)). `NativeSurface` imports "Windows D3D shared textures" zero-copy [official doc] ([crates/rune/README.md L360-362](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune/README.md#L360-L362)).
- Limitation of `El::shader`: it runs on the untransformed layer at the layer's own resolution, so it "can't shade at output pixels". An output-space composite shader was declared out of scope [third-party issue / official reply] ([#6372](https://github.com/anomalyco/rune/issues/6372)).
- App-owned GPU device: `Gpu::try_from_wgpu(instance, adapter, device, queue)` + `App::with_gpu` lets the app hand Rune a device it created [code] ([rune-host/src/render/device.rs L129-142](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-host/src/render/device.rs#L129-L142)).

### Inferences
- If the built-in image path falls short, Spica has several options: sampling quality (Lanczos/bicubic downscale at fit, sharpening, display-ICC LUT), a tiled full-resolution renderer, or GPU-side JPEG/BC7 work. Each can be built as an `El::shader` (per-element), a `Compositor` pass, or a `NativeSurface` fed from Spica's own D3D11/D3D12 code. None of these exist in GPUI on Windows.
- The facade's API surface may still change after the wgpu retirement; issue #9785 shows parts of wgpu's API, e.g. `RenderBundle`, being dropped or re-added. Any custom GPU code would be tied to Rune's internal API churn.

### Gaps
- I did not read the full `rune_gpu` public surface to confirm whether raw `ID3D12Device`/`ID3D12CommandQueue` pointers are exposed to apps, as opposed to only the facade types.

## Q4. Cost of moving image bytes/pixels between JS and the native renderer (vs. Tauri custom protocol)

### Takeaway
Mostly **not applicable**: a Rune app is a single native Rust process with no JS runtime on the image path. Decoded pixels move between Rust threads as `Arc<[u8]>` buffers, which the maintainer says go into GPU staging with zero CPU memcpy. Two JS-facing layers exist: `rune-embed`, an incremental tree-patch protocol for external runtimes, and `rune-psychoscript`, a sandboxed pure-Rust JS engine for UI plugins. Neither carries image or pixel operations, so Spica's React layer could not keep driving images.

### Cited Findings
- Electron migration guide: "Direct state mutations replace IPC … There is no serialization boundary, preload script, or channel registry"; "a Rune app ships as one native binary and runs one process" [official] ([ELECTRON.md L9-16, L88-90](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md#L88-L90)).
- `rune-embed`: "External-runtime embedding API for driving a retained Rune element tree from outside Rust" via `Patch` ops (`Create`, `PatchProps`, `SetText`, …, `ScrollIntoView`), NDJSON over stdio, or wasm-bindgen [code] ([rune-embed/src/lib.rs L1-30](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-embed/src/lib.rs#L1-L30)). A grep for `pixels`/`image` in `rune-embed/src` returns nothing.
- `rune-psychoscript`: "Pure-Rust PsychoScript (JavaScript) plugin engine for Rune UIs", whose `render(view)` builds `El` nodes via `@rune/ui` [code] ([rune-psychoscript/src/lib.rs L1-20](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-psychoscript/src/lib.rs#L1-L20)).
- Zero-copy shared buffers: "`Pixels::from_shared` and `set_shared` take `Arc<[u8]>` … cached `Arc<[u8]>` buffers upload straight into GPU staging with zero CPU memcpy" (maintainer, PR #3222). The same thread reports that before the fix, "a rendered tile was copied about four times" [official] ([#2545](https://github.com/anomalyco/rune/issues/2545)).
- On the web target only, the browser decodes most formats, and Rune hit main-thread costs there. #8177: "full-size image loads read pixels back on the main thread (getImageData + copy + mip 0 in one ~155 ms task for a 12 MP photo); upload the ImageBitmap with copyExternalImageToTexture", since closed [official issue title] ([#8177](https://github.com/anomalyco/rune/issues/8177)).

### Inferences
- Spica's current path is: Rust decode → resize → JPEG **re-encode** to a disk cache → custom protocol (cross-process to WebView2) → Chromium `createImageBitmap` **decode again** → canvas → Chromium GPU process upload. In Rune the equivalent is: Rust decode → resize → `Arc<[u8]>` RGBA → (optional off-thread mip build) → D3D12 upload on a worker or from staging. That removes one JPEG encode, one JPEG decode, one IPC copy and the cross-process GPU hop per displayed tier. The on-disk preview cache could stay as JPEG for disk size; the in-memory hand-off becomes RGBA.
- The price is rewriting all React UI (thumbnail strip, overlays, menus, settings) as Rust `El` trees. `rune-embed` could in principle keep a JS UI shell, but images would still have to be supplied from the Rust side.

### Gaps
- There is no published measurement of `Pixels::set_shared` / `rgba_into` latency for large buffers on Windows.

## Q5. Performance evidence (official vs. independent), including anything about images

### Takeaway
Official numbers are good on footprint and startup: a Windows 11 single-window private working set of 22–70 MB on D3D12, and OpenCode's "as low as 40 MB CPU / 90 MB GPU". Independent measurements are almost absent; the one detailed user report on Windows shows ~50 fps stutter on an Intel HD 630 in a heavy app. I found **no native image decode/upload/frame-time numbers** at all. The only image numbers are from the web target.

### Cited Findings
**Official measurements / claims**
- Windows 11 private working set, `examples/hello-floor` (one window with text, read after 8 s) [official measurement] ([ELECTRON.md L88-98](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md#L88-L98)):
  - CPU painter only (`RUNE_CPU_FIRST=only`): **9.5 MB** (Intel Iris Xe) / **9.7 MB** (RTX 3080 Ti).
  - Default D3D12 GPU window: **22.2 MB** / **69.6 MB**. "Bare frameworkless D3D12 frame takes 5.4 MB (Intel) / 60.2 MB (RTX); Rune's own share is ~9.4–16.8 MB."
- OpenCode v2.6.0: "Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers." No startup or frame-time figures are given [official claim] ([opencode changelog v2.6.0](https://opencode.ai/changelog/v2.6.0)).
- Windows first-input latency fix: "a click posted as the first frame showed: handled 41-58 ms after it before, 13-15 ms after" (OpenCode). Before the fix, 30–50 ms of `on_ready`, drop target, GPU start and a11y work ran in one turn after the first frame [official] ([CHANGELOG.md L2979](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md#L2979)).
- Startup from a document-viewer report (#2545, maintainers and contributors) [official/contributor]: macOS "about 63–72 ms from exec to the first presented frame" (M5 Max under load); Linux launch to first page ~18–22 ms. Windows (UHD 620): DXC cut pipeline builds from 5.6–7.3 s (FXC) to 1.4–3.0 s. Live scroll/pinch: "0.1 ms median frame CPU" with `live_only` ([#2545](https://github.com/anomalyco/rune/issues/2545)).
- A GPU first frame through a D3D12 translation layer (vkd3d under Wine, not real Windows) went from 990 ms to 23 ms by pre-warming pipelines off the app thread [official] ([CHANGELOG.md, "Linux: the thread that makes a CPU-opened window's GPU…"](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md)).
- Targets, not measurements [official]: cold launch to first frame Mac p50 ≤ 150 ms; input → present p50 ≤ 8.3 ms at 120 Hz; at rest 0 GPU submissions and ≤ 50 MiB Mac RSS. "Reserved-hardware wall-clock gates remain Target" ([PLAN.md L192-210](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/PLAN.md#L192-L210)).
- Launch benchmark harness: `perf/launch.bench.ts` (strobe) times `examples/launch-floor` through `main.entered`, `window.native`, `frame.first.presented` and `input.ready`. On Windows, "the window's first frame is the CPU's", with separate GPU hand-over marks. No result files are committed [code] ([perf/launch.bench.ts L1-30](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/perf/launch.bench.ts#L1-L30)).

**Third-party / user reports**
- #7923, "UI animations stutter and drop frames on Windows" (user, opencode-dev on an Intel HD 630, 237 tabs). Animations ran at ~42.7–54.7 fps. Median `workMs` was 9.9 ms with a11y active vs 4.5 ms with it skipped, and p95 19.2 vs 17.4 ms. There were recurring ~1 Hz redraw stalls of 15–19 ms, one 16.25 ms `upload` stall, and "About 49 MiB of pinned image atlas memory". It was closed as done via PR #7934, whose contents I did not read [third-party] ([#7923](https://github.com/anomalyco/rune/issues/7923)).
- Secondary coverage repeats OpenCode's "10 to 100x faster and lighter" claim and notes "Reproducible benchmark methodology would be needed". It also reports "Zero automated tests by policy" for the **opencode-rune app**. That does not describe the Rune framework repo, which has 2,852 `*_tests.rs` files and a Windows CI shard (`windows-latest`) [third-party; contradicted for the framework by code] ([alphasignal.ai, 2026-11-27](https://alphasignal.ai/news/opencode-rune-rebuilds-its-desktop-client-in-rust-for-100x-faster-performance); [.github/workflows/linux-windows-tests.yml L291-295](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/.github/workflows/linux-windows-tests.yml#L291-L295)).
- braindetox.kr (2026-11-07) has no performance numbers and says so [third-party] ([braindetox.kr](https://braindetox.kr/en/posts/rune_rust_native_gpu_ui_framework.html)).

**Image-specific numbers (web target only)**
- #8177: a 12 MP photo cost a ~155 ms main-thread task (getImageData + copy + mip 0) before the fix ([#8177](https://github.com/anomalyco/rune/issues/8177)).
- #8198: "each standalone photo counts as a whole page against IMAGE_ATLAS_MAX_PAGES (12) … scrolling >12 photos re-uploads full mip chains on every re-entry (16 photos / 44 MB: 19-25 MB writeTexture per scroll pass)", since closed ([#8198](https://github.com/anomalyco/rune/issues/8198)).

### Inferences
- Against Spica's remaining costs:
  - **WebView2 init (~500 ms)**: Rune's CPU-first first frame plus background D3D12 hand-over should put the first visible frame in the tens of milliseconds on Windows. That is plausible from the Linux/macOS numbers and the Windows input-latency entry, but there is no published Windows exec-to-first-frame number.
  - **Multi-process memory**: one process, ~22–70 MB baseline before images.
  - **Chromium full-res decode (~381 ms) and ZOOM_full (~422 ms)**: these depend entirely on which decoder Spica uses and on Rune's mip build and upload. They are unmeasured, and with `rune-jpeg` (scalar) they could be no better or worse; see Q2.
  - **Warm navigation (already ~10–16 ms)**: if the next image is already resident (warmed), navigation in Rune is one commit plus one frame. Little headroom remains here, so it is not a reason to migrate.
- The GPU-side baseline (60.2 MB for a bare D3D12 frame on an RTX 3080 Ti) is driver overhead that any native D3D12 app pays. Spica's WebView2 GPU process pays a similar cost.

### Gaps
- There are no independent Windows benchmarks of Rune (startup, memory under image load, frame time), and no Rune image-pipeline benchmarks on native targets.

## Q6. Known limitations, bugs and open issues relevant to image-heavy apps

### Takeaway
Rune is very young (issue numbers went from ~#135 in early November to ~#10,400 by 2026-12-20) and agent-maintained. It is closing bugs quickly, but it has had Windows-specific crashes and stutter in the last two weeks. Its GPU backend was replaced days ago, and some image-relevant gaps are explicitly out of scope: monitor ICC, and sampling of transformed layers (now planned).

### Cited Findings
- **Maturity signals** [official/code]: pre-release; pin `dev` revs; no PRs accepted ([README.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/README.md)). 67 open issues and 23 open PRs at fetch time ([repo page](https://github.com/anomalyco/rune)). The earliest issue seen is #135, "Support HDR video input and window output" (2026-11-06) ([#135](https://github.com/anomalyco/rune/issues/135)). The docs lag the code on the backend (see the volatility warning).
- **Windows crashes and rendering bugs (closed, recent)** [third-party issue titles]:
  - #8165 "Windows: maximizing crashes the app (0xC000041D) on Rune dev 1304df3b with GPU rendering" (2026-12-16) ([#8165](https://github.com/anomalyco/rune/issues/8165)).
  - #9181 "BitBlt capture produces stale frames and corrupted regions when GPU-rendered Rune windows are resized" ([#9181](https://github.com/anomalyco/rune/issues/9181)).
  - #7273 "WM_DPICHANGED resizes maximized windows … overflowing the monitor work area" ([#7273](https://github.com/anomalyco/rune/issues/7273)).
  - #9648 "borderless fullscreen leaves taskbar on top and retains WS_MAXIMIZE", fixed in the current changelog ([#9648](https://github.com/anomalyco/rune/issues/9648); [CHANGELOG.md](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md)).
  - #7923 Windows stutter (Q5).
- **Open, image-relevant**:
  - #6372 transformed layers: bilinear from mip 0, no Nearest, no mips (reopened 2026-12-19 for `layer_filter`/`layer_mips`) ([#6372](https://github.com/anomalyco/rune/issues/6372)).
  - #7417 "Gradients and blurred shadows show bands on 8-bit render targets" ([#7417](https://github.com/anomalyco/rune/issues/7417)).
  - #10348 "unlucky positioning of image" (2026-12-19) ([#10348](https://github.com/anomalyco/rune/issues/10348)).
  - #10342 "Mask filters, image filters and layer effects" (feature request) ([#10342](https://github.com/anomalyco/rune/issues/10342)).
- **Won't fix**: #7215 monitor-ICC colour management on Windows and X11 ([#7215](https://github.com/anomalyco/rune/issues/7215)).
- **Recently added, photo-relevant (closed as done)**:
  - #7398 "scale down large images from raw pixels" ([#7398](https://github.com/anomalyco/rune/issues/7398)).
  - #9306 "off-thread image resize, EXIF uprighting, crop, and encode" ([#9306](https://github.com/anomalyco/rune/issues/9306)).
  - #6106 block-compressed (ASTC, BC7) image input ([#6106](https://github.com/anomalyco/rune/issues/6106)).
  - #9312 a persistent bounded disk cache for remote images ([#9312](https://github.com/anomalyco/rune/issues/9312)).
  - #7980 `ImageZoom` measuring and clamping fixes ([#7980](https://github.com/anomalyco/rune/issues/7980)).
  - #7692 a pure-Rust HEIC fallback ([#7692](https://github.com/anomalyco/rune/issues/7692)).
- **Hard limits in code**: 8192 px per side and 256 MiB per decoded buffer (Q2); `ResizeSync` off by default; legacy Intel, WARP and pre-2004 Windows 10 forced to whole frames (Q1).
- **Windows file associations**: Windows `open-file` forwarding is still tracked as a gap in #5273. Receiving OS-opened files works on macOS and Linux only ([ELECTRON.md L61](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md#L61)). This matters for a photo viewer launched by double-clicking a file, though `single_instance` arguments via `App::on_open_args` exist ([CHANGELOG.md, "single_instance: byte-safe OsString arguments…"](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/CHANGELOG.md)).

### Inferences
- For Spica, the stability risk is concentrated in exactly the areas Spica cares about: Windows maximise/resize, the DX12 present path, and GPU memory. Pinning a rev means freezing a codebase that moves hundreds of commits a week. Not pinning means absorbing churn. Either way, Spica's existing bench gates (NAV_visible, ZOOM_full, visual E2E) would be needed for every Rune bump.
- Windows file-association forwarding is listed as partial. Spica would need to check the double-click-to-open flow, possibly via `single_instance` + `on_open_args`.

### Gaps
- I read only issue titles (via search) for most of these. I did not read the bodies of #8165, #9181, #7417, #10348 or #5273, nor the fixing PRs, e.g. #7934.

## Q7. Net assessment for Spica: what a Rune rebuild would gain or lose vs. the current WebView2 implementation

### Takeaway
Technically, Rune's image path is the most photo-viewer-friendly native option examined so far: off-thread decode and upload, warm-ahead, mips, Nearest, embedded ICC, EXIF, animated GIF, D3D12 + DirectComposition, single process, ~22–70 MB baseline. It directly addresses Spica's WebView2-specific costs: ~500 ms init, multi-process memory, the cross-process image hop and compositor glitches. It does **not** automatically fix the full-resolution decode and ZOOM_full costs, which hinge on the decoder and on Rune's CPU mip build. It brings significant risks: a full UI rewrite in Rust, an 8192 px cap, no monitor ICC, and extreme API and backend churn in a pre-release framework.

### Cited Findings
- See Q1–Q6 for the individual facts. In short:
  - D3D12 + DirectComposition flip model with dirty rects ([dx12/swapchain.rs L1-4](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-gpu/src/dx12/swapchain.rs#L1-L4)).
  - Off-thread upload of every mip ([upload/worker.rs L1-8](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-render-core/src/upload/worker.rs#L1-L8)).
  - `Image::warm` ([image.rs L213-220](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/image.rs#L213-L220)).
  - 8192 px cap ([lib.rs L473-480](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-image/src/lib.rs#L473-L480)).
  - Scalar `rune-jpeg` ([rune-jpeg/src/lib.rs L1-26](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/crates/rune-jpeg/src/lib.rs#L1-L26)).
  - Monitor ICC won't fix ([#7215](https://github.com/anomalyco/rune/issues/7215)).
  - Windows footprint ([ELECTRON.md L88-98](https://github.com/anomalyco/rune/blob/f89a243c4c26616d73d5c2773ac441ced71c4ae3/ELECTRON.md#L88-L98)).

### Inferences
- **Likely gains** (all [inference]):
  1. Startup: no WebView2 environment creation, and a CPU-first first frame.
  2. Memory: one process, no Chromium renderer or GPU process. Image memory becomes explicit and budgetable (worker LRU, `GpuBudget`, `gpu_only`).
  3. Navigation tiers map naturally: `file_scaled`/`rgba_into` preview tier + `warm()` for neighbours + full-res on zoom. Shared tail mips (64 px or less) could serve as an instant placeholder.
  4. No JPEG re-encode/decode round-trip between Rust and the display.
  5. Maximise/restore runs through Rune's own swap chain. That avoids WebView2 compositor glitches, but needs testing given #8165 and #9181.
  6. A custom-shader escape hatch (`El::shader`, `Compositor`) for high-quality resampling or a display-ICC LUT.
- **Likely losses or risks** (all [inference]):
  1. A complete UI rewrite in Rust, losing the React/TS code, oxlint/vitest tests and Playwright E2E (Rune offers its own headless snapshot and script tooling instead).
  2. Images over 8192 px per side need app-side tiling for 1:1 viewing.
  3. No monitor-ICC colour management. Rune relies on Windows 11 ACM, so verify what Spica/WebView2 does today before claiming parity.
  4. Only 8-bit SDR stills.
  5. Rune's own JPEG decoder is likely slower than zune-jpeg for 20 MP, so keep Spica's decoder. Rune still adds a CPU linear-light mip pass for large images unless Spica uses `Pixels::set_shared` (UI-thread upload, no mips) for the full-res tier.
  6. Default GPU caches (96 MiB worker LRU) are sized for UI, not photos, so `GpuBudget` tuning is needed.
  7. API and backend churn: the DX12 backend replaced wgpu within the last week, and the docs are stale.
  8. Windows `open-file` forwarding is still partial.
- **Validation path before any commitment** (suggested): a spike app on a pinned rev that measures:
  1. cold exec→first-frame on Windows;
  2. NAV_visible with screen-sized previews fed via `rgba_into`, warmed ±2;
  3. ZOOM_full with zune-jpeg decode + `Pixels::set_shared` vs `rgba_into`;
  4. maximise/restore and live-resize visual behaviour on the target GPUs;
  5. private working set with 5 previews + 1 full-res resident.

### Gaps
- Every quantitative image-path claim for Rune on Windows is unmeasured. Monitor-ICC parity with WebView2 was not researched here. I did not verify whether Spica currently supports sources above 8192 px at 1:1, so the impact of Rune's cap on Spica's feature set is unconfirmed.
