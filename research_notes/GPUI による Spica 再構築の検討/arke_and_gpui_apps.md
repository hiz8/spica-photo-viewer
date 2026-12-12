# Arke and other third-party GPUI desktop apps: evidence on feasibility, effort and performance (as of 2026-12-12)

Method note: Arke, Pixora, Lumia, reveal, Handpic, rustyfiles and the awesome-gpui catalog were **cloned and read directly** on 2026-12-12 (the GitHub REST API was denied for this session, but `git clone` and raw.githubusercontent.com worked). Line counts, commit counts and tag dates below are my own measurements from those clones, cited to the repository. Star counts come from the shields.io GitHub badge endpoint on 2026-12-12 (rounded, e.g. "10k").

## Q1. Arke: what is it, how is it built, how does it render images, and what does the repo reveal?

### Takeaway
Arke is **not an image viewer**. It is a Windows 10/11 **file explorer** (File Explorer replacement) built on GPUI, which includes a justified-layout "Photos view", thumbnails and a Quick Look image/video preview with zoom/pan. It is the strongest public evidence that GPUI can ship a large, image-heavy Windows app (about 10k stars a month after launch), but it does so on a **pinned weekly GPUI snapshot (`gpui-pre =0.3.14`) with heavily patched vendored copies** of GPUI's core, Windows and Linux crates (dozens of documented patches).

### Cited Findings

