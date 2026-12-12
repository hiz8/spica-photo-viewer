# GPUI（Zed Industries の GPU アクセラレーテッド UI フレームワーク）: 汎用デスクトップフレームワークとしての評価（2026-12-12 時点）

調査メモ: 一次情報として crates.io API と、static.crates.io から取得した `gpui` 0.3.0 / `gpui_platform_windows` 0.3.0 / `gpui_renderer_d3d11` 0.3.0 / `gpui-kit` 0.13.0 / `gpui-component` 0.13.0 の公開ソースを直接 grep して確認した（下記の docs.rs ソース URL は同じファイルを指す）。このセッションでは GitHub API（`gh api` と未認証 REST の両方）が 403 で拒否されたため、GitHub の issue・star 数・release は WebFetch 経由の GitHub ページ表示か二次情報に頼っている。WebFetch の要約は小型モデルが生成するため、数値はできるだけ一次ソースで照合した。照合できなかったものは本文中に明記している。

## Q1. アーキテクチャとレンダリングパイプライン（バックエンドの変遷を含む）

### Takeaway
GPUI は「ゲームエンジンのように、GPU 上のシェーダにデータを送る形でアプリを組み立てる」フレームワーク。App が所有する Entity（状態）と、`Render` を実装した View が毎フレーム要素ツリー（Element）を組み立て、Taffy（flexbox）でレイアウトし、Scene をプリミティブ種別ごとのバッチにまとめてプラットフォームネイティブの GPU API で描画する。描画バックエンドはこの 1 年半で大きく変わった。Windows は Vulkan/blade から Direct3D 11 + DirectComposition + DirectWrite へ（2025 年夏）、Linux は blade から wgpu へ（2026 年 2 月）移行し、macOS は Metal のまま。写真ビューアにとって重要なのは、画像が「デコード済み BGRA8 フレームをそのままスプライトアトラス（単一ミップ）へ転送する」方式で描かれる点。

