# GPUI image pipeline vs. WebView2 for a high-performance photo viewer (Spica), as of 2026-12-12

Source revisions read (all fetched 2026-12-12):

- **GPUI moved out of the zed repo.** `crates/gpui` no longer exists in `zed-industries/zed` main (commit `3eac46f`, 2026-12-11). Zed now pulls GPUI as a git dependency from `github.com/zed-industries/gpui` at rev `66c3bc7…`. Raw URLs under `zed/main/crates/gpui/...` return 404. Source: [zed Cargo.toml L502-512 @3eac46f](https://github.com/zed-industries/zed/blob/3eac46f51dbe8de1931d2d6a617278879551c5fd/Cargo.toml#L502-L512).
- **GPUI code** was read at `zed-industries/gpui` main `29358526635178823e10facbc4c0d1f713deeb0f` (2026-12-11 22:25 UTC; workspace version 0.3.0). Below, `GPUI@2935852` = https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/. Zed's pinned rev (`66c3bc7`) is slightly older. The repo was split in late 2026, so expect crate renames: `gpui_windows` became `gpui_platform_windows` and `gpui_d3d11` became `gpui_renderer_d3d11` ([RELEASE_NOTES #284](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/RELEASE_NOTES.md)). Several image-related changes landed in the last 2 weeks (#67659 on 12-01, #68008 on 12-08, #291 and #370 on 12-11), so this area is moving fast.
- **oculante** was read at `668c83d` (2026-12-08). **Spica** was read at local HEAD `4638346` (2026-12-12).
- **"Verified from code"** = I read the source myself. **"Claim"** = stated in a PR, issue, blog or doc, not verified in code.

## Q1. GPUI image APIs and the decode path (`img()`, `ImageSource`, `RenderImage`, `Image`/`ImageFormat`, `ImageCache`, `use_asset`)

### Takeaway
GPUI's built-in path is: read the bytes, decode with the `image` crate (0.25.10, JPEG via zune-jpeg) on the background thread pool, convert to RGBA8, swap to BGRA in a scalar loop, and store as an `Arc<RenderImage>`. That's one CPU-side BGRA copy per image (all frames for animations). For a photo viewer, the useful escape hatch is `ImageSource::Render(Arc<RenderImage>)`. With it, Spica can decode, resize and colour-convert however and wherever it likes, then hand GPUI a ready BGRA buffer. The built-in loaders and `RetainAllImageCache` are too blunt for neighbour preloading: no size budget, no eviction, no downscaling.

### Cited Findings
- **`ImageSource` has four variants** (verified from code): `Resource(Resource)` (a path, URI or embedded asset), `Render(Arc<RenderImage>)`, `Image(Arc<Image>)` (encoded bytes plus format), and `Custom(loading fn)`. `use_data` behaves differently per variant ([img.rs L53-63, L541-559 @2935852](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L541-L559)):
  - `Resource` goes through an `ImageCache` if one is on the stack, otherwise `window.use_asset::<ImgResourceLoader>`.
  - `Render` is returned as-is, with no cache and no decode.
  - `Image` goes through `use_asset::<ImageDecoder>`.
- **The built-in loader (`ImageAssetLoader::load`)** (verified from code) works like this ([img.rs L624-676](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L624-L676)):
  - Reads the local file whole, capped at `MAX_LOCAL_IMAGE_BYTES = 128 MiB`; the file must be a regular file.
  - Fetches remote images over HTTP, capped at 32 MiB with a 60 s timeout.
  - Calls `image::guess_format`. GIF goes to `decode_gif_image`, WebP to `decode_webp_image`, everything else to `decode_static_image`. Bytes that aren't a recognised format are treated as SVG (resvg).
  - The byte caps arrived on 2026-12-08 ([zed PR #68008](https://github.com/zed-industries/zed/pull/68008)).
- **Decoding runs on GPUI's background executor** (verified from code). `CachedLoad::new` does `cx.background_executor().spawn(future)`, then notifies waiting views on the foreground once loading is done ([asset_cache.rs L25-50](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/asset_cache.rs#L25-L50)).
- **On Windows the background executor is the Win32 thread pool**, via `TrySubmitThreadpoolCallback` with LOW/NORMAL callback priorities ([gpui_platform_windows/src/dispatcher.rs L15-18, L68](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_platform_windows/src/dispatcher.rs#L68)).
- **The static decode function** is `decode_static_image_from_decoder` (verified from code; [platform.rs L3538-3557](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3538-L3557)). It does the following:
  1. `check_decoded_size` against `MAX_DECODED_IMAGE_BYTES = 512 MiB`.
  2. `decoder.orientation()`, then `DynamicImage::from_decoder`, then `apply_orientation`.
  3. `into_rgba8()`. For a JPEG decoded as RGB8 this allocates a *second* full buffer, so peak is roughly 7 bytes per pixel.
  4. A per-pixel `pixel.swap(0, 2)` loop to turn RGBA into BGRA.
  5. Wraps the result in a single `image::Frame`.
- **Decoded-size limits** (verified from code; [platform.rs L3505-3508](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3505-L3508)): 512 MiB for a still image, 128 MiB per animation frame. Both added 2026-12-11. Per the PR, 128 MiB was chosen after measuring 1,248 GIFs ([gpui commit 693f1be / PR #291](https://github.com/zed-industries/gpui/commit/693f1be84c05f312cdf26fd8618ac06eff47448e)).
- **`RenderImage`** (verified from code; [assets.rs L42-70](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/assets.rs#L42-L70)):
  - Its doc comment reads "A cached and processed image, in BGRA format".
  - It holds `id: ImageId` (a global atomic counter), `scale_factor`, and `data: SmallVec<[image::Frame; 1]>`.
  - `RenderImage::new(frames)` is public. `image::Frame` wraps an owned `ImageBuffer<Rgba<u8>, Vec<u8>>`, so an app must supply an owned `Vec<u8>` whose bytes are in BGRA order (the type says Rgba).
  - The image identity is the `ImageId`. Creating a new `RenderImage` from the same pixels gives a new atlas key.
- **`Image` and `ImageFormat`** (verified from code): `Image { format, bytes, id: hash(bytes) }` holds encoded bytes. `ImageFormat` covers Png, Jpeg, Webp, Gif, Svg, Bmp, Tiff, Ico and Pnm. `Image::to_image_data` decodes with the same helpers. `claim_asset` / `release_asset` refcount the decoded asset ([platform.rs L3418-3440, L3495-3503, L3650-3740](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3495-L3503)).
  - `img()`'s extension list adds `hdr`, `exr`, `pbm`, `pam`, `ppm`, `pgm`, `ff`, `qoi` and `svg` ([img.rs L223-227](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L223-L227)).
  - The workspace enables these `image` features: bmp, dds, exr, ff, gif, hdr, ico, jpeg, png, pnm, qoi, rayon, tga, tiff, webp. No AVIF, HEIF/HEIC or JPEG XL ([Cargo.toml L96](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/Cargo.toml#L96)).
  - The lockfile resolves `image` 0.25.10, `zune-jpeg` 0.5.15, `image-webp` 0.2.5, `png` 0.18.1 and `gif` 0.14.2 (GPUI@2935852 Cargo.lock).
- **`ImageCache` and `RetainAllImageCache`** (verified from code; [image_cache.rs L188-300](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/image_cache.rs#L188-L300)):
  - `trait ImageCache { fn load(&mut self, &Resource, …) -> Option<Result<Arc<RenderImage>>> }` takes only `Resource` sources.
  - `RetainAllImageCache` is a plain `FxHashMap<u64, ImageCacheItem>` with only `clear()` and `remove()`. Its doc comment says "uses an LRU caching strategy", but the implementation never evicts. It calls `cx.drop_image` only on clear, remove, or entity release.
  - `image_cache(provider)` / `retain_all(id)` scope a cache to the subtree via `window.image_cache_stack`.
- **Loading-state UI** (verified from code): `img()` shows `with_loading(...)` only after `LOADING_DELAY = 200 ms`, using a timer task that re-notifies the view. It shows `with_fallback(...)` on error ([img.rs L31-32, L410-440](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L410-L440)).
- **EXIF orientation** has been applied for static images since 2026-07-17. Before that, phone and camera JPEGs rendered rotated. The workspace `image` minimum was raised to 0.25.4 for `orientation()` ([gpui commit 8b231fd / zed PR #61017](https://github.com/zed-industries/gpui/commit/8b231fd8cf12b97b35d014bca5b58bcddfb1332f)).
- **Zed's own image viewer** (verified from code) works like this ([zed crates/image_viewer/src/image_viewer.rs L55-56, L89-135 @3eac46f](https://github.com/zed-industries/zed/blob/3eac46f51dbe8de1931d2d6a617278879551c5fd/crates/image_viewer/src/image_viewer.rs#L89-L135)):
  - It holds `Arc<gpui::Image>` and `Arc<RenderImage>`.
  - It uses `claim_asset` / `release_asset` and calls `window.drop_image(previous.render_image)` on replacement.
  - It zooms between `MIN_ZOOM = 0.1` and `MAX_ZOOM = 20.0` by scaling layout bounds. There is no tiling or mip generation.

### Inferences
- **Spica should bypass GPUI's loaders.** It should decode in its own worker pool (e.g. zune-jpeg / libjpeg-turbo with DCT downscaling / WIC), produce display-sized BGRA directly (no RGBA→BGRA pass), and wrap the result in `RenderImage::new`. GPUI would then be a compositor only. Its own pipeline costs extra full-image passes: RGB→RGBA expansion, scalar channel swap, and doubled peak memory. It also has no "decode at reduced size" option. *Inference from the code above.*
- **The preload cache has to be Spica's own** (e.g. an LRU of `Arc<RenderImage>` keyed by path and tier, with a byte budget). `RetainAllImageCache` has no budget, and `ImageCache::load` only accepts `Resource`, so custom tiers (thumbnail / preview / full) don't map onto the trait without a custom implementation.
- **`img()` placeholders differ from WebView behaviour.** The loading placeholder appears only after 200 ms; before that the element lays out at zero intrinsic size unless the caller gives explicit sizes. A viewer that wants "keep showing the previous or preview tier until full is ready" must implement that itself, by rendering the preview `RenderImage` until the full one is available. That fits Spica's tier model.

### Gaps
- **Decode times are unmeasured.** I found no GPUI-specific measurements of decode or convert time, e.g. for a 24 MP JPEG through `decode_static_image` on Windows. Spica would need its own benchmark.
- **Thread-pool behaviour is unverified.** I did not check how many threads the Win32 pool gives GPUI background tasks, or whether heavy decode work competes with other GPUI background tasks.

## Q2. Texture upload path, sprite atlas, very large images, memory and eviction

### Takeaway
Every painted image frame is uploaded *whole, at full source resolution*, as one tile. This happens synchronously on the UI thread, during the first `paint_image` for that `ImageId`, through D3D11 `UpdateSubresource`. Images wider or taller than 512 px get a dedicated, exact-size BGRA8 texture with **no mipmaps**. Images over **16384 px on either side are not drawn at all**: there is no tiling and no downscaling. Since 2026-12-01 a per-window LRU keeps at most **64 MiB of inactive image textures**. That means a single 24 MP photo (about 92 MiB) is evicted from the GPU almost as soon as it stops being painted, and gets re-uploaded when you navigate back. The atlas has a long history of memory-leak bugs, most fixed in Jun–Dec 2026.

### Cited Findings
- **`Window::paint_image`** (verified from code; [window.rs L5987-6100](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L5987-L6100)):
  - Returns early if the visible area is zero.
  - Calls `self.sprite_atlas.get_or_insert_with(AtlasKey::from(RenderImageParams{image_id, frame_index}), || (frame_size, data.as_bytes(frame_index)))`. The whole frame becomes one tile.
  - Records the frame in `image_atlas_cache`.
  - Crops by computing a *sub-tile* (UV sub-rectangle) for the visible part of the image.
  - Pushes a `PolychromeSprite { bounds, content_mask, corner_radii, tile, opacity, grayscale }` into the scene.
- **The D3D11 atlas** (verified from code; [gpui_renderer_d3d11/src/directx_atlas.rs L19-30, L182-262, L342-380](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_atlas.rs#L182-L262)):
  - Constants: `DEFAULT_ATLAS_SIZE = 1024×1024`, `MAX_ATLAS_SIZE = 16384×16384`, `DEDICATED_TEXTURE_THRESHOLD = 512`, `MAX_PACKED_TILES_PER_TEXTURE = 16_384`.
  - `allocate` returns `None` if width or height is ≤ 0 or larger than `MAX_ATLAS_SIZE`. `insert` then fails with "failed to allocate", and `paint_image(...).log_err()` in `Img::paint` logs it and draws nothing.
  - Tiles larger than 512 px get a dedicated texture of exactly their size: `Format = DXGI_FORMAT_B8G8R8A8_UNORM`, `MipLevels: 1`, `Usage: D3D11_USAGE_DEFAULT`, created with no initial data.
  - Upload is `device_context.UpdateSubresource(texture, 0, box, bytes, row_pitch, 0)` on the immediate context, with a guard that skips the upload if the slice is shorter than `row_pitch × height`.
- **The current atlas design comes from the 2026-12-01 leak fix** ([gpui commit 1fab41c / zed PR #67659](https://github.com/zed-industries/gpui/commit/1fab41c07b92d1f149090d03ebfc62ba67401e7a)). That fix closes zed #67563 and #66595 and follows up the January revert. Its description lists these problems (claims, consistent with the code above):
  - "Animated images uploaded every frame into the sprite atlas without eviction, causing long high-resolution GIFs to grow GPU memory until OOM".
  - Small glyph tiles "pin multi-megabyte textures indefinitely".
  - "tiles exceeding max texture dimensions pushed an empty max-size texture on every frame".
  - DirectX "used `WRAP` addressing".

  The fix introduced dedicated exact-size textures above 512 px, etagere packing, a 64 MiB LRU, `Weak<RenderImage>` auto-reaping, and a switch to `CLAMP`.
- **`WindowImageAtlasCache`** (verified from code; [window.rs L1237-1400](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L1237-L1400)):
  - `MAX_INACTIVE_IMAGE_ATLAS_BYTES = 64 MiB`. Each frame, tiles not painted in that frame are "inactive".
  - Tiles whose `RenderImage` has been dropped (`Weak::strong_count() == 0`) are removed immediately.
  - Animations whose `bytes × frame_count > 64 MiB` are marked `evict_when_inactive`, so each animation frame's texture is dropped as soon as another frame is shown.
  - If inactive bytes exceed 64 MiB, whole textures are evicted oldest-first.
  - For tiles over 512 px, `frame_bytes` is the dedicated texture's byte size.
  - `Window::drop_image` / `App::drop_image` request removal explicitly ([window.rs L6125-6140](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L6125-L6140); [app.rs L3497-3510](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/app.rs#L3497-L3510)).
- **Earlier memory issues:**
  - **2026-01-14 revert:** PR #46779 reverted #45969, stating "Currently, only `RetainAllImageCache` in Zed does any kind of image cleanup" and "the atlas entry needs to live as long as a particular `Arc<Image>` lives" (claim) ([zed PR #46779](https://github.com/zed-industries/zed/pull/46779)).
  - **2026-06-08:** atlas `remove` never returned tile space to etagere. Release note: "Fix GPUI memory growing unboundedly when images are repeatedly loaded and released" ([gpui commit db77054 / zed PR #58874](https://github.com/zed-industries/gpui/commit/db77054e543f8ac4cdce4c558c1cb74490e9aa36)).
  - **2026-07-30:** an image_viewer texture leak on reload ([gpui commit 16fdb5a / zed PR #58803](https://github.com/zed-industries/gpui/commit/16fdb5af905f34d6ecee191033f55daeccb5edad)).
  - **2026-12-04:** "Fix memory leak from images in agent threads (#67824)" (commit title in GPUI history).
- **A large SVG blew up VRAM.** A large mermaid SVG drove Zed's VRAM "from ~300MB to ~22GB", so SVG rasterisation was capped at 8192 px per side. The PR author measured ~100 MB VRAM at 8192 vs ~1 GB at 16384 (claim, single user's measurement) ([gpui commit ff1e28f / zed PR #56468](https://github.com/zed-industries/gpui/commit/ff1e28f64b7027a791e00357cee2bb3cd14ff08d)).
- **Oversized images panicked on Linux until Feb 2026:** "Fixed a panic when rendering an image larger than the GPU could support" (the wgpu renderer, port of #10314) ([gpui commit bf130a8](https://github.com/zed-industries/gpui/commit/bf130a8f0b05b41a5795a2d09c2ce098e2e43172)).
- **Atlas-edge bleeding was fixed 2026-12-11.** Packed images bled neighbouring atlas texels at their edges when enlarged; the fragment shader now clamps UVs to the tile's texel centres ([gpui commit d3d0489 / PR #370](https://github.com/zed-industries/gpui/commit/d3d0489b532ef19c1b5a4ebe9ec13aff6cc3b2b5)).
- **GPUI has an atlas-upload benchmark, but it only covers Metal and tiles ≤ 256×256.** There are no Windows or large-image numbers in-tree ([gpui_platform/benches/atlas_upload.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_platform/benches/atlas_upload.rs)).

### Inferences
- **Size classes, at 4 bytes per pixel for BGRA8** (derived from the constants above):
  - **6000×4000 (24 MP):** 96,000,000 B (≈ 91.6 MiB) of CPU `RenderImage` plus the same again as a GPU texture. Above the 64 MiB inactive budget, so it is evicted the frame after it stops being painted (if nothing else holds it on screen).
  - **50 MP (e.g. 8192×6144):** ≈ 192 MiB. Decodes and uploads.
  - **100 MP (e.g. 11648×8736):** ≈ 388 MiB of RGBA. Under 512 MiB, so it decodes. Transient peak during decode ≈ RGB8 291 MiB + RGBA8 388 MiB. Both sides < 16384, so it uploads, but needs about 388 MiB of VRAM (shared system RAM on iGPUs).
  - **Panoramas wider than 16384 px** (e.g. 20000×5000): **not drawn**. Anything over 512 MiB decoded (e.g. ~150 MP RGBA) is **rejected at decode**. On D3D feature level 10_1 hardware (which GPUI accepts, [directx_devices.rs L52-62](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_devices.rs#L52-L62)), texture creation above 8192 would likely fail too. That last part is an inference from the D3D10.1 limits; GPUI hard-codes 16384.
- **First paint cost of a full-resolution photo** = one synchronous `UpdateSubresource` of the whole frame (~96 MB for 24 MP) on the UI thread, inside the paint phase, plus a full-size texture allocation. For Spica's "navigation-to-paint" metric this is serial, main-thread work that the WebView spreads across raster and decode threads with mip-level-sized uploads (see Q5). The mitigation is to **only ever give GPUI display-sized `RenderImage`s**: a screen-sized preview, e.g. 2560×1440 ≈ 14 MiB. Use the full-resolution source only for 1:1 zoom, ideally cut into ≤ 4096 px tiles that the app paints itself as several `paint_image` calls / `img()` children.
- **No GPU pre-warming of neighbours through the public API.** `paint_image` returns early for zero-size visible bounds, and the inactive budget is 64 MiB. Spica can keep *CPU-side* BGRA buffers warm, but each navigation still pays an upload unless the neighbour textures are kept "painted" (e.g. hidden or offscreen in the scene, which is a hack) or GPUI is forked to expose a residency API. *Inference.*
- **Memory per displayed full-res image is ~2× the decoded size** (CPU `RenderImage` plus GPU texture), unless the app drops its `Arc<RenderImage>` after the upload. Dropping it triggers auto-reaping of the texture once it is unpainted, so the CPU copy has to stay alive for as long as you want the GPU copy.

### Gaps
- **No upload-latency measurements.** I found none for D3D11 `UpdateSubresource` of 50–400 MB textures in GPUI, nor any GPUI Windows benchmark for large images.
- **Device-loss behaviour is unverified.** I did not verify what happens to large dedicated textures on device loss beyond "Fix DirectX atlas panic after GPU device recovery" (#55878, commit title only).
- **Issues #66595 and #67563** were not read directly; their contents are known only through the PR #67659 description.

## Q3. Windows rendering backend, sampling and filtering quality, custom shaders and dropping to raw GPU

### Takeaway
On Windows, GPUI renders with **Direct3D 11** (feature level 11.1, 11.0 or 10.1) into a flip-sequential swap chain composed with DirectComposition. Images are sampled with **one global `MIN_MAG_MIP_LINEAR` sampler, CLAMP addressing, and textures that have only one mip level**. In practice that is plain bilinear: no mipmaps, no anisotropic filtering, no nearest-neighbour option for pixel-peeping, and no high-quality downscale filter. Strong minification of a photo will alias. GPUI has **no public custom-shader or custom-GPU-primitive API on Windows**. The `Primitive` enum is closed, and the "surface" and "native view" escape hatches exist only on macOS/iOS. Going beyond this requires forking GPUI (Apache-2.0).

### Cited Findings
- **Windows uses D3D11 only** (verified from code): `gpui_platform_windows` default features are `["gpui/default", "d3d11"]`. Its only renderer dependency is `gpui_renderer_d3d11`; the wgpu renderer is used on Linux and the web ([gpui_platform_windows/Cargo.toml L18-34](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_platform_windows/Cargo.toml#L18-L34)). The README lists "Metal, DirectX 11, wgpu, WebAssembly" ([gpui_renderer_d3d11/README.md](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/README.md)).
- **Feature levels:** 11_1, 11_0 and 10_1 are accepted ([directx_devices.rs L52-62](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_devices.rs#L52-L62)).
- **Swap chain and presentation** (verified from code; [directx_renderer.rs L47-57, L71, L398, L1508-1550](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_renderer.rs#L1508-L1550); [vsync.rs L37-53](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_platform_windows/src/vsync.rs#L37-L53)):
  - Render target format `DXGI_FORMAT_B8G8R8A8_UNORM`.
  - Swap chain `DXGI_SWAP_EFFECT_FLIP_SEQUENTIAL`, alpha mode PREMULTIPLIED (DirectComposition) or IGNORE.
  - `Present(0, 0)`.
  - Frame pacing comes from a vsync thread using `DwmFlush` / composition clock waits.
- **Sampler** (verified from code; [directx_renderer.rs L1186-1199](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_renderer.rs#L1186-L1199)): `Filter: D3D11_FILTER_MIN_MAG_MIP_LINEAR`, `AddressU/V/W: CLAMP`, `MaxAnisotropy: 1`, `MaxLOD: FLOAT32_MAX`. Atlas textures are created with `MipLevels: 1` ([directx_atlas.rs L252](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_atlas.rs#L252)).
- **The polychrome sprite pixel shader** does `t_sprite.Sample(s_sprite, tile_position)`. Its only per-sprite image options are `grayscale` (Rec.709 luma `0.2126, 0.7152, 0.0722`), opacity and corner radii ([shaders.hlsl L98, L1366-1430](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/shaders.hlsl#L1366-L1430)). Since 2026-12-11 the UV is clamped to the tile's texel centres ([commit d3d0489](https://github.com/zed-industries/gpui/commit/d3d0489b532ef19c1b5a4ebe9ec13aff6cc3b2b5)).
- **The primitive set is closed** (verified from code): `Primitive` is `Shadow | Quad | Path | Underline | MonochromeSprite | SubpixelSprite | PolychromeSprite | Surface | NativeView` ([scene.rs L589-599](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/scene.rs#L589-L599)).
- **No custom-content escape hatch on Windows:**
  - `Window::paint_surface` (CVPixelBuffer) is `#[cfg(any(target_os = "macos", target_os = "ios"))]` ([window.rs L6104-6120](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L6104-L6120)).
  - `PlatformWindow::attach_native_view` defaults to `None` ("Returns `None` when the platform cannot composite native views") and is only implemented in `gpui_platform_macos` ([platform.rs L1285-1300](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L1285-L1300); [gpui_platform_macos/src/window.rs L2286](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_platform_macos/src/window.rs#L2286)).
  - Release notes say `gpui::surface()` "still draws a `CVPixelBuffer` on macOS" ([RELEASE_NOTES #401](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/RELEASE_NOTES.md)).
- **What *is* exposed:** `PlatformWindow: HasWindowHandle + HasDisplayHandle` (the raw HWND) and `gpu_specs()` ([platform.rs L1199, L1405](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L1199)). I found no accessor for the `ID3D11Device` or device context in the public API (grep of `gpui`/`gpui_platform_windows` src).
- **GPUI's own pitch:** "Draws directly on each platform's graphics API (`Metal`, `DirectX 11`, `wgpu`, WebAssembly) at 120fps" (claim) ([README](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/README.md)). Background on the Metal pipeline: [Zed blog "Optimizing the Metal pipeline to maintain 120 FPS in GPUI"](https://zed.dev/blog/120fps).

### Inferences
- **Fit-to-window display needs CPU pre-scaling.** With bilinear sampling and no mips, a 6000-px photo drawn at about 1500 px (4:1) samples only about 4 of every 16 source texels, so expect aliasing and moiré on fine detail. Spica must produce high-quality pre-scaled tiers on the CPU (Lanczos / area-average, e.g. with `fast_image_resize`) at the exact display size. It should regenerate per zoom bucket, or build its own mip chain as separate `RenderImage`s and pick the nearest level per zoom.
- **No nearest-neighbour filtering at high zoom.** A ">100% shows pixels" mode would need app-side upscaling (CPU nearest-neighbour into a new `RenderImage`), or a GPUI fork adding a sampler choice.
- **Anything GPU-side needs a fork.** That includes GPU colour transforms, tone mapping, custom filtering, a GPU JPEG decode path, and tiled sparse textures. The atlas code is small (d3d11 atlas ≈ 540 lines, renderer ≈ 2,000 lines), so a fork adding a `PolychromeSprite` sampler flag or a "external texture" primitive looks feasible. It would then have to be maintained against a pre-1.0, fast-moving upstream.
- **A separate swap chain via raw HWND is unproven.** Overlaying a separate D3D11/DComp swap chain using the raw HWND is theoretically possible, but GPUI on Windows has no native-view compositing support. Z-order and input integration would be the app's problem. Not verified.

### Gaps
- **Not verified:** whether GPUI on Windows ever falls back to WARP or software rendering; how it behaves on hybrid-GPU laptops (adapter selection logic was not read in detail); and whether DirectComposition adds a frame of latency versus a plain flip-model HWND swap chain.

## Q4. Animated GIF/WebP/APNG, colour management (ICC), HDR / wide gamut, EXIF orientation

### Takeaway
GPUI supports animated GIF and animated WebP by decoding *all frames up front* to BGRA8. APNG is shown as a still. EXIF orientation is applied for static images. There is **no colour management at all**: ICC profiles are ignored and pixels are treated as display-ready 8-bit. The pipeline is 8-bit SDR end to end, so there is **no HDR or wide gamut**. Spica must do ICC conversion, any tone mapping of HDR/EXR, RAW/HEIC/AVIF decoding, and memory-bounded animation playback itself.

### Cited Findings
- **Animation decode** (verified from code; [platform.rs L3560-3625](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3560-L3625)):
  - `decode_animated_frames` iterates `decoder.into_frames()`, swaps every frame to BGRA, and keeps all frames in a `SmallVec<[Frame;1]>`.
  - Frames that fail to decode are skipped; if all fail, the image errors.
  - The GIF decoder budget is `2×canvas + max_frame_bytes`.
  - Animated WebP uses `WebPDecoder::has_animation()` with a transparent background.
  - The PR author says "The fix is to stop keeping every frame, which I'll do separately", which acknowledges that whole-animation memory is unbounded ([commit 693f1be](https://github.com/zed-industries/gpui/commit/693f1be84c05f312cdf26fd8618ac06eff47448e)).
- **Animated WebP** support in `Image::to_image_data` arrived 2026-11-05 (commit 91dcc2f, title in GPUI history).
- **Playback** (verified from code; [img.rs L320-410](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L320-L410)):
  - Frames advance in `request_layout` using `RenderImage::delay(frame_index)`, with drift compensation.
  - `window.request_animation_frame()` is called only while the window is active and `!cx.reduce_motion()`.
  - Animation pauses when the window is inactive (since 2026-03-30, commit 9333b57).
- **APNG** (verified from code): PNG goes through `decode_static_image` (GIF and WebP are the only animated branches), so APNG shows a single frame ([img.rs L656-666](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L656-L666)).
- **Colour management** (verified from code): there are no references to ICC, colour profiles or colour spaces in `platform.rs`, `img.rs` or the D3D11 renderer (grep of `icc|color_profile|colorspace|hdr|R16G16B16A16|FLOAT`). Decoding calls `into_rgba8()` with no profile handling. The swap chain is `B8G8R8A8_UNORM` (Q3). HDR/EXR files are accepted by extension but end up in `into_rgba8()`, which clamps or quantises them to 8-bit ([platform.rs L3538-3557](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3538-L3557)).
- **Windows colour context** (claim, Microsoft docs): when Advanced Color is off, Windows assumes app content is sRGB and does no colour management, so ICC-aware apps must convert themselves. With Advanced Color active, querying the display's default ICC profile returns "no profile". Microsoft recommends the DirectX Advanced Color APIs instead (an FP16/scRGB swap chain) ([Microsoft Learn: Advanced Color ICC profiles](https://learn.microsoft.com/en-us/windows/win32/wcs/advanced-color-icc-profiles)).
- **Chromium/WebView2** (claim, dated): "images that contain an ICC profile seem to be properly handled on desktop Chrome" ([blink-dev colour-management thread](https://groups.google.com/a/chromium.org/g/chromium-dev/c/qRLRdgQFcMg)). Spica currently relies on `createImageBitmap`'s default EXIF handling (`imageOrientation: "from-image"`) ([Spica src/utils/bitmapLoader.ts L1-30](../../src/utils/bitmapLoader.ts)).
- **Loupe/glycin contrast:** Loupe renders on the GPU via GTK. "Several Rust image crates gained ICC profile support" (2023), and GTK HDR/ICC APIs were "discussed for the future" (claim) ([Sophie Herold, GNOME blog: Loupe & glycin posts 2023-08-30 / 2024-09-20](https://blogs.gnome.org/sophieh/category/gnome/image-viewing/)).

### Inferences
- **Colour accuracy on wide-gamut displays would regress.** Moving from WebView2 to GPUI, Spica would lose Chromium's built-in ICC handling of tagged JPEGs (Adobe RGB / Display P3 photos would look desaturated or oversaturated) unless it adds an ICC → sRGB (or → display profile) transform with `lcms2`/`qcms` in its decode workers. The display profile must come from Windows APIs. With Advanced Color on, an ICC-based approach can't target wide gamut at all, and GPUI's 8-bit UNORM swap chain can't either. True HDR or wide-gamut output would require a GPUI fork (FP16 swap chain plus shader changes).
- **Animations need their own decoder for big files.** GPUI keeps every frame decoded and re-uploads frames over the 64 MiB budget every loop. For large animations Spica should use its own streaming decoder (decode N frames ahead, reuse a few `RenderImage`s), or downscale frames to display size.
- **RAW/HEIC/AVIF/JXL formats** are outside both GPUI and Chromium's `<img>`. Spica would need its own decoders either way, so this doesn't differentiate the two approaches, except that in GPUI the decoded pixels go straight to the compositor, with no re-encode or IPC.

### Gaps
- **Chromium's current behaviour is unverified.** I found no current (2026) authoritative Chromium doc on (a) whether WebView2 colour-manages images to the *display* profile or only to sRGB on Windows, and (b) HDR image (PQ/HLG/gain-map) support in WebView2. The available sources are 2015–2019 mailing-list posts and Mozilla bugs.

## Q5. How WebView2/Chromium handles the same pipeline, and where the WebView's inherent overheads are

### Takeaway
In Spica today, a full-resolution image travels a multi-process path:
1. Rust reads the file into a `Vec<u8>` on a blocking thread.
2. wry copies it into a COM `IStream` (`SHCreateMemStream`) on the host UI thread.
3. WebView2 marshals it to the Edge browser process, then to the renderer as a `fetch` body and `Blob`.
4. `createImageBitmap(blob)` decodes it inside Chromium.
5. Chromium's cc/GPU image decode cache uploads it to the GPU process, possibly at a reduced mip level.

Chromium parallelises decode, can upload at reduced scale, and keeps this off the JS main thread when the Blob path is used. The inherent overheads are the extra copies and process hops, the host UI-thread hop in wry, and decoding in a second decoder: Rust already decodes for previews and thumbnails, and Chromium decodes again. A native GPUI app eliminates the IPC and copies. But in GPUI's stock form it *loses* Chromium's parallel, mip-scaled, budgeted decode and upload machinery, which Spica would have to rebuild.

### Cited Findings
- **Spica's current transport** (verified from local code):
  - `register_asynchronous_uri_scheme_protocol("spica-img", …)`. The handler does `tauri::async_runtime::spawn_blocking` → `std::fs::read(&path)` → `Response` with the original encoded bytes for full-resolution images, or a Rust-generated preview (`ensure_preview`, `DEFAULT_THUMB_SIZE`) for `/preview/` ([Spica src-tauri/src/lib.rs L164-200](../../src-tauri/src/lib.rs)).
  - Frontend: `fetch(src)` → `response.blob()` → `createImageBitmap(blob)` ([src/utils/bitmapLoader.ts L16-27](../../src/utils/bitmapLoader.ts)).
  - Spica locks tauri 2.12.7, wry 0.57.0 and webview2-com 0.39.1 ([src-tauri/Cargo.lock](../../src-tauri/Cargo.lock)).
- **wry's WebView2 custom-protocol response path** (wry 0.55.1 source; Spica uses 0.57.0, so this may have changed) ([docs.rs wry 0.55.1 src/webview2/mod.rs](https://docs.rs/crate/wry/0.55.1/source/src/webview2/mod.rs)):
  - The body becomes `SHCreateMemStream(Some(content))` and then `env.CreateWebResourceResponse(stream, status, reason, headers)`.
  - If the async responder is called off the main thread, the work is `PostMessageW`'d to the window's UI thread (`dispatch_handler` / `main_thread_dispatcher_proc`) before the response is set and the deferral completed.
  - Request bodies are read back through an `IStream` in 1024-byte chunks.
- **`SHCreateMemStream`** "pInit … The contents of this buffer are used to set the initial contents of the memory stream", and the stream "does not allow direct access to the stream contents". That implies a copy into stream-owned memory ([Microsoft Learn: SHCreateMemStream](https://learn.microsoft.com/en-us/windows/win32/api/shlwapi/nf-shlwapi-shcreatememstream)).
- **WebView2 process model and costs** (claim, Microsoft):
  - "WebView2 uses Edge's multi-process architecture, so each control launches multiple browser engine processes that add memory and startup overhead". "Each WebView2 control creates its own set of processes, such as browser, renderer, and GPU".
  - Cold start "must spin up its processes and disk caches".
  - Advice: "Reduce unnecessary communication … avoids excessive inter-process communication" and "Implement asynchronous, batched communication, to minimize IPC communication and reduce data copying".

  Source: [Microsoft Learn: Performance best practices for WebView2 apps (updated 2026-11-02)](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/performance).
- **Chromium cc `GpuImageDecodeCache`** (claim, Chromium header comments) ([chromium cc/tiles/gpu_image_decode_cache.h @main](https://chromium.googlesource.com/chromium/src.git/+/main/cc/tiles/gpu_image_decode_cache.h)):
  - It creates "two tasks, one to decode the image, and one to upload". Decode "can occur simultaneously on multiple threads, while upload requires the GL context lock so it must happen on our non-concurrent raster thread".
  - Decoded CPU data sits in "software discardable memory" and uploaded data in "GPU discardable memory".
  - "images which are going to be scaled may be uploaded at lower than original resolution … we may later need to re-upload the image at a higher resolution", using "mip levels rather than exact scales".
  - When the working set is exceeded it falls back to an "at-raster" mode.
  - It has a persistent cache (one entry per image id) and an in-use cache.
- **Main-thread blocking of decode APIs, per a 2025 measurement** (claim; MacBook M1, 6× CPU throttle, ~7 MB of images, no browser versions given):
  - `img.decode()`+`drawImage`, OffscreenCanvas, and `createImageBitmap(img)` **block** Chrome's main thread.
  - `fetch → Blob → createImageBitmap(blob)` **does not block** in Chrome.

  Source: [Web Performance Calendar 2025: "Non-blocking image → canvas"](https://calendar.perfplanet.com/2025/non-blocking-image-canvas/). Spica already uses the Blob path. Older context: [Chrome 50 createImageBitmap post](https://developer.chrome.com/blog/createimagebitmap-in-chrome-50).
- **Tauri IPC binary throughput** (claim, informal): maintainer FabianLars relayed "~5ms on macOS but ~200ms on Windows" for 10 MB of binary IPC, calling it a "non-scientific benchmark" (2024-12-09). A 2025-09 follow-up says "~200ms for 10mb is too slow" ([tauri-apps discussion #11915](https://github.com/orgs/tauri-apps/discussions/11915)). This concerns the IPC (invoke) path, not necessarily the custom-protocol path Spica uses.
- **Spica's current measured baseline** (Spica's own bench, release build, N=7, `bench-results/baseline.json`, gitSha 593a9ae, 2026-08-22) ([bench-results/baseline.json](../../bench-results/baseline.json)):

  | Metric | Median | p95 |
  |---|---|---|
  | NAV_visible | 10.0 ms | 23.3 ms |
  | NAV_rapid | 11.4 ms | 25.2 ms |
  | NAV_warm | 16.3 ms | 28.2 ms |
  | NAV_cold | 62.1 ms | 97.5 ms |
  | PLACEHOLDER_dur | 0 | 0 |
  | TTFI_cold | 465 ms | — |
  | ZOOM_full (full-res paint) | 422 ms | 520.5 ms |
  | fetch_decode_cold | 381 ms | — |

  NAV_visible, NAV_rapid and PLACEHOLDER_dur had hit_rate = 1.0 (n = 84).

### Inferences
- **Overheads a native GPUI app would eliminate:**
  - (a) Copying encoded bytes: Rust `Vec` → `IStream` → browser process → renderer process (at least one copy plus cross-process transfer per image, more inside Chromium).
  - (b) The wry hop to the host UI thread per response. This contends with the window message loop exactly when the user is pressing arrow keys.
  - (c) JS main-thread work: React state, the `fetch`/Blob promise chain, perf marks.
  - (d) Double decoding: Rust already decodes for thumbnails and previews, and Chromium decodes again for display.
  - (e) Browser, renderer and GPU process memory and startup (TTFI_cold 465 ms today).
- **Overheads a stock GPUI app would add or keep:**
  - (a) A full-resolution synchronous upload on the UI thread during paint (Q2).
  - (b) No automatic decode-to-scale or mip-level upload. Chromium may upload a 24 MP photo at a mip level matching its display size; GPUI uploads all 96 MB.
  - (c) No GPU-side budgeted residency beyond 64 MiB of inactive textures.
  - (d) Bilinear-only minification (Q3).
- **Net:** warm navigation in Spica is *already* ~10–16 ms median, below the 100 ms target. A GPUI rewrite mainly has headroom on **NAV_cold / ZOOM_full / TTFI_cold / memory**. It wins there only if Spica implements display-sized tiers, its own decode thread pool, and (for zoom) tiled uploads. A naive `img(path)` port would likely be *slower* on large photos than today: whole-image decode at full resolution, an extra RGBA pass, and a ~96 MB main-thread upload.

### Gaps
- **No 2025–2026 measurement** of WebView2 custom-protocol throughput or latency for 5–50 MB responses on Windows. The ~200 ms per 10 MB figure is informal and concerns IPC, not custom protocols.
- **No measurement of how long Chromium's `createImageBitmap(blob)` takes** for a 24 MP JPEG in WebView2. Spica's `fetch_decode_cold` (381 ms median) bundles fetch, decode and paint for its corpus.
- **Not verified:** whether WebView2 uses shared memory (versus copies) between the host's `IStream` and the browser and renderer processes.

## Q6. Benchmarks and measured comparisons (native Rust GUI vs WebView)

### Takeaway
I found **no rigorous, reproducible benchmark** comparing a native Rust GPU UI (GPUI, egui or iced) against a WebView/Tauri app for image display latency or memory per image. What exists:
- informal Tauri IPC numbers;
- single-run Tauri-vs-Electron memory anecdotes;
- GPUI PR-level VRAM observations;
- Spica's own WebView baseline.

Any decision should rest on a Spica-specific prototype benchmark.

### Cited Findings
- **Tauri vs Electron** (claim, single run on one MacBook): ~172 MB (Tauri) vs ~409 MB (Electron) with six windows, with the caveat "take the following numbers with a grain of salt"; startup difference "negligible" ([Hopp, DEV: Tauri vs Electron](https://dev.to/gethopp/tauri-vs-electron-performance-bundle-size-and-the-real-trade-offs-1el4)).
- **Tauri on WebView2 had "similar memory usage with Electron"**, "given both are based on Chromium" (claim, GitHub issue) ([tauri-apps/tauri#5889](https://github.com/tauri-apps/tauri/issues/5889)).
- **Informal Tauri IPC numbers:** 10 MB binary in ~5 ms on macOS vs ~200 ms on Windows ([tauri discussion #11915](https://github.com/orgs/tauri-apps/discussions/11915)).
- **Tauri's official benchmark suite** includes a 3 MB transfer and a `wry_custom_protocol` case, but runs on ubuntu-latest (WebKitGTK), not WebView2 ([tauri benchmark_results](https://tauri-apps.github.io/benchmark_results/)).
- **GPUI VRAM observations** (single user, Linux, SVG): ~100 MB VRAM at an 8192-px cap vs ~1 GB at 16384; uncapped large SVG ~22 GB ([zed PR #56468 / commit ff1e28f](https://github.com/zed-industries/gpui/commit/ff1e28f64b7027a791e00357cee2bb3cd14ff08d)).
- **GPUI's in-tree benchmarks:** an atlas-upload criterion bench, Metal-only, tiles ≤ 256² ([atlas_upload.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_platform/benches/atlas_upload.rs)). Its README claims "120fps" ([README](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/README.md)).
- **Spica's WebView2 baseline:** the numbers in Q5 ([bench-results/baseline.json](../../bench-results/baseline.json)).

### Inferences
- **A prototype benchmark is needed.** A credible comparison needs a GPUI prototype measured with the same corpus and metrics (NAV_visible, NAV_cold, ZOOM_full, TTFI_cold, and summed working set across *all* processes: msedgewebview2.exe ×N plus the host, vs. a single GPUI process). The biggest *structural* win is probably idle and startup memory and TTFI_cold, from not spawning Edge processes. That is plausible but unmeasured.

### Gaps
- **No published GPUI-vs-WebView measurements** of latency or memory.
- **No published WebView2 measurements** of decode and paint latency for large photos.
- **No reliable idle-memory figure** for a minimal GPUI window on Windows.

## Q7. Other native Rust image viewers: techniques for fast navigation, and what Spica must build itself on GPUI

### Takeaway
Mature native viewers handle the problems GPUI leaves open:
- **oculante** (egui/notan): splits images into GPU-max-size texture tiles, has optional GPU mipmaps (disabled above 64 MP), user-selectable linear or nearest filtering, threaded loading, and a decoded-image cache.
- **Loupe** (GTK4 + glycin): sandboxed decoders hand back GPU-ready memory (memfd), GTK tiles textures larger than the GPU limit, and SVGs are rendered tile-by-tile.

On GPUI, Spica would have to build the equivalents itself: tiling, a mip or tier chain, filter choice, a decoded-image LRU, and colour management.

### Cited Findings
- **oculante** (verified from code @668c83d, 2026-12-08) ([src/texture_wrapper.rs L234-262, L563-640](https://github.com/woelper/oculante/blob/668c83d94230a92b244b56e9d0f8628950350fd2/src/texture_wrapper.rs#L563-L640)):
  - `gen_from_dynamic_image` reads `gfx.limits().max_texture_size` and splits the image into `col_count × row_count` textures, each ≤ the max texture size.
  - Mipmaps are optional (`settings.use_mipmaps`). The UI describes them as "When zooming out, less memory will be used. Faster performance, but blurry." They are disabled when pixel count ≥ `8192*8192` ("disabling mipmaps").
  - Min and mag filters are configurable separately as Linear or Nearest (`linear_min_filter` / `linear_mag_filter`).
  - Supports 8-bit, 16-bit and f32 texture formats via per-type tile copies.
  - Applies EXIF orientation (`image_loader.rs L1049-1059`).
  - Keeps a count-limited decoded cache that deletes the oldest entry when full (`cache.rs`).
- **oculante's own claims:** a "hardware-accelerated interface [that] provides responsive navigation through large images", "threaded image loading", "configurable image caching", "Low cpu usage" ([oculante README](https://www.github.com/woelper/oculante)).
- **Loupe / glycin** (claims, author's blog) ([Sophie Herold: "Viewing Images in GNOME: Loupe and Glycin" (2023-08-30), "Image Viewing and Editing in GNOME 47 and Beyond" (2024-09-20)](https://blogs.gnome.org/sophieh/category/gnome/image-viewing/)):
  - Renders images on the GPU. SVGs use "tiled rendering", passing only the needed tiles to the GPU.
  - Glycin runs one sandboxed decoder process per image (bwrap / flatpak-spawn). Control goes over peer-to-peer D-Bus, and pixel data returns through a sealed memfd that GTK maps directly. The decoder process stays alive to produce more frames or tiles.
  - GTK gained mipmapping. Loupe 47 "reliably handles images over 256 megapixels on systems with limited VRAM" thanks to GTK work.
  - Known limitation: SVGs can look slightly blurry during pinch-zoom.
- **GTK/GSK** (claims, GTK blog/NEWS): "Whenever a texture is bigger than the GL stack supports, GSK will break it into smaller slices", with 16384 cited as the typical max ([GTK blog 2024](https://blog.gtk.org/2024/)). GTK 4.16 NEWS: "Allow uploading of mipmap levels when tiling textures" ([gtk-4.16.0.news](https://download.gnome.org/sources/gtk/4.16/gtk-4.16.0.news)).
- **Chromium does the analogous thing automatically:** decode and upload at mip levels, with budgets (see Q5) ([gpu_image_decode_cache.h](https://chromium.googlesource.com/chromium/src.git/+/main/cc/tiles/gpu_image_decode_cache.h)).

### Inferences: build list for Spica on GPUI (all must be app-side unless GPUI is forked)
1. **A decode worker pool** (rayon / Win32 pool) with **decode-to-scale**: JPEG DCT scaling (libjpeg-turbo / zune-jpeg options) or WIC `IWICBitmapSourceTransform` for fast previews. Output BGRA directly into an owned `Vec<u8>` for `RenderImage::new`.
2. **A tier chain per image:** thumbnail (strip) → screen-fit preview at exact display size → full resolution. Optionally a CPU mip pyramid (½, ¼ …) as separate `RenderImage`s, to avoid bilinear aliasing and keep uploads small. This mirrors Spica's existing preview-tier design.
3. **Tiled full-resolution display for zoom:** cut images into ≤ 4096 px tiles (one `RenderImage` per tile, painted only when visible). This avoids the 16384-px hard limit, the full-image main-thread upload, and the 64 MiB inactive-budget thrash.
4. **An LRU decoded-image cache with a byte budget**, holding `Arc<RenderImage>` for neighbours. Call `window.drop_image` on eviction; GPUI auto-reaps textures when the `Arc` dies.
5. **Colour management** (lcms2/qcms ICC → sRGB or the display profile) and EXIF orientation for custom decoders. GPUI's built-in decoders only do orientation.
6. **Optional GPUI fork points:** a sampler and filter choice (nearest for >100%, mips or anisotropic for minification), an async or deferred upload API or residency hint for preloading, and an FP16 swap chain for HDR.

### Gaps
- **Two viewers were not covered.** I did not read the source of Loupe or glycin (GNOME GitLab) to verify the claims above, and did not cover emulsion, simp or image-roll (no time or tool budget left). Their techniques are not represented here.
- **No measured navigation-latency numbers** were found for oculante or Loupe.