**Identity, platform, license, popularity**
- Tagline: "A file explorer for Windows that never freezes. GPU-rendered, written in Rust, one small exe." Badges: Windows 10 | 11, AGPL-3.0. Installer and portable exe for x64 and ARM64, plus Scoop. — [Arke README](https://github.com/Koimsurai/Arke/blob/main/README.md)
- GitHub repo page (2026-12-12): about 10.1k stars, 423 forks, 1,148 commits on `main`, topics `file-explorer, file-manager, gpui, rust, windows, windows-11`. — [GitHub: Koimsurai/Arke](https://github.com/Koimsurai/Arke)
- License `AGPL-3.0-only`; Copyright 2026 Koimsurai. — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml), [NOTICE](https://github.com/Koimsurai/Arke/blob/main/NOTICE)
- Linux/macOS: the README FAQ says "Not yet. `crates/core` is mostly platform-independent, but the parts that make Arke fast on Windows (the MFT index, shell integration) are Windows-specific." But a Linux port is in progress: `wip/linux-wave1` was merged on 2026-12-12, with commits such as "build(linux): open windows through GPUI's X11 and Wayland platforms" and "perf(linux): share GPUI's pipelines between windows" (2026-12-09/10). — [README](https://github.com/Koimsurai/Arke/blob/main/README.md), [commits](https://github.com/Koimsurai/Arke/commits/main)
- Stated motivation and design goals ("Why Arke"): "It stays responsive. Listing, sorting, thumbnails, search and file operations all run off the UI thread"; whole-disk file-name index; tabs, workspaces and split panes; shell extensions run out of process "so a buggy one can't take Arke down". — [README](https://github.com/Koimsurai/Arke/blob/main/README.md)
- Acknowledgements: "Arke is built on GPUI, the UI framework of the Zed editor"; the look "owes a lot to the Files app"; the tab sidebar is "a nod to the Arc browser". Featured in Ruan Yifeng's tech weekly #420 (2026-11) and listed in awesome-gpui. — [README](https://github.com/Koimsurai/Arke/blob/main/README.md)
- Scope rules ("What Arke won't do"): no in-app plugins, no telemetry, "anything that makes Arke slower" is rejected, and no pull requests "until around 1.0". — [README](https://github.com/Koimsurai/Arke/blob/main/README.md)
- Fake download sites (`arke-explorer.com`, `github.com/arke-file-explorer`) "serve malware". This is pinned as issue #1034. — [README](https://github.com/Koimsurai/Arke/blob/main/README.md), [Issues](https://github.com/Koimsurai/Arke/issues)
- Hacker News submission (2026-12-07): 2 points, 0 comments. Arke's traction came mostly from Chinese-language communities: the README thanks LINUX DO, and Simplified and Traditional Chinese are first-class locales. — [HN item 50799512](https://news.ycombinator.com/item?id=50799512), [README](https://github.com/Koimsurai/Arke/blob/main/README.md)

**Crate layout**
- Workspace members: `crates/core, formats, app, indexd, notes, platform, remote, ui, video, video-host`, plus `tools/genfiles, genicon, xtask`. Edition 2024, `rust-version = "1.100"`, version 0.12.3. — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml)
- "Only `arke-app` and `arke-ui` depend on GPUI." `arke-platform` holds every OS call behind neutral types. `arke-indexd` is the optional search service (NTFS MFT plus USN journal on Windows). `arke-video` and `arke-video-host` handle video. Dependencies only point down the table, and Cargo enforces it. — [docs/architecture.md](https://github.com/Koimsurai/Arke/blob/main/docs/architecture.md)
- Rendering rules: "`render` draws. It doesn't talk to the system, write files, or build a copy of the state only to compare it with the last frame's"; change detection uses revision counters; long lists are shared as `Arc<[T]>`/`Rc<[T]>` and are not cloned per frame. — [docs/architecture.md](https://github.com/Koimsurai/Arke/blob/main/docs/architecture.md)
- Strict lints: clippy `pedantic`, `unwrap_used`/`expect_used` warn, `undocumented_unsafe_blocks` deny, std locks disallowed in favor of `parking_lot`, and source checks that forbid Windows calls in shared code. — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml), [docs/architecture.md](https://github.com/Koimsurai/Arke/blob/main/docs/architecture.md)
- Toolchain pinned to `1.100.0` "so a new stable release can't break the build with new clippy lints". — [rust-toolchain.toml](https://github.com/Koimsurai/Arke/blob/main/rust-toolchain.toml)
- Dev profile compiles all dependencies at `opt-level = 2` because "unoptimized GPUI rendering is misleadingly slow". Release uses fat LTO with `codegen-units = 1`, and deliberately not `panic = "abort"` ("a panic on a worker thread should fail that job, not the whole app"). — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml)

**GPUI version and pinning**
- Cargo.toml comment: "The official `gpui` on crates.io stopped at 0.2.2; `gpui-pre` is a weekly snapshot of Zed (0.3.14 = zed@f126950). The API changes between snapshots, so the version is pinned." Declared as `gpui = { package = "gpui-pre", version = "=0.3.14" }`, with `gpui_platform` and `gpui_windows` pinned the same way. The equivalent git source is given as `rev = "f126950"`. — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml)
  - Update: the official `gpui` crate has since been published as **0.3.0 on 2026-12-09**, with repository `zed-industries/gpui`. — [crates.io API: gpui](https://crates.io/api/v1/crates/gpui)
- No gpui-component or gpui-kit. Arke ships its own design system in `arke-ui` (Button, IconButton, Switch, Dropdown, Dialog and more, each a GPUI `RenderOnce`). — [docs/architecture.md](https://github.com/Koimsurai/Arke/blob/main/docs/architecture.md)
- `[patch.crates-io]` replaces `gpui-pre`, `gpui-pre-windows`, `gpui-pre-linux`, `gpui-pre-wgpu`, `accesskit_windows` and `xim-ctext` with patched copies in `third_party/`. Changes are kept as patch files, and `cargo xtask gpui-patches apply|export|check` re-bases them on each gpui-pre upgrade. — [third_party/README.md](https://github.com/Koimsurai/Arke/blob/main/third_party/README.md), [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml)
- Size of the patch burden (my count of top-level list entries in third_party/README.md): about 48 changes to `gpui-pre-windows`, 27 to `gpui-pre`, 11 to `gpui-pre-linux` and 3 to `gpui-pre-wgpu`. The vendored copies total about 142k lines of Rust (gpui-pre about 98k, windows about 17k, linux about 20k, wgpu about 6.6k). — [third_party/README.md](https://github.com/Koimsurai/Arke/blob/main/third_party/README.md)
- Examples of GPUI-on-Windows problems Arke had to patch, quoted from its own notes:
  - **Idle vsync**: "Upstream, the `VSyncProvider` thread invalidates every window on every vblank, so an idle Arke woke its UI thread about twice per refresh (about 1,300 context switches a second at 164 Hz), minimized, or with no window at all in the tray." Arke added a frame gate and calls it "Worth offering upstream (Zed has the same loop)."
  - **Depth buffer memory**: "a window now takes 12 bytes per pixel on frames without opaque rectangles and 16 with them (upstream: 16 always)", which is about 21 MB more for a maximized 2880x1800 window. "On GPUs that share system memory (integrated graphics), that memory counts as the process's private bytes."
  - **RTL text in DirectWrite**: carries zed-industries/zed#67281, "still open upstream"; Arabic, Hebrew and Persian otherwise "came out reversed".
  - **Drag threshold**: upstream uses 2 px; Windows' `SM_CXDRAG` is usually 4 px.
  - **Touchpad gestures**: Direct Manipulation gestures did not work over an idle window.
  - **Ctrl detection**: wheel-message Ctrl detection was fixed for touchpad pinch.
  - **Older Windows 10**: DWM dark-mode attribute fixes for builds 1809 to 1909.
  - **Video surfaces**: a `SharedTexture` surface on Windows, because "Upstream's surface takes only a CoreVideo buffer (macOS)".
  - **Image codecs**: `image` features trimmed to bmp, gif, jpeg, png, rayon, tiff and webp.

  Source: [third_party/README.md](https://github.com/Koimsurai/Arke/blob/main/third_party/README.md)
- Git history: 47 commits mention "gpui" in the message. Recent ones include "fix(gpui): draw variable fonts at the weight asked for" (2026-12-11) and "fix(gpui): keep X11 windows opaque where lavapipe can't draw 32-bit ones" (2026-12-10). — [commits](https://github.com/Koimsurai/Arke/commits/main)

**Image and media pipeline (how images reach GPUI)**
- Images are turned into `gpui::RenderImage` built from `image::Frame` (BGRA), i.e. `Arc::new(RenderImage::new(vec![image::Frame::new(buffer)]))`, and drawn with GPUI's `img()` element. In the Photos view, `tile_picture(image: Arc<RenderImage>, …) -> gpui::Img`. — [crates/app/src/media.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/media.rs), [crates/app/src/explorer/view/photos.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/explorer/view/photos.rs)
- Decoders: `image` 0.25 (png, jpeg, gif, bmp, webp, tiff, ico), pinned to "same version as gpui so decoded frames can be handed over directly". `jpeg-decoder` decodes JPEG thumbnails "at 1/2 to 1/8 size in the DCT, so a big photo is never held at full size". `resvg` 0.46 handles SVG. Neither zune nor WIC is used for decoding pictures. — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml)
- Thumbnail pipeline (module doc of media.rs):
  - Threads and caching: "up to 3 background threads" decode. A compressed copy of each thumbnail is kept in memory and on disk, "so seeing it again costs a 0.1–0.2 ms decode instead of reading the original".
  - Large JPEGs: a big JPEG often uses "the preview its EXIF block carries, read with the file's first 128 KB alone".
  - Request order: "The visible tab calls `MediaStore::want` every frame with visible items first; requests scrolled away are dropped before work starts".
  - Disk access: on spinning disks, reads are serialized.
  - Budgets: `CACHE_BUDGET` is 16 MB of decoded pixels ("A 192px thumbnail is about 150 KB, so roughly 100 fit") and `COMPRESSED_BUDGET` is 48 MB.

  Source: [crates/app/src/media.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/media.rs)
- **GPU atlas eviction must be explicit.** Eviction calls `cx.drop_image`, because "Remove from every window's GPU atlas; dropping the reference alone leaves the texture in video memory". It is deferred with `cx.defer` because "`drop_image` skips the window being drawn". The cache "never [frees] the ones on screen or one page around it". — [crates/app/src/media.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/media.rs), [crates/app/src/media_budget.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/media_budget.rs), [crates/app/src/explorer/preview/pdf_pane.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/explorer/preview/pdf_pane.rs)
- Quick Look zoom: "fit to window by default; the wheel zooms around the pointer, a click toggles actual size (one image pixel per screen pixel), and a drag pans". The preview image is capped at `IMAGE_SIDE = 1600`. A separate full-resolution image (long side up to `ZOOM_SIDE = 4096`) is loaded for zoom, and until it arrives "the preview image is scaled up". — [crates/app/src/explorer/preview/zoom.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/explorer/preview/zoom.rs), [crates/app/src/explorer/preview.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/explorer/preview.rs)
- Camera RAW: shown via its embedded preview ("Camera raw files (#333), shown by the preview they carry"). — [crates/core/src/filetype.rs](https://github.com/Koimsurai/Arke/blob/main/crates/core/src/filetype.rs)
- Video, audio cover art, PDF and Office thumbnails come from Windows (`IShellItemImageFactory`) in a separate process, `arke.exe --thumb-host`, "Video decoders and media parsers crash and hang on damaged or unusual files". A request past 8 s kills the host. Hosts belong to a job object, and the host exits after 60 s idle. — [crates/app/src/thumb_host.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/thumb_host.rs)
- Video playback in Quick Look:
  - Decoding: a separate `--video-host` process runs Media Foundation's `IMFMediaEngine` in frame-server mode ("as Chromium's MediaFoundationRenderer does"), decoding on the GPU.
  - Frame hand-off: frames are copied into a ring of D3D11 textures shared through NT handles, with a keyed mutex.
  - Drawing: GPUI draws them through the patched `surface` element, so "a video's new frame costs a present, not a render of the window's views".

  Source: [crates/platform/src/windows/video.rs](https://github.com/Koimsurai/Arke/blob/main/crates/platform/src/windows/video.rs), [third_party/README.md](https://github.com/Koimsurai/Arke/blob/main/third_party/README.md)
- Not verified: I found no animation-frame handling for GIF/WebP in the preview modules by grepping. I cannot confirm whether Quick Look animates GIFs.

**Windows integration**
- Single instance:
  - Mechanism: "The first Arke creates a named pipe and stays resident after its last window closes. Later launches of `arke.exe` just pass the path to open to the resident process and exit, skipping GPU init (about 260 ms)."
  - Hardening: the pipe rejects remote clients.

  Source: [crates/app/src/instance.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/instance.rs)
- Optional "Open folders in Arke" (takes over from File Explorer), an integration API (`arke.exe --api <json>`), a tray icon, Windows' own copy engine with undo, and Windows' full context menu one click away. A documented list of registry changes is undone on removal. — [README](https://github.com/Koimsurai/Arke/blob/main/README.md), [crates/app/src/instance.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/instance.rs)
- File watching: `notify = "8"` is a workspace dependency. Whole-disk search reads the NTFS MFT and USN journal (`arke-indexd`). — [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml), [docs/architecture.md](https://github.com/Koimsurai/Arke/blob/main/docs/architecture.md)
- Accessibility: AccessKit, tested with NVDA. Arke patches `accesskit_windows` so menu access keys reach UI Automation. — [README](https://github.com/Koimsurai/Arke/blob/main/README.md), [Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml)

**Performance claims (self-reported)**
- README table:

  | Task | Arke | Comparison |
  | --- | --- | --- |
  | Build the whole-disk index (about 4M files) | about 10 s, about 130 MB afterwards | Everything 1.4.1: 21 s, about 400 MB |
  | Open a folder of 100,000 files | about 0.7 s, 128 MB | File Pilot 0.8.5: 1.0–1.4 s, 563 MB; File Explorer: 2–3 s |
  | Send 20,000 files (2.48 GB) to the Recycle Bin | 0.2 s | File Explorer: 47.3 s |

  Source: [README](https://github.com/Koimsurai/Arke/blob/main/README.md)
- Method: one PC (i9-13900, 64 GB RAM, Samsung 990 PRO, Windows 11 build 26200), real-time AV on, warm caches. The folder test is the "median of three runs after a warm-up, timed until the window stopped changing". — [docs/benchmarks.md](https://github.com/Koimsurai/Arke/blob/main/docs/benchmarks.md)
- CI performance gate (`.github/perf/bench.ps1`):
  - Benchmarks: base vs PR builds on list (100k items), startup (first frame and first full listing, peak working set) and scroll (median/p90 CPU time per frame).
  - Method: "The two builds run alternately (the order flips every round)".
  - Thresholds: warns at more than 20% time or 15% memory regression.

  Source: [.github/perf/bench.ps1](https://github.com/Koimsurai/Arke/blob/main/.github/perf/bench.ps1)
- The "one small exe" is in fact about 45–55 MB: "the 0.9.2 nightly (45,480,448 bytes) … the shipped 0.10.2 is 47,745,536 bytes, a 0.11 release build 50,803,200 and a 0.12 one 54,644,224". The size budget is 55,700,000 bytes. — [.github/perf/exe-size-budget](https://github.com/Koimsurai/Arke/blob/main/.github/perf/exe-size-budget)

**Issues tracker (2026-12-12)**
- 438 open issues, mostly enhancements and Windows-integration bugs. Examples:
  - #1384: Win+E still opens File Explorer.
  - #1380: no thumbnails on an external drive.
  - #1377: SVG thumbnails.
  - #1379: color shift with a game overlay.
  - #1378: UNC paths.

  None of the first-page titles mentions GPU, GPUI, memory or crashes. — [Arke issues](https://github.com/Koimsurai/Arke/issues)

### Inferences
- Arke's image-related design maps closely onto Spica's needs and shows what a GPUI photo UI needs:
  - `RenderImage` built from BGRA `image::Frame`s
  - an explicit LRU over decoded images with `cx.drop_image` for GPU atlas eviction
  - per-frame "want" lists with visible items first, cancelling off-screen requests
  - DCT-scaled JPEG decode and EXIF-embedded previews
  - a capped preview size (1600) plus a separate zoom image (4096)
  - out-of-process decoding for untrusted codecs
- GPUI does not appear to provide image cache budgeting or texture eviction out of the box. Arke built its own.
- The GPU init cost (about 260 ms per Arke) is significant on Windows. Arke hides it with a resident single-instance process. A Tauri app has a different but comparable WebView2 startup cost.
- "Production-grade on Windows" in Arke's case required carrying and re-basing dozens of GPUI patches every week. A smaller app could likely use stock `gpui`/`gpui-pre`, but would inherit issues such as idle vsync wakeups and extra depth-buffer memory until upstream fixes them.

### Gaps
- No blog post or interview by the author explaining why GPUI was chosen over alternatives was found. Motivations are inferred only from the README.
- Arke's performance numbers are self-reported on one machine. No independent benchmark was found.
- Animated GIF/WebP support in Quick Look is not verified.

## Q2. How large is Arke's codebase and how long did it take to build?

### Takeaway
Arke's public history starts with a single squashed commit, "feat: arke 0.1.0", on 2026-11-12, so **pre-release development time is not visible**. At that commit it already had about 115k lines of Rust. One month later (2026-12-12) it has about 423k lines (about 347k non-blank, non-comment), 1,148 commits and 59 release tags. That is an extraordinary pace.

### Cited Findings
- First commit: `48b8534 2026-11-12 22:07:54 +0800 Koimsurai feat: arke 0.1.0`. HEAD is `3f40e8d 2026-12-12` ("Merge pull request #1297 … wip/linux-wave1"). The total is 1,148 commits: 1,104 by Koimsurai, 43 by timo9378, 1 by dependabot. — [Arke commits](https://github.com/Koimsurai/Arke/commits/main) (verified by clone)
- Tags and releases: 59 tags from `v0.1.0` (2026-11-12) to `v0.13.0-rc.1` (2026-12-12): v0.2.0 2026-11-13, v0.5.0 2026-11-16, v0.10.0 2026-11-27, v0.12.3 2026-12-10. The CHANGELOG has entries "0.2.0 (2026-11-13)" and "0.1.1 (2026-11-12)". — [Arke tags](https://github.com/Koimsurai/Arke/tags), [CHANGELOG.md](https://github.com/Koimsurai/Arke/blob/main/CHANGELOG.md)
- The 0.1.0 changelog already lists a broad feature set:
  - MFT search
  - tabs, workspaces and split view
  - Quick Look for images, PDF and Office
  - archives
  - network shares and cloud status
  - screen reader support
  - x64 and ARM64 builds

  Some items are marked "Experimental … tested with automated tests and local test servers". — [CHANGELOG.md](https://github.com/Koimsurai/Arke/blob/main/CHANGELOG.md)
- Lines of Rust, my count excluding `third_party/`:

  | Point in history | Files | Total lines | Non-blank, non-comment lines |
  | --- | --- | --- | --- |
  | v0.1.0 | 182 | about 114,860 | not measured |
  | HEAD (2026-12-12) | 714 | about 423k | about 347k |

  HEAD by crate:

  | Crate | Lines |
  | --- | --- |
  | `crates/app` | about 253k |
  | `crates/platform` | about 71.5k |
  | `crates/core` | about 53.8k |
  | `crates/ui` | about 14.5k |
  | `crates/indexd` | about 9.2k |
  | `crates/formats` | about 7.5k |
  | `crates/remote` | about 6k |
  | `tools/xtask` | about 3.6k |

  The vendored GPUI copies add about 142k more lines. — [Arke repository](https://github.com/Koimsurai/Arke)
- An unmerged branch `ci/no-ai-attribution` (commit dated 2026-12-07) adds `tools/check-attribution.sh`. The script fails CI when a commit "credits an AI tool" (pattern includes claude, anthropic, copilot, chatgpt, openai, codex, cursor, gemini, devin, and `claude-session:` lines) and says "commit again under your own name". — [Arke branch ci/no-ai-attribution](https://github.com/Koimsurai/Arke/tree/ci/no-ai-attribution)

### Inferences
- About 300k lines and about 38 commits per day in 30 days by essentially one author is far beyond typical hand-written throughput. This, together with the attribution-stripping CI branch, **suggests but does not prove** heavy AI-assisted development. Arke should therefore not be used as a baseline for "how long a human team needs to build a GPUI app".
- For effort estimates, a more useful signal is what had to be built: a custom component library, a media cache with atlas eviction, out-of-process thumbnail and video hosts, single-instance IPC, and a GPUI patch-maintenance toolchain.

### Gaps
- How long Arke was developed before 0.1.0 is unknown (history squashed).
- No statement by the author on team size or tooling was found.

## Q3. Other real-world GPUI apps beyond Zed: platforms, maturity, Windows support, image/media apps, lessons learned

### Takeaway
By December 2026 the GPUI ecosystem has grown sharply. The official awesome-gpui catalog lists 272 projects (224 apps), and many explicitly target Windows. There are **at least four GPUI image viewers or photo tools that ship Windows builds**: Pixora, Lumia, reveal and Handpic. All of them are young (first commits June–November 2026) and have few stars, but each shows a workable image pipeline (`RenderImage` plus `img()`, or a custom `Element` calling `window.paint_image`, plus tiling for huge images). Most third-party apps depend on **Longbridge's gpui-kit/gpui-component** or **`gpui-pre` weekly snapshots**, and several vendor or fork GPUI's Windows crate to fix bugs.

### Cited Findings

**GPUI distribution channels (important context for version pinning)**
- GPUI moved to its own repository. The Zed blog post "GPUI Has Its Own Repository" (Nathan Sobo, 2026-12-09) says:
  - "A dedicated repository makes GPUI easier to adopt"
  - "Zed maintains GPUI's core and keeps merge rights"
  - "New core features should start as a discussion"
  - "I don't want Zed to be the only steward of GPUI forever"
  - Talks with adopting companies about sharing stewardship have started.

  Source: [Zed blog](https://zed.dev/blog/gpui-own-repository)
- gpui.rs lists macOS, Windows, Linux, Web and iOS (experimental). Its showcase lists Zed, Delta, Cap, OpenLogi, Quiet.md, Sonora, DBDelve and GitComet. — [gpui.rs](https://www.gpui.rs/)
- crates.io (2026-12-12):

  | Crate | Latest version | Notes |
  | --- | --- | --- |
  | `gpui` | 0.3.0 (2026-12-09) | Previous release 0.2.2 (2025-10-22); repository `zed-industries/gpui` |
  | `gpui-pre` | 0.3.16 | "snapshot of zed@344bcda"; weekly since 2026-09-03 (0.3.11 Nov 2, 0.3.12 Nov 9, 0.3.13 Nov 16, 0.3.14 Nov 23, 0.3.15 Nov 30, 0.3.16 Dec 7) |
  | `gpui-fast` | 0.1.22 | Longbridge, "GPUI with gpui-fast rendering and layout optimizations" |
  | `gpui-kit` | 0.13.0 | Longbridge, "one dependency for building desktop applications with GPUI, GPUI Base, GPUI Component and default assets" |
  | `gpui-component` | 0.13.0 | Longbridge, "60+ desktop UI components" |

  Source: [crates.io gpui](https://crates.io/crates/gpui), [gpui-pre](https://crates.io/crates/gpui-pre), [gpui-fast](https://crates.io/crates/gpui-fast), [gpui-kit](https://crates.io/crates/gpui-kit), [gpui-component](https://crates.io/crates/gpui-component)
- gpui-kit README: "Used to build Longbridge Pro from day one and continuously refined in a publicly shipped commercial desktop application". "Cross Platform: Ship one Rust codebase to macOS, Windows, and Linux". Backend is selectable (`gpui-pre` or `gpui-fast`), and the default "uses the pinned standalone GPUI release". The longbridge/gpui-kit repo has about 22k stars. — [gpui-kit README](https://github.com/longbridge/gpui-kit/blob/main/README.md), [shields.io](https://img.shields.io/github/stars/longbridge/gpui-kit.json)
- Developer friction with versioning: the DBDelve author (Show HN, 2026-11-09) called GPUI "a breeze to work with if you just get through them not updating the crate officially on crates.io but the community has found the solutions for it, you just have to dig deep for it". — [HN 50427934](https://news.ycombinator.com/item?id=50427934)

**Image/photo apps built with GPUI that ship on Windows**
- **Pixora** (Galaxy-VN). "A fast, lightweight photo viewer for Windows … made to replace Windows Photos."
  - Features: gallery thumbnail grid; viewer with wheel zoom, a 1%–1000% slider, pan and EXIF orientation; culling (pick/reject/stars); animated GIF/WebP with frame stepping; AVIF view; HEIC/HEIF and RAW view/convert.
  - Windows integration: "shows up in *Open with* and *Default apps*, uses a translucent Acrylic window, and adds a **Pixora ▸** Explorer menu".
  - Dependencies: `gpui-kit = "=0.11.0"`, a vendored `gpui-component`, `image` 0.25, `rawler` 0.8, `kamadak-exif`.
  - Rendering: `img(RenderImage)` per animation frame.
  - Maturity: about 7k lines of own Rust, 20 commits (first 2026-11-30), 8 tags, about 2 stars, MIT.

  Source: [Pixora README](https://github.com/Galaxy-VN/Pixora/blob/main/README.md), [Cargo.toml](https://github.com/Galaxy-VN/Pixora/blob/main/Cargo.toml), [src/viewer.rs](https://github.com/Galaxy-VN/Pixora/blob/main/src/viewer.rs)
- **Lumia** (iFence). A "small, polished, high-performance, cross-platform image viewer built with Rust, GPUI, and `gpui-component`" for macOS, Windows and Linux.
  - Implemented: streaming GIF/APNG/animated WebP, zoom/pan/rotation, sibling navigation, adjacent preloading, crop/resize export.
  - Plugins: separate processes over stdio JSON-RPC (PSD/PSB, JPEG XL, JPEG 2000, optional RAW).
  - Huge images: images that exceed "safe decoded-memory or GPU texture limits" get "a bounded preview, then … a disk-backed BGRA cache and loads only the visible 512×512 tiles" (cache capped at 8 GiB).
  - Windows packaging: per-user Setup, MSI and portable builds, context-menu registration, and a built-in Explorer SVG thumbnail provider.
  - Dependencies: `gpui-kit = "0.11.0"` plus `gpui-pre-*-client =0.3.14`. The README still says gpui is sourced from the Zed git repo, which looks stale against Cargo.toml.
  - Maturity: 131 commits (2026-06-23 to 2026-11-24), 7 tags, about 34k lines, about 32 stars.

  Source: [Lumia README](https://github.com/iFence/Lumia/blob/master/README.md), [Cargo.toml](https://github.com/iFence/Lumia/blob/master/Cargo.toml), [large_image_render.rs](https://github.com/iFence/Lumia/blob/master/crates/lumia-app/src/large_image_render.rs)
- **reveal** (knst0). "A fast image viewer, built with Rust and GPUI" with RAW support, zoom and pan.
  - Distribution: Windows installer and portable, macOS Homebrew cask, Linux Flatpak, and crates.io.
  - Dependencies: `gpui = { package = "gpui-fast", version = "0.1.0" }`, `fast_image_resize` (rayon), `zune-jpegxl`, optional `rawler`, `resvg`.
  - Rendering: a custom `Element` (`ImageElement`) that calls `window.paint_image`.
  - Texture limit: "A single `RenderImage` must fit the GPU texture (`wgpu` default `max_texture_dimension_2d` is 8192); without this a 720x30000 webtoon strip keeps its full size and never paints". Hence `MAX_DISPLAY_DIMENSION = 8192` and a 512 MB downscale budget.
  - Maturity: 165 commits (2026-09-04 to 2026-11-12), 11 tags, about 13k lines, about 4 stars, MIT.

  Source: [reveal README](https://github.com/knst0/reveal/blob/main/README.md), [Cargo.toml](https://github.com/knst0/reveal/blob/main/Cargo.toml), [src/render/mod.rs](https://github.com/knst0/reveal/blob/main/src/render/mod.rs), [src/render/element.rs](https://github.com/knst0/reveal/blob/main/src/render/element.rs)
- **Handpic** (minodisk). A RAW culling app (ARW, CR3, NEF, RAF, ORF, DNG) that "reads only the JPEG previews embedded in the RAW files, so paging through a folder of thousands of shots never keeps you waiting". It adds local face/eye detection and Lightroom-compatible sidecars.
  - Platforms: macOS, Windows and Linux.
  - Dependencies: `gpui-kit = "=0.9.1"`, `gpui-pre-platform =0.3.12`, `mozjpeg`, `notify`. It vendored `gpui-pre-windows` 0.3.12 on 2026-12-01 to add dragging files out on Windows.
  - Maturity: 1,414 commits (2026-09-16 to 2026-12-03), 38 tags, about 105k lines, about 2 stars.

  Source: [Handpic README](https://github.com/minodisk/handpic/blob/main/README.md), [crates/app/Cargo.toml](https://github.com/minodisk/handpic/blob/main/crates/app/Cargo.toml)
- Other media apps in the catalog:
  - Mezzotint (gallery app; started 2026-12-09)
  - Open Photo AI (AI photo editor)
  - hummingbird and several other music players
  - Cap (screen recorder with a GPUI desktop app)
  - opencut (video editor with a GStreamer player)
  - gpui-video-player (library)
  - SnapIt and Kiri (screenshot tools for macOS and Windows)
  - Plays (video player for macOS and Linux)

  Source: [awesome-gpui projects](https://github.com/zed-industries/awesome-gpui/tree/main/projects)

**File managers, git clients, terminals, notes, launchers**
- awesome-gpui catalog (last commit 2026-12-11): 272 entries, of which 224 are Apps, 37 Libraries, 8 Tooling and 3 Resources. Examples by type:
  - File managers: Arke, rustyfiles, Filetree (macOS), nohrs (macOS), zex (Linux), GDS Files (Wayland), Skwir (cross-platform).
  - Git clients: GitComet, GitDesk, GitHalo, GitVolt.
  - Terminals: ELYTerminal, tty7, OxideTerm, MyXterm.
  - Notes: Quiet.md, Jiyue, Zorite.
  - Other Windows-only apps: Argus (task manager), Tailpane, Tallypad, Steward, TokenMonitor, Victus Hub.

  Source: [awesome-gpui catalog](https://zed-industries.github.io/awesome-gpui/), [repo](https://github.com/zed-industries/awesome-gpui)
- **rustyfiles** (gelenmedya). "A file manager for Windows that never freezes", now also on macOS. About 6.3k stars, 2,565 commits since 2026-11-07, 58 tags, v1.2.0.
  - Claims: opening 100,000 files in 0.1 s (File Explorer 1.15 s) and Recycle Bin of 20,000 files in 0.02 s.
  - Dependencies: `gpui-kit = "=0.9.0"` (pinned "exactly this version: a newer one asks for a newer gpui-pre-windows, which our fork … would then no longer replace").

  Source: [rustyfiles README](https://github.com/gelenmedya/rustyfiles/blob/main/README.md), [Cargo.toml](https://github.com/gelenmedya/rustyfiles/blob/main/Cargo.toml)
- rustyfiles' fork of `gpui-pre-windows` 0.3.11 documents how GPUI's Windows backend works and where it breaks:
  - **Hybrid renderer**: it hot-swaps the window "between a hardware D3D11 device ('GPU') and Direct3D 11 WARP ('CPU', Microsoft's software rasterizer running the same HLSL shaders)". It removes an upstream `unreachable!()` when no hardware adapter works.
  - **Leak fix**: "Upstream revokes [the OLE drop target] in `WindowsWindow::drop`, after a user-closed window is already destroyed: `RevokeDragDrop` failed … and every closed window leaked its state and GPU buffers (~28 MB, rustyfiles issue #3)".
  - **Device creation cost**: "hardware ~220 ms, WARP ~150 ms in a debug build".

  Source: [gelenmedya/gpui-pre-windows FORK.md](https://github.com/gelenmedya/gpui-pre-windows/blob/2db16dabfd5cba5b61da3ee512605d5e7150f6c8/FORK.md)
- **Loungy** (macOS launcher, featured on HN 2024-02-08 with 113 points). The README now says "Loungy is currently not in active development. As a new dad, my development resources have dwindled". Last commit 2025-10-05; about 1.7k stars. — [Loungy README](https://github.com/MatthiasGrandl/loungy/blob/main/README.md), [HN 39296505](https://news.ycombinator.com/item?id=39296505)
- **Longbridge Pro** (commercial trading desktop app) is the origin of gpui-component and gpui-kit, per the gpui-kit README. I found no independent technical write-up of Longbridge Pro's Windows performance. — [gpui-kit README](https://github.com/longbridge/gpui-kit/blob/main/README.md)
- **DBDelve** (DB client; Show HN 2026-11-09). Its author benchmarked DBDelve 0.3.6 against DBeaver 25.3.1 (median of 5 runs, M1 Pro):

  | Measure | DBDelve | DBeaver |
  | --- | --- | --- |
  | Launch | 1.1 s | 5.2 s |
  | Idle memory | 133 MB | 606 MB |
  | 1,000-row query | 0.21 s | 1.96 s |

  Source: [HN 50427934](https://news.ycombinator.com/item?id=50427934)

**Critiques and pain points**
- "A Critique of GPUI" (blog.zortax.de, 2026-11-08; HN 140 points). The author ported GPUI's Linux renderer to wgpu (zed#46758) and develops a competing framework, zgui. Findings:
  - `cx.notify()` signals that something changed but cannot say what. GPUI re-renders every view not behind a valid `.cached()` boundary.
  - At 3,000 live rows with a cached view per row, one label change costs 8.4 ms, growing about 3 ms per 1,000 rows. Uncached plain elements take 92 ms.
  - Filtering 3,000 rows takes 123 ms in GPUI vs 371 ms in zgui.

  Caveats: the numbers are from the author's unpublished harness on Linux, Windows was excluded, and the author has a conflict of interest. — [A Critique of GPUI](https://blog.zortax.de/posts/a-critique-of-gpui), [HN 50420857](https://news.ycombinator.com/item?id=50420857)
- A separate HN post, "Blender's UI and Runtime: Much Faster Than GPUI" (2026-11-06), drew 742 points and 294 comments, a sign of active debate about GPUI performance. I did not read its content. — [HN 50389333](https://news.ycombinator.com/item?id=50389333)

### Inferences
- A GPUI image viewer on Windows is clearly feasible. Four independent projects already ship one with zoom/pan, thumbnails or galleries, animated formats and Windows file-association or context-menu integration. All are under 6 months old with tiny user bases, so **none is evidence of long-term maintainability**. The more mature Windows evidence is Arke and rustyfiles, which are file managers with photo features.
- Recurring technical patterns for a Spica port:
  - Cap each `RenderImage` to the GPU texture limit (reveal uses 8192 for wgpu), or tile huge images (Lumia uses 512×512 tiles).
  - Evict atlas textures explicitly (Arke).
  - Decode off the UI thread with cancellation by visibility (Arke).
  - Use embedded JPEG previews for RAW (Arke, Handpic).
  - Isolate risky codecs in subprocesses (Arke, Lumia).
- Expect to choose between stock `gpui` 0.3.x (new, cadence unclear), weekly `gpui-pre` (API churn), or Longbridge's `gpui-kit`/`gpui-fast` (a third-party layer). Expect to pin exact versions. Several serious Windows apps (Arke, rustyfiles, Handpic) ended up vendoring or forking `gpui-pre-windows`.

### Gaps
- Star counts and commit counts do not reveal real user numbers or crash rates for the small image viewers.
- No published performance benchmarks (open latency, memory, navigation speed) were found for Pixora, Lumia, reveal or Handpic.
- Longbridge Pro's Windows-specific experience is undocumented publicly beyond the gpui-kit README claim.
- No Reddit threads were retrieved. Developer sentiment is drawn from HN and blogs only.

## Q4. Public examples of migrating Electron/Tauri/webview apps to GPUI, and their outcomes

### Takeaway
There are two concrete public cases:
- **Discord** announced (2026-11-04) that its Electron desktop client is being rewritten in Rust with GPUI. An early Windows 11 build was shown at about 290 MB RAM, but there is no methodology and no release.
- **GitVolt**, a Git client, migrated from **Tauri + CEF** to GPUI in version 2.0 (2026-12-05). It published before/after benchmarks showing about 3–4x faster startup, 3–4x lower memory, about 5x lower scroll CPU and a 5x smaller Windows installer. The rewrite was heavily AI-assisted, and the author named browser-implicit interaction details as the main pain point.

### Cited Findings

**Discord (Electron → Rust + GPUI)**
- Discord CTO Stanislav Vishnevskiy on X (2026-11-04), as quoted by Windows Latest:
  - "We've been early adopters of Rust since 2018"
  - "the holy grail was getting the whole client there"
  - "That means Electron goes away, and so does React Native, mobile keeps native UI but shares app code with desktop via Rust."
  - "And it's not Tauri, it's GPUI, so good guess everyone"

  Source: [Windows Latest, 2026-11-05](https://www.windowslatest.com/2026/11/05/discord-is-killing-its-electron-app-that-can-eat-4gb-of-ram-on-windows-11-and-the-rust-rebuild-uses-just-290mb/), [X post](https://x.com/svishnevskiy/status/2117758200124731897)
- An early Windows 11 build labelled "Discord Phoenix" was shown at about 290.2 MB RAM in a screenshot. The measurement method and workload are not described. No release date was given, and the CTO hopes to get it "into testing with users soon". — [HWBusters, 2026-11-05](https://hwbusters.com/news/discord-is-dropping-electron-for-a-rust-client-and-an-early-build-idles-at-290mb-of-ram/), [Windows Latest](https://www.windowslatest.com/2026/11/05/discord-is-killing-its-electron-app-that-can-eat-4gb-of-ram-on-windows-11-and-the-rust-rebuild-uses-just-290mb/)
- Baseline context: the Windows Latest author observed 1–2 GB for the current client. A Discord employee said (Reddit, Dec 2025): "we're testing a restart when memory exceeds 4GB (normal usage is <1GB)". — [Windows Latest](https://www.windowslatest.com/2026/11/05/discord-is-killing-its-electron-app-that-can-eat-4gb-of-ram-on-windows-11-and-the-rust-rebuild-uses-just-290mb/)
- Startup time and development effort or team size were not disclosed. — [HWBusters](https://hwbusters.com/news/discord-is-dropping-electron-for-a-rust-client-and-an-early-build-idles-at-290mb-of-ram/)

**GitVolt (Tauri + CEF / Chromium → GPUI)**
- Show HN post (2026-12-05):
  - "My initial version was built with tauri + CEF".
  - After Discord's announcement, "the next day someone sent a PR contribution adding a GPUI version of the interface" (GitVoltApp/gitvolt PR #25). The author then "hunkered down and worked on integrating it" that week.
  - "It was already feeling almost identical to the initial React version. But there is a lot of small interactivity bits that browser tech gives you implicitly that wasn't quite right. It took a lot of manual testing to find these quirks. It also meant rebuilding the features from Monaco … necessary for a git GUI."

  Source: [HN 50771404](https://news.ycombinator.com/item?id=50771404)
- Effort disclosure in the same post:
  - "I made heavy use of AI to build it, almost entirely using Opus 5.5"
  - Usage since the project started: "27.7 billion tokens, $8.9k at API rates, 8.0 weeks of 5x plan quota"
  - Swarms of Haiku subagents were used "to do comparative checking between the old and new UIs".

  Source: [HN 50771404](https://news.ycombinator.com/item?id=50771404)
- Release notes v2.0.0 (benchmarks dated 2026-12-04; Linux, 4 CPUs, 1600×900 at 120%, median of 3, PSS memory across all processes). The notes describe 1.x as "Chromium-based".

  | Metric | 1.8.1 (Chromium-based) | 2.0 (GPUI) |
  | --- | --- | --- |
  | Start to graph, medium repo | 0.79 s | 0.21 s |
  | Start to graph, 50,000 commits | 0.82 s | 0.25 s |
  | Start with 20 restored tabs | 1.86 s | 0.33 s |
  | Switch tabs | 36 ms | 10 ms |
  | 3,000-line diff, fully drawn | 1.75 s | 0.15 s |
  | 30,000-line diff, text shown / fully drawn | 2.2 s / 2.3 s | 0.14 s / 0.95 s |
  | Scrolling graph, CPU | 62% of a core | 11% |
  | Scrolling 30,000-line diff, CPU | 37% of a core | 7% |
  | Memory: graph / 30k diff / 20 tabs | 486 / 688 / 499 MB | 125 / 160 / 163 MB |
  | Idle CPU, caret blinking | 0.7% | 0.03% |
  | Windows installer | 193 MB | 36 MB |
  | Linux .deb | 170 MB | 44 MB |

  Source: [GitVolt v2.0.0 release](https://github.com/GitVoltApp/gitvolt/releases/tag/v2.0.0)
- GitVolt supports Windows 10/11 x64 (installer and MSI; not code-signed), Linux and macOS (Apple Silicon). "There's no webview: the UI is native." — [gitvolt.com](https://gitvolt.com/)

**Related comparisons (not migrations)**
- DBDelve (GPUI) vs DBeaver (JVM): launch 1.1 s vs 5.2 s; idle memory 133 MB vs 606 MB (macOS M1 Pro). — [HN 50427934](https://news.ycombinator.com/item?id=50427934)
- Arke (GPUI) vs File Pilot when opening a 100k-file folder: 128 MB vs 563 MB (Windows). — [Arke README](https://github.com/Koimsurai/Arke/blob/main/README.md)

### Inferences
- GitVolt is the closest analogue to Spica: a Tauri-family app moved to GPUI with published before/after numbers. It suggests that moving a webview UI to GPUI can bring large gains in startup, memory, CPU and package size.
- Caveats on the GitVolt numbers:
  - GitVolt's 1.x used **CEF** (bundled Chromium), not the system WebView2 that standard Tauri uses on Windows. Gains over a WebView2-based Tauri app such as Spica could be smaller, especially for package size.
  - The benchmark ran on Linux, not Windows.
- The GitVolt migration cost in calendar time was small (about one week to integrate a contributed GPUI UI). This depended on heavy AI assistance and a pre-existing Rust core. Reproducing "browser-implicit" behaviors (text selection, focus, editor widgets) was the main hidden cost.
- Discord's case signals industry confidence in GPUI on Windows, but it provides no verifiable performance data yet.

### Gaps
- There are no Windows-specific before/after benchmarks for any webview → GPUI migration. GitVolt measured on Linux, and Discord gave no methodology.
- No public case of a **photo/image viewer** migrating from Electron or Tauri to GPUI was found.
- Discord's engineering effort, timeline and team size are undisclosed.
- I did not find a public post-mortem with negative outcomes from a migration (for example, an abandoned port), so survivorship bias is possible.