### Cited Findings
**全体設計・プログラミングモデル**
- GPUI は「アプリケーションをゲームエンジンと同じように、GPU 上のシェーダにデータを供給する形で組織する」（Nathan Sobo、2026-12-09）— [Zed Blog: GPUI Has Its Own Repository](https://zed.dev/blog/gpui-own-repository)
- 公式サイトの説明: 「`cx.notify()` を呼んだときだけツリーを再構築し、Virtual DOM の差分計算なしで GPU に直接描画する」。目標は「8 ミリ秒ごとに新しいフレームを描く」こと。スタイリングは Tailwind 風のメソッドチェーン（flexbox、spacing、hover など）— [gpui.rs](https://gpui.rs/)
- README（0.3.0）: 「Views は React のように状態から要素ツリーを作るが、Virtual DOM も hooks もない。普通の Rust 構造体を更新して `cx.notify()` を呼ぶと次のフレームが描かれる」。描画は「各プラットフォームのグラフィックス API（Metal、DirectX 11、wgpu、WebAssembly）に直接、120fps で」行う — [gpui 0.3.0 README (docs.rs source)](https://docs.rs/crate/gpui/0.3.0/source/README.md)
- 概念モデル: 「`App` が entity の状態を所有する」。状態へは `App` / `Context<T>` などのコンテキスト経由でアクセスする。View は「`Render` を実装した型の entity」で、「GPUI は各フレームをウィンドウのルート view から開始し」、view が要素ツリーを構築し、GPUI がレイアウトと描画を行う — [gpui.rs docs: Overview](https://gpui.rs/docs/concepts/overview/)
- 第三者の解説（2026-11 時点のコードで検証済みと記載）: GPUI は immediate mode（毎回データから UI を再構築）と retained mode（UI オブジェクトを保持し差分のみ更新）のハイブリッド。`Entity<T>` は `Rc` に似たハンドルだが、それ単体では読み書きできず `App` 経由で `read()` / `update()` する。`render()` が返す要素は毎レンダー再構築されるので、永続状態は entity のフィールドに置く。状態変更は自動検知されず `cx.notify()` が必須 — [azukiazusa.dev: Building a Desktop ToDo App with GPUI](https://azukiazusa.dev/en/blog/gpui-todo-app/)
- 公式 Quick start: `application()` でアプリを作り `run` でイベントループを開始、`open_window` のコールバックでルート view を生成、`cx.new` で entity を作成、`cx.listener` でハンドラから view 状態にアクセス、`cx.notify()` で再描画 — [gpui.rs docs (Get Started)](https://gpui.rs/docs/)

**レイアウト**
- gpui 0.3.0 は `taffy =0.16.1` に完全一致でピン留めして依存している — [crates.io: gpui 0.3.0 dependencies](https://crates.io/crates/gpui/0.3.0/dependencies)（API: https://crates.io/api/v1/crates/gpui/0.3.0/dependencies）
- 2023 年時点（GPUI 第 1 世代）のレイアウトは「Flutter に強く影響を受けた」方式で、「制約が下に流れ、サイズが上に流れる」設計だった（現行の Taffy ベースとは別物）— [Zed Blog: Leveraging Rust and the GPU to render user interfaces at 120 FPS (2023-03-07, Antonio Scandurra)](https://zed.dev/blog/videogame)

**Scene・プリミティブ・アトラス**
- 2023 年の設計: 汎用ベクタレンダラは作らず「グラフィックスプリミティブごとに専用シェーダを書く」。矩形と角丸は SDF、影はガウシアン畳み込みの近似（Evan Wallace の手法）。矩形・グリフはインスタンシングで 1 ドローコールにまとめる。グリフは OS がラスタライズし、アルファのみを保持してサブピクセル位置ごとに最大 16 バリアントを長寿命の GPU テクスチャへ etagere でビンパッキングする。画像はカラーを保ったまま別テクスチャに置く。テキストシェーピングは OS API（macOS は CoreText）— [Zed Blog (2023-03-07)](https://zed.dev/blog/videogame)
- 現行（0.3.0）の `PrimitiveBatch` の種類は Shadows / Quads / Paths / Underlines / MonochromeSprites / SubpixelSprites / PolychromeSprites（ほかに Surfaces）— [gpui 0.3.0 src/scene.rs](https://docs.rs/crate/gpui/0.3.0/source/src/scene.rs)
- 0.3.0 のその他の主要依存: `etagere`（アトラスのパッキング）、`image ^0.25.1`、`resvg/usvg ^0.49`（SVG）、`lyon_path`、`icu_segmenter`、`accesskit ^0.24.0`、`windows ^0.62` — [crates.io API: gpui 0.3.0 dependencies](https://crates.io/api/v1/crates/gpui/0.3.0/dependencies)

**Windows バックエンドの変遷（時系列）**
- 最初の Windows ビルドは Linux 用の Vulkan ベースのレンダラ（blade）を流用していたが、「Vulkan 依存のため自分のマシンで Zed が動かない」という報告が相次ぎ、DirectX 11 バックエンドを新たに作った。DirectX 11 は「Windows 7 以降で必ず利用できる」。新バックエンドは「Zed のメモリフットプリントを大きく減らした」（数値なし）。シェーダは MSL（macOS）・WGSL（Vulkan）に続く 3 つ目の HLSL 実装が必要になった。テキストは当初 Direct2D を使っていたが、RenderDoc 下で起動時にクラッシュしたためグリフのラスタライズを DirectWrite に切り替え、これで一部の文字・サイズでのクリッピングバグも直った。パス描画では MSAA 用中間テクスチャの確保が非効率で VRAM 割り当て失敗が起きていた。Longbridge チームの修正は Intel GPU で性能を落としたため、最終的には全パスを描画先と同サイズの単一 MSAA テクスチャに描く方式になった（2025-08-19、Max Brunsfeld）— [Zed Blog: Windows progress report](https://zed.dev/blog/windows-progress-report)
- DirectX 11 移植のコミット「windows: Port to DirectX 11 (#34374)」。検索要約によれば、コミット説明は Vulkan 版に比べて「変なバグが減った、ハードウェア互換性が上がった、VSync 対応、色が正確になった」を挙げている（コミット本文は未読）— [git.secluded.site mirror: commit 15ad986](https://git.secluded.site/zed/commit/15ad9863296d427966098f6b9864d5b819725101)
- Windows 安定版（2025-10-15）は「描画に DirectX 11、テキストに DirectWrite」を使う — [Zed Blog: Windows When? Windows Now](https://zed.dev/blog/zed-for-windows-is-here)
- 0.3.0 の実装: Windows のレンダラは別クレート `gpui_renderer_d3d11`（`gpui_platform_windows` の default feature `d3d11`）。D3D feature level 11_1 / 11_0 / 10_1 を要求し、DirectComposition（`IDCompositionDevice` / `IDCompositionVisual`）を使う。DirectComposition を無効にするフラグもある。スワップチェーンは `DXGI_SWAP_EFFECT_FLIP_SEQUENTIAL`。`d3d11` feature を外すと「ヘッドレスで動くがウィンドウは開けない」— [gpui_renderer_d3d11 0.3.0 src/directx_renderer.rs](https://docs.rs/crate/gpui_renderer_d3d11/0.3.0/source/src/directx_renderer.rs), [directx_devices.rs](https://docs.rs/crate/gpui_renderer_d3d11/0.3.0/source/src/directx_devices.rs), [gpui_platform_windows 0.3.0 Cargo.toml](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/Cargo.toml.orig)
- 公式 Windows ガイド: 「`gpui_platform` を追加 feature なしで使うと、Win32 ウィンドウ、Direct3D 11 グラフィックス、DirectWrite テキストになる」。Direct3D 11 対応の GPU とドライバが必要。Release ビルドでは Windows SDK の `fxc.exe` で HLSL シェーダをコンパイルして埋め込む（見つからない場合は `GPUI_FXC_PATH` を設定）— [gpui.rs docs: Windows](https://gpui.rs/docs/platforms/windows/)
- Zed の公式ドキュメントにも「Zed の実行には DirectX 11 互換 GPU が必要」とある。VM ではエミュレートされたアダプタが使われ、性能が落ちることがある — [Zed Docs: Windows](https://zed.dev/docs/windows)
- 注意: 検索結果の要約によれば、Zed の開発者向けドキュメントの一部ページには、Windows で Vulkan を使うという古い記述がまだ残っていた。上記のより新しい情報と矛盾するので、古い記述とみなす — [zed.dev docs/development/windows（検索結果）](https://zed.dev/docs/development/windows?highlight=vulkan)

**Linux / macOS / Web**
- 2026 年 2 月の PR #46758「gpui: Remove blade, reimplement linux renderer with wgpu」。検索結果から引用されたコミットメッセージは「blade グラフィックスライブラリはひどい状態で、Zed ユーザーと GPUI を使うサードパーティアプリの両方で多数の問題を起こしている…wgpu は Rust の UI/グラフィックスのデファクト標準」 — [git.secluded.site mirror: commit af8ea0d](https://git.secluded.site/zed/commit/af8ea0d6c26192c45f44f473c0d4a7d6f72ed018)
- 二次情報: macOS は wgpu に移らず Metal レンダラを維持。wgpu の空ウィンドウは約 100MB で blade の約 10MB より大きいが、実際の Zed では同等以下だった、とされる（一次ソースでの数値確認はできていない）— [news.lavx.hu](https://news.lavx.hu/article/zed-editor-replaces-blade-with-wgpu-for-linux-rendering)
- `gpui_platform` 0.3.0 はターゲットごとに `gpui_platform_macos` / `gpui_platform_windows` / `gpui_platform_linux` / `gpui_platform_web` / `gpui_platform_ios` を選び、`gpui_renderer_wgpu` を optional に持つ — [crates.io API: gpui_platform 0.3.0 dependencies](https://crates.io/api/v1/crates/gpui_platform/0.3.0/dependencies)
- Web（WebAssembly）版は Delta（Zed 社の別製品）のために移植された — [Zed Blog (2026-12-09)](https://zed.dev/blog/gpui-own-repository)

**画像パイプライン（写真ビューア評価に直結。すべて 0.3.0 のソースで確認）**
- `img()` 要素は `image` クレートでデコードする（`decode_static_image` / `decode_gif_image` / `decode_webp_image`）。結果は `Arc<RenderImage>` として asset/ImageCache にキャッシュされる。祖先に `ImageCacheElement` があればそのキャッシュを使い、なければグローバルキャッシュを使う。ローカルファイルは上限 128 MiB（`MAX_LOCAL_IMAGE_BYTES`）、リモートは 32 MiB — [gpui 0.3.0 src/elements/img.rs](https://docs.rs/crate/gpui/0.3.0/source/src/elements/img.rs)
- `Window::paint_image` は、デコード済みフレームのバイト列（幅×高さ×4 バイト）を丸ごと `sprite_atlas.get_or_insert_with` でアトラスへ転送する。512px を超える画像は専用テクスチャ扱いになる — [gpui 0.3.0 src/window.rs](https://docs.rs/crate/gpui/0.3.0/source/src/window.rs)
- D3D11 アトラス: 既定サイズは 1024×1024、`MAX_ATLAS_SIZE` = 16384×16384、`DEDICATED_TEXTURE_THRESHOLD` = 512。どちらかの辺が 16384 を超える要求には `allocate` が `None` を返す。Polychrome（画像）テクスチャは `DXGI_FORMAT_B8G8R8A8_UNORM`、`MipLevels: 1`。サンプラは `D3D11_FILTER_MIN_MAG_MIP_LINEAR` — [gpui_renderer_d3d11 0.3.0 src/directx_atlas.rs](https://docs.rs/crate/gpui_renderer_d3d11/0.3.0/source/src/directx_atlas.rs), [directx_renderer.rs](https://docs.rs/crate/gpui_renderer_d3d11/0.3.0/source/src/directx_renderer.rs)
- ゼロコピーの `surface()` 要素（CVPixelBuffer）は macOS/iOS 専用（`#[cfg(any(target_os = "macos", target_os = "ios"))]`）— [gpui 0.3.0 src/elements/surface.rs](https://docs.rs/crate/gpui/0.3.0/source/src/elements/surface.rs)
- 公式 examples には `image_gallery.rs` / `image_loading.rs` / `gif_viewer.rs` / `drag_drop.rs` / `uniform_list.rs` / `data_table.rs` などがある — [gpui 0.3.0 examples（crate 同梱）](https://docs.rs/crate/gpui/0.3.0/source/examples/)

### Inferences
- 写真ビューア向けの帰結（ソースからの推論で、実測ではない）:
  - (a) 24MP（6000×4000）の写真はデコード後 BGRA で約 96MB になり、それが 1 枚ごとに専用 D3D11 テクスチャへ転送される。
  - (b) ミップマップがない（MipLevels 1）ため、大きな写真を画面サイズへ大幅に縮小するとバイリニアのみになり、エイリアシングやモアレが出やすい。実用上は、アプリ側で表示解像度へ CPU（または自前の GPU パス）でダウンサンプルしてから `RenderImage` を渡す設計が必要になる。
  - (c) 16384px を超える辺を持つパノラマなどはアトラスに入らないので、タイル分割が必要になる。
  - (d) Windows にはゼロコピーの surface がないので、WIC/D3D の共有テクスチャを直接表示する経路は標準では用意されていない。
  
  これは、Spica が現在 WebView2 上で行っているプレビュー層・サムネイル層の設計を、GPUI では自前の画像キャッシュ・テクスチャ管理として作り直す必要があることを示唆する。
- Windows バックエンドは D3D11 で、2025 年後半から Zed 本体の安定版で使われている。Windows 上の「描画そのもの」の成熟度は、2025-10 以前よりかなり高いと考えられる。

### Gaps
- `paint_image` でアトラス確保が失敗したとき（16384px 超）に、エラーを返すのか、何も描かないのか、panic するのかは未確認（`get_or_insert_with` の実装を最後まで追っていない）。
- GPUI のレイアウトが Flutter 風から Taffy へ切り替わった正確な時期（GPUI2 の書き直し、2023 年末〜2024 年初頭と思われる）は、一次ソースで確認できていない。
- Linux のテキストシェーピングの実装（cosmic-text など）は未確認。
- D3D12 への移行計画があるかどうかの情報は見つからなかった。

## Q2. 配布形態（crates.io / git）、バージョン、API 安定性

### Takeaway
2026-12-09 に GPUI は Zed のモノレポから独立リポジトリ `zed-industries/gpui` に分離され、同日 crates.io に `gpui` 0.3.0 と新クレート `gpui_platform` 0.3.0 が公開された。ただしそれまでの約 14 か月（2025-10-22 の 0.2.2 以降）は公式の crates.io リリースがなかった。そのため、エコシステムは Longbridge の開発者が週次で公開するスナップショット `gpui-pre` や、各種フォークに分散していた。現在も pre-1.0 で破壊的変更を明言しており、MSRV の保証もない。

### Cited Findings
- crates.io 上の `gpui` のバージョン履歴:
  - 0.1.0（2022-06-23、yanked。名前確保用と思われる）
  - 0.2.0（2025-10-09）、0.2.1（2025-10-14）、0.2.2（2025-10-22。いずれも mikayla-maki が公開）
  - 0.3.0（2026-12-09、crate サイズ約 5.5MB）
  
  総ダウンロード約 72 万、直近 90 日で約 45 万。repository 欄は `https://github.com/zed-industries/gpui`。owner は Veykril・maxbrunsfeld・mikayla-maki・MrSubidubi と `zed-industries:crates-io` チーム — [crates.io API: gpui](https://crates.io/api/v1/crates/gpui), [owners](https://crates.io/api/v1/crates/gpui/owners)
- `gpui_platform` は 2026-12-09 に新規作成（0.3.0）。説明は「現在のターゲット向けの GPUI プラットフォームバックエンドを選択する」 — [crates.io API: gpui_platform](https://crates.io/api/v1/crates/gpui_platform)
- 独立リポジトリ化（2026-12-09）: ライセンスは Apache-2.0、crates.io に新リリース、新サイト gpui.rs、AGENTS.md とコーディングエージェント向け skills を同梱。Zed と Delta も「あなたのアプリと同じ方法で」新リポジトリから GPUI を取り込む。ガバナンスは「Zed がコアを保守しマージ権を持つ」。バグ修正・ドキュメント・例・ベンチマーク付きの性能改善はいつでも歓迎、新しいコア機能はまず Discussion から。コンポーネントキットなどは各作者のリポジトリに置き、gpui.rs で紹介する。Zed は「永遠に唯一の管理者でいたくはない」とし、GPUI を採用している企業と責任分担について話し始めている — [Zed Blog: GPUI Has Its Own Repository](https://zed.dev/blog/gpui-own-repository)
- 独立前は「GPUI は Zed リポジトリの中にあり、Zed の都合で形作られ、Zed のスケジュールでリリースされてきた」 — [Zed Blog (2026-12-09)](https://zed.dev/blog/gpui-own-repository)。報道: [Phoronix](https://www.phoronix.com/news/Zed-Splits-Out-GPUI)
- 安定性ポリシー:
  - 「GPUI は pre-1.0 なので、リリースに破壊的変更が入りうる」
  - `0.2` 指定は `0.3.0` を許容しない（Cargo の pre-1.0 semver）
  - `gpui` と `gpui_platform` は必ずペアで上げること。互換性のない `gpui` が混在すると 1 ビルド内に別々の `App` 型が 2 つできる（`cargo tree -d` で確認）
  - リリースノートは GitHub Releases と `RELEASE_NOTES.md` の Unreleased 節にある
  
  リリース周期・MSRV・非推奨化ポリシーの記載はない — [gpui.rs docs: Versioning and Releases](https://gpui.rs/docs/reference/versioning/)
- README: 「MSRV の保証はなく、最新の stable に追随する」。さらに、推移的依存のバグがフォークでしか直っていないため、アプリ側のルート `Cargo.toml` に `[patch.crates-io]` を自分で追加するよう求めている。対象は calloop（Linux）、khronos-egl（Linux/EGL）、windows-capture（Windows の screen-capture feature）、wasm_thread（Web）。理由は「Cargo は依存クレートの `[patch]` を無視する」ため — [gpui 0.3.0 README](https://docs.rs/crate/gpui/0.3.0/source/README.md)
- 空白期間の代替: `gpui-pre` は「Zed の GPU アクセラレーテッド UI フレームワーク（zed@344bcda の gpui-pre スナップショット）」。2026-09-03 の 0.3.0 から 2026-12-07 の 0.3.16 まで、ほぼ毎週公開されている。owner は huacnlee（gpui-component の作者）で、総ダウンロード約 117 万。対になる `gpui-pre-wgpu` もある — [crates.io API: gpui-pre](https://crates.io/api/v1/crates/gpui-pre), [owners](https://crates.io/api/v1/crates/gpui-pre/owners)
- フォークの乱立（crates.io）:
  - `gpui-ce`（community fork、0.3.0、2025-12-27 作成、owner philocalyst）
  - `rgpui`（1.8.6、2026-05〜）
  - `open-gpui`（0.2.0）
  - `kael`（0.4.1、「retained GPU UI」）
  - `gpui_rn`（React Native GPUI 用フォーク）
  - Longbridge の性能フォーク `gpui-fast`（0.1.22、2026-10-06 作成、DL 約 53 万）
  
  — [crates.io API: gpui-ce](https://crates.io/api/v1/crates/gpui-ce), [rgpui](https://crates.io/api/v1/crates/rgpui), [open-gpui](https://crates.io/api/v1/crates/open-gpui), [kael](https://crates.io/api/v1/crates/kael), [gpui_rn](https://crates.io/api/v1/crates/gpui_rn), [gpui-fast](https://crates.io/api/v1/crates/gpui-fast)
- 第三者の証言（2026-11）: 「crates.io の素の `gpui` は 0.2.2（2025-10）から更新されておらず、起動コードが現行 GPUI と違う」。そのため `gpui-kit` 0.9.0 経由で `gpui-pre` 0.3.11 を使った — [azukiazusa.dev](https://azukiazusa.dev/en/blog/gpui-todo-app/)
- `gpui-component` 0.5.1（2026-02-05）は `gpui ^0.2.2` に依存していた。0.6.0（2026-09-03）以降は `gpui-pre`（default feature）か `gpui-fast` を選ぶ構成になっている — [crates.io API: gpui-component 0.5.1 deps](https://crates.io/api/v1/crates/gpui-component/0.5.1/dependencies), [gpui-component 0.13.0 Cargo.toml](https://docs.rs/crate/gpui-component/0.13.0/source/Cargo.toml.orig)
- AlphaSignal の報道は、安定 API と大規模な既製コンポーネントを必要とするチームは GPUI の pre-1.0 状態を考慮すべきだとしている — [AlphaSignal](https://alphasignal.ai/news/zed-spins-off-gpui-0-3-0-as-a-standalone-open-source-rust-ui-framework)

### Inferences
- 公式の crates.io 0.3.0 は公開から 3 日しか経っていない。gpui-kit 0.13.0（2026-12-07）は 0.3.0 公開より前に出ており `gpui-pre` に依存している。そのため 2026-12-12 時点では、「公式 gpui 0.3.0 + gpui-component」の組み合わせが crates.io で揃っているかは不明で、短期的にはエコシステム側の追随待ちになる可能性が高い。
- 「Zed の都合で破壊的変更が入る pre-1.0 フレームワーク」というリスクは独立後も残る。0.2 → 0.3 だけで起動コード（`gpui_platform` の分離など）が変わっている。長期保守するアプリは、上流追随のコスト（数か月ごとの API 移行）を見込む必要がある。

### Gaps
- `zed-industries/gpui` の GitHub Releases・RELEASE_NOTES.md の内容（0.2 → 0.3 の破壊的変更の一覧）は、GitHub へのアクセスが拒否されたため読めていない。
- 今後のリリース周期（週次スナップショットか、不定期か）について、公式の約束は見つからなかった。

## Q3. 公式ドキュメントと学習リソース

### Takeaway
2026-12 の独立に合わせて gpui.rs に体系的なドキュメント（Getting Started / Core Concepts / Accessibility / プラットフォーム別ガイド）が整備された。それ以前は「ドキュメントが薄く Zed のソースを読むしかない」というのが第三者の一般的な評価だった。公式 examples は約 44 本で、画像ギャラリーや画像読み込みの例も含む。

### Cited Findings
- gpui.rs/docs の目次:
  - Getting Started: Introduction, Installation, Troubleshooting, Examples, Versioning and Releases, Contributing, Community, API Docs
  - Core Concepts: Overview, Entities and Data Flow, Contexts, Views and Elements, Focus, Actions and Key Bindings, Async and Background Work, Testing
  - App Features: Accessibility
  - Platform Support: macOS, Windows, Linux, Web
  
  導入手順は `cargo add gpui gpui_platform --features gpui_platform/font-kit,gpui_platform/wayland,gpui_platform/x11` — [gpui.rs docs](https://gpui.rs/docs/)
- README が案内する入口は、Get Started Guide、gpui.rs/docs、docs.rs、公式 examples（「レイアウト、テキスト入力、仮想リスト、カスタムシェーダ、メニュー、AccessKit」をカバー）、Discord `#gpui`、GitHub Discussions、awesome-gpui — [gpui 0.3.0 README](https://docs.rs/crate/gpui/0.3.0/source/README.md)
- crate に同梱されている examples は .rs ファイル 44 本（a11y, animation, data_table, drag_drop, gif_viewer, image_gallery, image_loading, input, native_view, testing, uniform_list, window_shadow など）— [gpui 0.3.0 source](https://docs.rs/crate/gpui/0.3.0/source/)
- gpui.rs のショーケース: Zed、Delta（code forge）、Cap（画面録画・動画編集）、OpenLogi、Quiet.md、Sonora、DBDelve、GitComet — [gpui.rs](https://gpui.rs/)
- 第三者の評価（2026-11）: 公式の入力 example は、カーソル移動・選択・IME 合成を手実装しているため「約 900 行」ある — [azukiazusa.dev](https://azukiazusa.dev/en/blog/gpui-todo-app/)
- 検索で見つかった第三者記事の要約: 「Tauri と比べるとまだ薄い」「多くの API は Zed のソースを読むのが一番わかる」「ドキュメントは改善が必要」。ビギナーの製作記は 6 週間かかったと報告し、ライフタイム・トレイト境界・借用チェッカが主な障害だったとしている — [DEV: Building a Desktop Time App with GPUI](https://dev.to/dev-tngsh/building-a-desktop-time-app-in-rust-with-gpui-a-beginners-journey-181m), [gpui-starter: GPUI vs Tauri](https://gpui-starter.freeoxide.com/blog/gpui-vs-tauri-framework/)（後者は GPUI スターターキットの販促サイトなので割り引いて読む必要がある）
- コミュニティの書籍: [gpui-book (vanuan.github.io)](https://vanuan.github.io/gpui-book/appendix_a.html)。ポッドキャスト [Syntax #1043 "I'm Using GPUI For Everything"](https://syntax.fm/show/1043/i-m-using-gpui-for-everything/transcript)（内容は未読）

### Inferences
- 2026-12 以前の記事の多くは、API の古さ（Model/View 時代の用語など）や「crates.io が古い」という前提で書かれている。参照するときは日付に注意が必要。
- ドキュメントは「アプリの骨組み」レベルでは揃った。一方で、高度な画像処理・独自 Element の作り方などは引き続き examples とソースに頼ることになると予想される。

### Gaps
- docs.rs の gpui 0.3.0 の API ドキュメントがどこまで網羅されているか（doc コメント率）は計測していない。
- 日本語の学習資料は azukiazusa.dev（英訳版あり）以外は確認していない。

## Q4. プラットフォームのサポート状況（特に Windows）

### Takeaway
Zed の Windows 安定版は 2025-10-15 に公開され、GPUI の Windows 対応は「Zed という大規模商用アプリが毎週出荷している」レベルに達している。0.3.0 のソースを見ると、PerMonitorV2 の DPI 対応、IMM32 ベースの IME、OLE ドラッグ&ドロップ受け入れ、カスタムタイトルバー（WM_NCCALCSIZE/NCHITTEST）、Mica 背景、ジャンプリストが実装されている。一方、URL スキーム登録は Windows では未実装で、単一インスタンスやファイル関連付けといったアプリ配布側の機能はフレームワークの範囲外。Zed 自身も IME・キーボードレイアウト・マルチモニタ・高リフレッシュレートを課題として挙げていた。

### Cited Findings
**時系列**
- 2025-08-19 時点: Windows 移植は 1 人で始まり、直前の 6 週間は 4 人のエンジニアが Windows に専念していた — [Zed Blog: Windows progress report](https://zed.dev/blog/windows-progress-report)
- 2025-10-15: 「Windows は Zed の完全サポートプラットフォームになった」。安定版と、1 週間先行するプレビューチャネルを毎週更新。WSL/SSH リモート対応。フィードバックを求める重点領域として「WSL ワークフロー、IME とキーボードレイアウト、マルチモニタ構成、120–144Hz ディスプレイ」を挙げている — [Zed Blog: Windows When? Windows Now](https://zed.dev/blog/zed-for-windows-is-here)
- 報道では Windows 移植の遅れが「Windows ではすべてが違う」と表現された（2025-08-22）— [The Register](https://www.theregister.com/2025/08/22/everything_is_different_on_windows/)

**Windows 固有機能（gpui_platform_windows 0.3.0 のソースで確認）**
- DPI: gpui の既定 feature `windows-manifest` が埋め込むマニフェストで `<dpiAwareness>PerMonitorV2</dpiAwareness>` を宣言し、`WM_DPICHANGED` も処理している — [gpui 0.3.0 resources/windows/gpui.manifest.xml](https://docs.rs/crate/gpui/0.3.0/source/resources/windows/gpui.manifest.xml), [gpui_platform_windows src/events.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/events.rs)
- IME: `WM_IME_STARTCOMPOSITION` / `WM_IME_COMPOSITION` と `ImmGetContext`（IMM32）で処理する。TSF（Text Services Framework）を使っている痕跡はソースに見当たらない — [gpui_platform_windows src/events.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/events.rs)
- Windows で CJK IME が有効なとき IME 入力を優先する修正が gpui 層に入っている（コミット抜粋。詳細は未確認）— [git.secluded.site mirror commit 1a0708f](https://git.secluded.site/zed/commit/1a0708f28cf302a0fe726a82b8cba63b839076cb.patch)
- ドラッグ&ドロップ: `IDropTarget` と `IDropTargetHelper` を実装している（外部からのファイルドロップを受ける側）— [gpui_platform_windows src/window.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/window.rs)
- ウィンドウ枠: `WM_NCCALCSIZE` / `WM_NCHITTEST` をハンドリングしてカスタムタイトルバーを実現し、DWM の Mica / MicaAlt 背景（`WindowBackgroundAppearance::MicaBackdrop` / `MicaAltBackdrop`）にも対応 — [gpui_platform_windows src/events.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/events.rs), [src/window.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/window.rs)
- ジャンプリスト: `ICustomDestinationList` を使う `destination_list.rs` がある — [gpui_platform_windows src/destination_list.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/destination_list.rs)
- URL/ファイルを開く: `on_open_urls` コールバックはあるが、`register_url_scheme` は Windows では `Err("register_url_scheme unimplemented")` を返す — [gpui_platform_windows src/platform.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/platform.rs)
- 単一インスタンス（mutex / 名前付きパイプなど）に関するコードは `gpui_platform_windows` に見当たらない（grep でヒットなし）— [gpui_platform_windows 0.3.0 source](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/)
- ツールチェーン: MSVC（x86_64/aarch64-pc-windows-msvc）が必須で GNU ツールチェーンは対象外。Windows 10/11 SDK が必要。最小 Windows バージョンは明記されておらず、「サポートする最古の Windows でテストせよ」とだけ書かれている — [gpui.rs docs: Windows](https://gpui.rs/docs/platforms/windows/)
- 自動更新: Windows では「実行中の `.exe` は上書きできない」ため、Zed は別バイナリの「auto update helper」を終了時・再起動時に動かす。クラッシュ解析は、`.pdb` が大きすぎてインストーラに同梱できないため、オプトインしたユーザーの minidump をサーバー側でシンボル解決する — [Zed Blog: Windows progress report](https://zed.dev/blog/windows-progress-report)

**macOS / Linux / その他**
- README の表現: macOS・Windows・Linux でネイティブに動き、WebAssembly でブラウザでも動く。iOS は実験的 — [gpui 0.3.0 README](https://docs.rs/crate/gpui/0.3.0/source/README.md)
- Linux は Wayland と X11 の両方（feature `wayland` / `x11`）。macOS のテキストには `font-kit` feature を使う — [gpui.rs docs](https://gpui.rs/docs/)
- Gram（Zed フォーク）の issue: VirGL の Linux VM で起動時に `wgpu_renderer.rs` が panic する（wgpu 移行後の回帰の可能性）— [Codeberg: GramEditor/gram #364](https://codeberg.org/GramEditor/gram/issues/364)

### Inferences
- 写真ビューアに必要な Windows 機能のうち、高 DPI、ファイルのドラッグ&ドロップ受け入れ、カスタムタイトルバー、IME（検索欄など）は GPUI 側にある。ファイル関連付け（レジストリ登録・インストーラ側の作業）、コマンドライン引数の処理（`std::env::args` で自前実装）、単一インスタンス化（二重起動時に既存ウィンドウへパスを渡す処理）はアプリ側で自作することになる。Tauri 2 にある `tauri-plugin-single-instance` や bundler のファイル関連付け設定のような既製品は、GPUI 本体には相当するものがない。
- IME が IMM32 ベースなので、TSF 前提の新しい IME 機能（一部の予測変換 UI など）との相性問題が出る可能性はある。ただし、日本語 IME での実際の不具合報告は特定できなかった。

### Gaps
- 2025-10 以降の Windows 固有の未解決 issue（IME・マルチモニタ・高 DPI・120Hz）の現状は、GitHub issue 検索にアクセスできず確認できなかった。
- Windows on ARM64 の GPUI/Zed のサポート状況（D3D11 で動くか、公式ビルドがあるか）は確認できなかった。
- 最低対応 Windows バージョン（Windows 10 のどのビルドからか）は公式に明記されていない。

## Q5. エコシステム（コンポーネント、テーマ、アクセシビリティ、テスト、ホットリロード、パッケージング）

### Takeaway
実用的なアプリ開発には、Longbridge の GPUI Kit（旧 gpui-component）がほぼ事実上の標準になっている。75 以上のコンポーネント、仮想化テーブル・リスト、ドック、テーマ、Markdown/HTML、チャート、コードエディタを揃え、約 22k stars を持つ。アクセシビリティは 0.3.0 で AccessKit（Windows は UI Automation）に対応したが、2025 年時点の第三者テストでは Narrator が内容を読めなかった。テストは決定論的なヘッドレステストハーネスが充実しているが、スクリーンショット比較の仕組みは公式にはない。ホットリロードは Dioxus の subsecond を使う optional feature。インストーラと自動更新は GPUI の範囲外で、cargo-packager などを別途使う。

### Cited Findings
**コンポーネントライブラリ（Longbridge）**
- GitHub の `longbridge/gpui-component` は `longbridge/gpui-kit` へリダイレクトされる。WebFetch 時点の表示は 22.3k stars / 1.4k forks / main に 3,449 commits、Apache-2.0 — [GitHub: longbridge/gpui-kit](https://github.com/longbridge/gpui-component)
- crates.io:
  - `gpui-component` 0.13.0（2026-12-07）。0.6.0（2026-09-03）から 0.13.0 までほぼ毎週リリースされ、総 DL 約 119 万。説明は「GPUI Kit のスタイル付きコンポーネントライブラリ、60 以上のデスクトップ UI コンポーネント」
  - `gpui-kit` 0.13.0 は 2026-09-03 作成
  
  — [crates.io API: gpui-component](https://crates.io/api/v1/crates/gpui-component), [gpui-kit](https://crates.io/api/v1/crates/gpui-kit)
- GPUI Kit README の機能一覧:
  - 「75+ のドキュメント化されたコンポーネントとプリミティブ」
  - 「Production Ready: Longbridge Pro を初日から構築」
  - WebAssembly、AccessKit
  - ヘッドレスウィンドウでの UI 統合テスト
  - 120 FPS
  - 数十万行の仮想スクロールテーブル
  - 可変高の仮想リスト
  - 「200K 行で安定した性能」のコードエディタ（Tree-sitter・LSP）
  - シリアライズ可能なドックレイアウト
  - Markdown/HTML レンダリング、チャート
  - JavaScript 拡張ランタイム `gpui-shell`
  - semantic theme
  
  構成は `gpui-kit`（アプリが依存する 1 クレート）→ `gpui-base`（スタイルなしの振る舞い）＋ `gpui-component`（スタイル付き）— [gpui-kit 0.13.0 README](https://docs.rs/crate/gpui-kit/0.13.0/source/README.md)
- `gpui-component` 0.13.0 のモジュールには avatar、carousel、chart、color_picker、dock、input、list、menu、native_menu、plot、setting、sidebar、table、theme、title_bar、tree、virtual_list、window_border などがある。専用の「image viewer / zoom-pan」コンポーネントは見当たらない — [gpui-component 0.13.0 source](https://docs.rs/crate/gpui-component/0.13.0/source/)
- `gpui-fast`（Longbridge）:
  - 位置づけ: 「性能重視の GPUI フォーク」。実装を `fast/` モジュールにまとめ、上流には小さなフックだけを入れて同期を容易にしている
  - Retained mode で「変化していない view、レイアウトノード、テキスト計測を再利用する」
  - 自己申告のベンチマーク: 60 パネルの静的ウィンドウで 1 フレーム 0.19ms（retention なしでは 3.31ms）、スピナーアニメーション 5.91→0.73ms（−88%）、データテーブルのスクロール 3.07→0.54ms（−82%）
  - Windows では WebView2 コンポジションを opt-in で利用可能
  - 本人たちも「実験的」としている。784 stars
  
  — [GitHub: longbridge/gpui-fast](https://github.com/longbridge/gpui-fast)

**アクセシビリティ**
- 公式ドキュメント（2026-12）: 「GPUI は macOS ネイティブアクセシビリティ、Windows UI Automation、Linux AT-SPI 用の AccessKit アダプタを提供する」。`.role()`、`.aria_label()`、`.aria_toggled()`、`.on_a11y_action()` などの API がある。注意点として「role はキーボード動作やフォーカス管理を追加しない」、`div` に ID を付けるだけではツリーに出ない — [gpui.rs docs: Accessibility](https://gpui.rs/docs/app/accessibility/)
- 0.3.0 は `accesskit ^0.24.0` に、`gpui_platform_windows` は `accesskit_windows` に依存している。スクリーンリーダーの接続・切断で adapter が activate/deactivate される — [crates.io API: gpui 0.3.0 deps](https://crates.io/api/v1/crates/gpui/0.3.0/dependencies), [gpui 0.3.0 src/platform.rs](https://docs.rs/crate/gpui/0.3.0/source/src/platform.rs)
- 過去の状態:
  - 2025-04 の Windows での実機テストでは、GPUI は「Narrator が内容を読めない」、IME は動作。結論は「この段階で GPUI を使うことが想定されているのか自信がない」 — [boringcactus: 2025 Survey of Rust GUI Libraries](https://www.boringcactus.com/2025/04/13/2025-survey-of-rust-gui-libraries.html)
  - 2025 年秋頃の HN スレッドでは「Zed はスクリーンリーダーにとって不透明」というコメントがある — [HN (mirror): Rust cross-platform GPUI components](https://hn.svelte.dev/item/45719004)

**テスト**
- `#[gpui::test]`、`TestAppContext`（ウィンドウ不要）、`VisualTestContext`（ウィンドウ・描画要素）がある。`simulate_click` / `simulate_keystrokes` / `simulate_input` で入力をシミュレートし、`run_until_parked` / `advance_clock` で実時間を待たない決定論的スケジューリングができる。ほかに `SEED` による再現、`#[gpui::property_test]`（proptest）、リーク検出もある。制約は「これらはネイティブ入力やスクリーンリーダー連携は検証しない」こと。スクリーンショット／ビジュアル回帰テストへの言及はない — [gpui.rs docs: Testing](https://gpui.rs/docs/concepts/testing/)
- GPUI Kit は `gpui_kit::test::{TestWindowExt, ..., ElementSnapshot}` を提供し、ヘッドレスウィンドウで実コンポーネントを描画して状態・フォーカス・レイアウト・アクセシビリティ属性を検証できる — [gpui-kit 0.13.0 README](https://docs.rs/crate/gpui-kit/0.13.0/source/README.md)

**ホットリロード／開発ツール**
- gpui 0.3.0 の feature `hot-reload` は Dioxus の `subsecond` / `dioxus-cli-config` を使い、「`dx serve --hot-patch` で起動すること」を要求する（dx 開発サーバーがなければ警告を出して無効になる）。ほかに `inspector`、`profiler`、`leak-detection` feature がある — [gpui 0.3.0 src/hot_reload.rs](https://docs.rs/crate/gpui/0.3.0/source/src/hot_reload.rs), [crates.io API: gpui 0.3.0（features）](https://crates.io/api/v1/crates/gpui/0.3.0)

**パッケージング・インストーラ・自動更新**
- GPUI 本体にバンドラはない。既定 feature `windows-manifest` は `embed-resource` でマニフェストを埋め込むだけ — [crates.io API: gpui 0.3.0](https://crates.io/api/v1/crates/gpui/0.3.0)
- cargo-packager（CrabNebula）は macOS/Windows/Linux のインストーラやバンドルを作るツールで、Windows では NSIS（.exe）と MSI（WiX）を生成する。署名付きの自己更新を行う `cargo-packager-updater` もある — [GitHub: crabnebula-dev/cargo-packager](https://github.com/crabnebula-dev/cargo-packager), [CrabNebula docs](https://docs.crabnebula.dev/packager/)
- GPUI アプリの実例:
  - OpenLogi は Windows の自動更新に `gpui-updater` クレートを使い、MSI を SHA-256 と minisign で検証する — [GitHub: AprilNEA/OpenLogi PR #504](https://github.com/AprilNEA/OpenLogi/pull/504)
  - Cap は Windows 用に NSIS インストーラと updater アーティファクトを作る — [Greptile: Cap desktop build docs](https://www.greptile.com/grepository/capsoftware/cap/docs/desktop-build-and-distribution)
- コミュニティの書籍は「Electron には組み込みの自動更新があるが GPUI にはない。Inno Setup や WiX で包み、更新フローは自分で作る」としている — [gpui-book ch.14](https://vanuan.github.io/gpui-book/chapter_14.html)

### Inferences
- Spica の e2e ビジュアルゲート（スクリーンショット比較）に相当するものを GPUI で作る場合は自前実装になる。GPUI のテストハーネスはロジック・入力・レイアウト検証が中心で、ピクセル比較の仕組みは公式にない。
- Tauri bundler（MSI/NSIS、updater、ファイル関連付け、single-instance プラグイン）がそのまま置き換わるわけではない。cargo-packager と自作または小規模クレートを組み合わせて再構築するコストが発生する。
- AccessKit 対応は 0.3.0 で公式化された新しい機能で、Windows（UIA/Narrator）での実地評価はまだ少ないと思われる。

### Gaps
- GPUI のアクセシビリティ対応がいつ入ったか（Zed の何版からか）、Zed 本体がスクリーンリーダーに対応したかは確認できなかった。
- テーマシステム（GPUI Kit の semantic theme）の詳細と、OS のダーク/ライト追従の仕組みは調べていない。
- `cargo-packager-updater` が Tauri 以外のバイナリで問題なく使えるかの確認は取れていない。

## Q6. サードパーティ開発者が報告する制約・不満点

### Takeaway
繰り返し挙がる不満は次の 6 点。(1) ドキュメント不足（2026-12 に改善）、(2) pre-1.0 の頻繁な破壊的変更と、2025-10〜2026-12 の crates.io 空白によるフォーク乱立、(3) 素の GPUI には既製ウィジェットがなく、テキスト入力すら自前（約 900 行）なので GPUI Kit が事実上必須、(4) 依存数とコンパイル時間、(5) 状態変更の通知が手動（`cx.notify()`）でハマりやすい、(6) 当初アクセシビリティがなかった。バイナリサイズは Rust UI 一般で 10–15MB 程度という見方がある。

### Cited Findings
- 「GPUI 自体にはボタンやテキスト入力のような既製コンポーネントがない」。公式の入力例は IME 合成まで手実装しており約 900 行。「GPUI は Entity のフィールドが変更されたことを自動検知しない」 — [azukiazusa.dev (2026-11)](https://azukiazusa.dev/en/blog/gpui-todo-app/)
- HN（gpui-component の投稿、515 points、2025 年秋頃）のコメント:
  - 依存関係: 「唯一心配なのは約 900 の依存関係を使うこと」（nicce）
  - コンパイル時間: 「編集のたびにかなりのコンパイル時間がかかると予想される」（nu11ptr）
  - バイナリサイズ: Rust UI ツールキットは LTO と ICU/WGPU などを含めて一般に 10–15MB、最小化すれば約 5MB（nicoburns。GPUI 固有の実測ではない）
  - イベントループ: GPUI は「イベントループの所有を要求する」（Animats。egui との対比）
  - ネイティブ性: 「GPUI はネイティブ OS ウィジェットではない」（hsn915）
  - 省電力: コンポーネントデモのバックグラウンドのエネルギー影響はゼロではないが、入力例はゼロ（daakus、macOS）
  
  — [HN mirror: item 45719004](https://hn.svelte.dev/item/45719004)
- gpui 0.3.0 クレートに同梱された Cargo.lock には 490 パッケージが載っている（全プラットフォームと dev 依存を含む上限値で、Windows 単体のビルドではこれより少ない）— [gpui 0.3.0 Cargo.lock](https://docs.rs/crate/gpui/0.3.0/source/Cargo.lock)
- 推移的依存のバグ修正がフォークにしかなく、アプリ側に `[patch.crates-io]` を書く必要がある（Windows では screen-capture feature 使用時の windows-capture）。MSRV の保証もない — [gpui 0.3.0 README](https://docs.rs/crate/gpui/0.3.0/source/README.md)
- 第三者記事の要約: pre-1.0 で破壊的変更が多い、初回ビルドが遅い、Model/View/Entity/Context などの概念の習得に時間がかかる、エラーメッセージが難解、エコシステムが小さい、Rust 経験のないチームには不向き — [DEV: beginner's journey](https://dev.to/dev-tngsh/building-a-desktop-time-app-in-rust-with-gpui-a-beginners-journey-181m), [gpui-starter: GPUI vs Tauri](https://gpui-starter.freeoxide.com/blog/gpui-vs-tauri-framework/)（販促サイト）
- 2025-04 の Windows 実機調査での GPUI の評価: 「この段階で GPUI を使うことが想定されているのか自信がない」（ビルドと IME は OK、Narrator は内容を読めない）— [boringcactus (2025-04-13)](https://www.boringcactus.com/2025/04/13/2025-survey-of-rust-gui-libraries.html)
- Windows 移植の過程で Zed チーム自身も、パス規約の違い・キーボードレイアウト・VRAM 制約（ディスクリート GPU は macOS のユニファイドメモリより制約が大きい）に苦労したと述べている — [Zed Blog: Windows progress report](https://zed.dev/blog/windows-progress-report)
- フォークの乱立（gpui-ce, rgpui, open-gpui, kael, gpui_rn, gpui-fast, gpui-pre）は、上流の配布の空白と、Zed 主導の優先順位への不満の表れと読める — [crates.io API（Q2 参照）](https://crates.io/api/v1/crates/gpui-ce)

### Inferences
- 写真ビューアに特有の不足（ズーム・パン可能な画像ビュー、色管理（ICC）、EXIF 回転、メタデータ表示）は、GPUI にも GPUI Kit にも既製品として見当たらない。カスタム Element と自前の画像パイプラインで作ることになる。
- Spica のような小規模チームのプロジェクトでは、上流の破壊的変更への追随と自前ウィジェットの開発・保守が主要なコストになる。

### Gaps
- GPUI アプリのクリーンビルド時間とインクリメンタルビルド時間の実測値（Windows・MSVC）は見つからなかった。
- GPUI 最小アプリと GPUI Kit アプリの Windows リリースバイナリサイズの実測値は見つからなかった。
- GitHub issue（zed-industries/gpui、`gpui` ラベル）の直接調査は GitHub アクセス拒否のためできなかった。

## Q7. 性能特性（公式の主張と独立した計測の区別）

### Takeaway
公式の主張は「120fps（8.33ms/フレーム）」「キー入力に 1 フレーム以内で応答」が中心で、メモリ・起動時間の定量的で再現可能な公式ベンチマークは見つからなかった。Zed と VS Code の比較記事は多数あるが、手法が不明か、バージョン表記が怪しいものが多い。最も具体的な数値は Longbridge の gpui-fast が自己申告した「上流 GPUI は複雑な UI で 1 フレーム 3–6ms の CPU を使う」というもので、上流がフレームごとに view を再構築するコストの大きさを示している。

### Cited Findings
- 公式の主張:
  - 60–120fps のディスプレイでは「1 フレームあたり 8.33ms しかない」。目標は 120FPS — [Zed Blog (2023-03-07)](https://zed.dev/blog/videogame)
  - 「8 ミリ秒ごとに新しいフレームを描く」 — [gpui.rs](https://gpui.rs/)
  - Zed は「すべてのキーストロークに 1 フレーム以内で応答する」ように作られた — [Zed Blog (2026-12-09)](https://zed.dev/blog/gpui-own-repository)
- Zed の比較ページ（公式、2026-05-01 更新、手法の記載なし）: Zed は通常 1 秒未満で起動し（VS Code は拡張機能込みで 3–5 秒以上）、メモリ使用量はしばしば 3–4 分の 1 — [zed.dev/compare/vscode](https://zed.dev/compare/vscode)
- D3D11 バックエンドへの移行で「Zed のメモリフットプリントが大きく減った」（数値なし）— [Zed Blog: Windows progress report](https://zed.dev/blog/windows-progress-report)
- 第三者の数値（いずれも手法が不明確なので参考値）:
  - Zed 起動 0.6 秒 vs VS Code 1.3 秒、アイドル時メモリ 222MB vs 3,549MB（2026-07 の再テストと主張）— [tech-insider.org](https://tech-insider.org/zed-vs-vscode-2026/)
  - dev.to の複数記事は「VS Code 2.0」「Zed 0.150」など実在が確認できないバージョン表記を使い、結果も相互に矛盾している（Zed のメモリが 40% 多いとする記事と、3.8 分の 1 とする記事がある）— [dev.to (johalputt)](https://dev.to/johalputt/vs-code-20-vs-zed-0150-startup-time-and-memory-usage-benchmark-5f0e)
  - GPUI アプリはアイドル時 30–80MB の RAM という主張もあるが、出典は GPUI スターターキットの販促サイトで、計測条件の記載はない — [gpui-starter](https://gpui-starter.freeoxide.com/blog/gpui-vs-tauri-framework/)
- Linux の wgpu 移行: 空ウィンドウが約 100MB（blade は約 10MB）だが、実際の Zed では同等以下。CPU が約 20% 改善したとの報告もあるが、いずれも一次ソースでは未確認 — [news.lavx.hu](https://news.lavx.hu/article/zed-editor-replaces-blade-with-wgpu-for-linux-rendering), [wikidocs (韓国語)](https://wikidocs.net/blog/@jaehong/7620/)
- gpui-fast の自己申告ベンチマーク（`gpui_perf` ショーケース、メインスレッドの 1 フレームあたり CPU）。注記は「結果はワークロードに依存する」:

  | シナリオ | 上流 GPUI | gpui-fast | 削減率 |
  |---|---|---|---|
  | スピナー | 5.91ms | 0.73ms | −88% |
  | サイドバーのスクロール | 5.95ms | 0.79ms | −87% |
  | データテーブルのスクロール | 3.07ms | 0.54ms | −82% |
  | 相場ストリーミング | 5.06ms | 1.35ms | −73% |

  GPUI Kit のストーリー 76 本中 75 本でスクロール時の CPU が減り、平均約 37% 減 — [GitHub: longbridge/gpui-fast](https://github.com/longbridge/gpui-fast)
- Windows 上の Zed の既知の性能課題: VM ではエミュレートされたアダプタを使うので遅くなる。120–144Hz ディスプレイへの対応を重点課題としてフィードバックを求めていた（2025-10）— [Zed Docs: Windows](https://zed.dev/docs/windows), [Zed Blog (2025-10-15)](https://zed.dev/blog/zed-for-windows-is-here)

### Inferences
- GPUI の速さは主に「UI の描画・入力レイテンシ」の速さで、写真ビューアのボトルネックになりやすい画像デコード・リサイズ・ディスク I/O は GPUI の範囲外。GPUI へ移行しても、デコードパイプライン（Spica の Rust バックエンド側にすでにあるもの）の性能は変わらない。移行で得られるのは、主に IPC（Tauri の WebView ↔ Rust 間の画像転送）と WebView2 の描画・合成のオーバーヘッドがなくなることだと推定される。逆に、Q1 で見た「フル解像度フレームのアトラス転送」「ミップなしの縮小」は、自前で設計しないと品質・速度の両面で WebView2（ブラウザの画像デコード・縮小の最適化）より不利になりうる。
- 上流 GPUI は、変化のあるフレームで view ツリーを再構築・再レイアウトする。gpui-fast の数値から見て、要素数の多いグリッド（サムネイル一覧）では 1 フレームあたり数 ms の CPU コストが見込まれる。`uniform_list` などの仮想化が前提になる。

### Gaps
- GPUI（または GPUI Kit）製アプリと Tauri/WebView2 アプリを同条件で比べた、独立かつ再現可能なメモリ・起動時間・入力レイテンシの計測は見つからなかった。
- 大量の画像（数百枚のサムネイル、20MP 以上の写真）を GPUI で扱ったときの VRAM 使用量とフレーム時間の公開計測は見つからなかった。

## Q8. 代替フレームワークとの比較（画像中心の Windows デスクトップアプリという観点で簡潔に）

### Takeaway
2025-04 に Windows 上で行われた実機調査（Narrator と日本語 IME で検証）では、egui・Slint・Dioxus（WebView）が比較的実用的、iced・Floem・Makepad・Xilem はアクセシビリティか IME に問題あり、という結果だった。画像中心の Windows アプリでの成熟度を直接比べたベンチマークは見つからなかった。GPUI は「Zed という大規模商用アプリで鍛えられた Windows 描画層」と「GPUI Kit の豊富なコンポーネント」が強みで、弱みは pre-1.0 の API 変動。

### Cited Findings
以下の実機結果はすべて 2025-04-13 時点で Windows・Narrator・日本語 IME を使ったもの — [boringcactus: A 2025 Survey of Rust GUI Libraries](https://www.boringcactus.com/2025/04/13/2025-survey-of-rust-gui-libraries.html)

- **egui**: Narrator は動作、IME の合成も動作（Tab キーが食われる問題あり）。評価は「完全に妥当な選択肢に見える」。別の比較記事は、immediate mode でレイアウトエンジンが基本的なため、複雑なレスポンシブレイアウトは難しいとしている — [pistack.xyz (2026-08-25)](https://www.pistack.xyz/posts/2026-08-25-rust-gui-frameworks-egui-iced-slint-comparison/)
- **iced**: Narrator は内容を読めず、IME は起動しなかった。COSMIC デスクトップ側ではアクセシビリティ作業が進んでいるが、iced 本体にはまだない、との HN コメントがある。HN では iced で「エンタープライズ級の豊かな UI を作れた」という報告もある — [HN mirror 45719004](https://hn.svelte.dev/item/45719004)
- **Slint**: Narrator は動作、IME は確定後の漢字は正しいが変換中の文字が表示されない。評価は「完璧ではないが、この 4 年で大きく進歩した」。ライセンスは GPLv3／Royalty-Free（「組み込みシステムを除くプロプライエタリアプリを構築可」）／商用の三本立て — [slint.dev/pricing](https://slint.dev/pricing)
- **Makepad**: Narrator はウィンドウクロームを認識できず、IME は動くが変換ウィンドウがウィンドウ外に出る。評価は「今のところ Makepad は Makepad チームのために作られていると思う」
- **Xilem / Masonry**: Narrator は内容を認識するが位置がずれる。IME は動くが一部で豆腐（文字化け）が出る。評価は「このアーキテクチャはかなり良さそう」。pre-1.0 で「最先端を我慢できるなら使える」とされる
- **Floem**（Lapce 用）: Narrator はテキストを読めず、IME は起動しない。評価は「現時点ではダメ」
- **Dioxus**: Narrator も IME も動作。評価は「いつも惨めにならずに実務で使えるだろう」。ただしこれは WebView ベースの Dioxus desktop の結果で、ネイティブ描画の Blitz の評価ではない
- **Tauri**（2026-01 追記）: Narrator は動作、IME の変換ウィンドウがウィンドウ外に出るが変換自体は動く
- **GPUI**（参考）: 同調査ではビルド OK、IME OK、Narrator は内容を読めない（2025-04 時点。その後 AccessKit 対応が入った。Q5 参照）

### Inferences
- 「Windows で日本語 IME と高 DPI がまともに動き、画像中心で、商用品質の実績がある Rust ネイティブ UI」という条件では、GPUI（Zed・Longbridge Pro・Cap などの実績）、egui（ツール用途での実績）、Slint（ライセンスに注意）が現実的な候補になる。iced・Floem・Makepad・Xilem・Blitz は 2025 年時点の Windows 実機評価に不安が残る。
- ただし、どのフレームワークでも、写真ビューアの中核（大きな画像のタイル表示・ミップ・色管理）は自前の GPU 実装になる。この点で GPUI が特別に有利というわけではない。egui や iced は wgpu のテクスチャを直接扱いやすく、カスタムシェーダの自由度では GPUI の D3D11 固定バックエンドより有利な面がある可能性がある（未検証）。

### Gaps
- 2026 年時点で各フレームワークを Windows 上で再評価した実機調査（2025-04 の boringcactus 調査の更新版）は見つからなかった。
- 画像中心アプリ（大きな写真のズーム・パン、サムネイルグリッド）で各フレームワークの性能を比較したベンチマークは見つからなかった。
- Dioxus Native（Blitz）と Makepad の 2026 年時点の Windows 成熟度は確認できなかった。
