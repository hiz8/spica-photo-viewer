# GPUI 移行は Spica の「冷えた経路」だけを速くする

GPUI は Zed Industries がコードエディタ Zed のために作った Rust 製の GPU UI フレームワークである。WebView も DOM も持たず、Windows では Direct3D 11 に直接描画する。2026-12-09 に Zed 本体から独立したリポジトリと crates.io の `gpui` 0.3.0（Apache-2.0）として公開されたばかりで、pre-1.0 のため今後も破壊的変更が入ると明言している。GPUI で Windows 向けデスクトップアプリを作れるのは事実だ。Zed 自身が 2025-10 から Windows 安定版を毎週出荷しており、Arke（写真ビューと Quick Look を備えた Windows 用ファイルエクスプローラ）や、少なくとも 4 本の画像ツールが実際に配布されている。ただし Arke は GPUI の週次スナップショットに固定したうえで本体に約 90 件のパッチを当てて出荷しており、GPUI を素のまま使えば Windows 品質のアプリになるわけではない。Spica を GPUI で作り直して、機能を保ったまま速くなるのは次の 4 点に限られる。起動、20MP 原寸デコードを伴う初回表示とズーム（現状 422〜465ms）、全プロセス合計のメモリ、そして WebView2 由来の表示崩れ（W6/W7）である。温まったナビゲーションは中央値 10〜16ms で既にフレーム律速なので、ほぼ変わらない。さらに GPUI 標準の画像経路は、24MP 写真を UI スレッドで丸ごと GPU に転送し、ミップマップも ICC 色管理も持たない。そのため素朴に移植すると、現状より遅くなるうえに色も不正確になる。再構築は条件付きで可能だが、Chromium が暗黙に担っていた画像処理と、約 13k 行ある Web 前提の検証基盤を作り直すコストが大きい。全面移行の前に、同じコーパスと指標で測るプロトタイプを先に作るべきである。

## GPUI は WebView を持たず、D3D11 に直接描く pre-1.0 の Rust フレームワーク

Zed の Nathan Sobo によれば、GPUI はアプリを「ゲームエンジンと同じように、GPU 上のシェーダにデータを供給する形で」組み立てるフレームワークである ([Zed Blog](https://zed.dev/blog/gpui-own-repository))。アプリ全体の状態は `App` が所有する Entity に置き、`Render` を実装した View がその状態から要素ツリーを組み立てる。React と同じく「状態から UI を作る」発想だが、Virtual DOM も hooks もない。普通の Rust 構造体を書き換えて `cx.notify()` を呼ぶと、次のフレームが描かれる ([gpui 0.3.0 README](https://docs.rs/crate/gpui/0.3.0/source/README.md))。レイアウトは Taffy による flexbox、スタイル指定は Tailwind 風のメソッドチェーンで、**8ms ごとに 1 フレーム（120fps）** を目標にしている ([gpui.rs](https://gpui.rs/))。描画には汎用ベクタレンダラを使わない。矩形・影・パス・グリフ・画像といったプリミティブごとに専用シェーダを書き、インスタンシングでまとめて描く ([Zed Blog, 2023](https://zed.dev/blog/videogame))。Spica にとって重要なのは、ブラウザの画像デコーダ・CSS・合成器が丸ごと存在しないことだ。後で見る利点と負担は、どちらもここから生じる。

Windows の描画層は 2025 年に作り直された。最初の Windows 版は Linux 用の Vulkan レンダラ（blade）を流用していたが、「Vulkan に依存しているため Zed が動かない」という報告が相次いだ。そこで Zed チームは **Direct3D 11 バックエンド** を新たに書き、テキストのラスタライズも DirectWrite に切り替えた ([Zed Blog: Windows progress report](https://zed.dev/blog/windows-progress-report))。0.3.0 の `gpui_renderer_d3d11` は D3D の feature level 11_1、11_0、10_1 のいずれかを要求し、DirectComposition と flip-sequential スワップチェーンで画面に表示する ([directx_renderer.rs](https://docs.rs/crate/gpui_renderer_d3d11/0.3.0/source/src/directx_renderer.rs))。macOS は Metal のままで、Linux は 2026-02 に wgpu へ移行した ([commit af8ea0d](https://git.secluded.site/zed/commit/af8ea0d6c26192c45f44f473c0d4a7d6f72ed018))。ビルドには MSVC ツールチェーンと、HLSL をコンパイルするための Windows SDK の `fxc.exe` が必要である ([gpui.rs docs: Windows](https://gpui.rs/docs/platforms/windows/))。

採用判断で最も注意すべきなのは、配布と安定性である。2026-12-09 に GPUI は独立リポジトリ `zed-industries/gpui` へ分離され、同日 crates.io に 0.3.0 が公開された。ただし、コアの保守とマージ権を Zed が持つ体制は変わらない ([Zed Blog](https://zed.dev/blog/gpui-own-repository))。その直前の **約 14 か月（2025-10-22 の 0.2.2 以降）は、公式リリースが途絶えていた** ([crates.io API](https://crates.io/api/v1/crates/gpui))。そのためエコシステムは、Longbridge の開発者が週次で公開する `gpui-pre` スナップショット ([crates.io API](https://crates.io/api/v1/crates/gpui-pre)) や、`gpui-ce`・`gpui-fast` などのフォークに分散した。公式のバージョン方針は「pre-1.0 なので、リリースに破壊的変更が入りうる」というものだ ([gpui.rs docs: Versioning](https://gpui.rs/docs/reference/versioning/))。MSRV の保証もない。さらに、推移的依存のバグ修正がフォークにしかないため、アプリ側に `[patch.crates-io]` を書くよう求めている ([README](https://docs.rs/crate/gpui/0.3.0/source/README.md))。

素の GPUI には、ボタンやテキスト入力といった既製の部品すらない。公式の入力欄サンプルは IME 合成まで手書きしており、約 900 行ある ([azukiazusa.dev](https://azukiazusa.dev/en/blog/gpui-todo-app/))。実務では Longbridge の GPUI Kit（75 以上のコンポーネント、約 22k stars）が事実上の標準になっている ([gpui-kit README](https://docs.rs/crate/gpui-kit/0.13.0/source/README.md))。ただし GPUI Kit にも、ズーム・パンできる画像ビューのような写真ビューア向けの部品はない ([gpui-component 0.13.0 source](https://docs.rs/crate/gpui-component/0.13.0/source/))。

## Windows アプリは作れるが、Arke は GPUI 本体に約 90 件のパッチを当てて出荷している

「GPUI で Windows 向けデスクトップアプリを作れるのか」という問いへの答えは、明確に「作れる」である。Zed は 2025-10-15 に Windows を完全サポート対象とし、それ以降、安定版を毎週出荷している ([Zed Blog: Windows When? Windows Now](https://zed.dev/blog/zed-for-windows-is-here))。0.3.0 の Windows 層には、次の機能が実装済みである ([events.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/events.rs), [window.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/window.rs))。

| 機能 | 実装 |
|---|---|
| 高 DPI | PerMonitorV2 |
| IME | IMM32 ベース |
| 外部からのファイルドロップ | `IDropTarget` |
| ウィンドウの外観 | カスタムタイトルバー、Mica 背景 |
| シェル連携 | ジャンプリスト |

一方で、足りないものもある。URL スキームの登録は Windows では `unimplemented` を返す ([platform.rs](https://docs.rs/crate/gpui_platform_windows/0.3.0/source/src/platform.rs))。単一インスタンス化、インストーラ、自動更新、ファイル関連付けはフレームワークの範囲外なので、cargo-packager（NSIS/MSI を生成する）などで別途組む必要がある ([cargo-packager](https://github.com/crabnebula-dev/cargo-packager))。動作には DirectX 11 対応の GPU が必要で、仮想マシンではエミュレートされたアダプタが使われるため遅くなる ([Zed Docs: Windows](https://zed.dev/docs/windows))。

例に挙がった Arke は、厳密には画像ビューアではなく **Windows 10/11 用のファイルエクスプローラ** である。「フリーズしない、GPU 描画、Rust 製、小さな exe 1 本」を掲げて x64 と ARM64 向けに配布され、公開から 1 か月で約 10.1k stars を集めた ([Arke README](https://github.com/Koimsurai/Arke/blob/main/README.md), [GitHub](https://github.com/Koimsurai/Arke))。それでも写真ビュー、サムネイル、ズーム・パン付きの Quick Look を持っており、その画像まわりの設計は Spica の参考になる。Arke の画像まわりの作りは次のとおりである ([media.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/media.rs), [zoom.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/explorer/preview/zoom.rs))。

| 項目 | Arke の実装 |
|---|---|
| 描画 | BGRA の `image::Frame` から `RenderImage` を作り、`img()` で描く |
| デコード | 最大 3 本の背景スレッドで行う |
| 大きな JPEG | EXIF 埋め込みプレビュー（ファイル先頭の 128KB だけを読む）か、DCT 段階での 1/2〜1/8 縮小デコードで済ませる |
| キャッシュの追い出し | 「参照を捨てるだけではテクスチャが VRAM に残る」ため、`cx.drop_image` を明示的に呼ぶ |
| Quick Look | 長辺 1600px のプレビューを先に出し、ズーム用に長辺 4096px までの画像を別に読み込む |

これは Spica のプレビュー層とほぼ同じ構造である。

ただし Arke の Windows 品質は、素の GPUI ではなく大量の修正の上に成り立っている。Arke は「スナップショット間で API が変わる」として `gpui-pre =0.3.14` に完全固定している ([Cargo.toml](https://github.com/Koimsurai/Arke/blob/main/Cargo.toml))。さらに GPUI のコア・Windows・Linux・wgpu の各クレートを `third_party/` に取り込み、約 142k 行のコピーを抱えている。当てているパッチは **Windows 層に約 48 件、コアに約 27 件、Linux と wgpu に計 14 件、合わせて約 90 件** である ([third_party/README.md](https://github.com/Koimsurai/Arke/blob/main/third_party/README.md))。その中身には、写真ビューアにも直結する問題が含まれる。上流の vsync スレッドが vblank のたびに全ウィンドウを無効化していたため、**アイドル時や最小化中でも 164Hz で毎秒約 1,300 回のコンテキストスイッチ** が起きていた。深度バッファのせいで、2880×1800 に最大化したウィンドウが約 21MB 余分にメモリを使っていた。ドラッグ開始の閾値も、Windows 標準の 4px ではなく 2px になっていた (同上)。別のファイルマネージャ rustyfiles も、GPUI の Windows 層をフォークしている。そのフォークは、OLE ドロップターゲットの解除順序のせいで **ウィンドウを閉じるたびに約 28MB が漏れていた** 問題を直した。また、D3D11 デバイスの生成に約 220ms（debug ビルド）かかると記録している ([gelenmedya/gpui-pre-windows FORK.md](https://github.com/gelenmedya/gpui-pre-windows/blob/2db16dabfd5cba5b61da3ee512605d5e7150f6c8/FORK.md))。

なお Arke は、最初の公開コミット（2026-11-12）から 1 か月で 1,148 コミット・約 423k 行に達している ([Arke commits](https://github.com/Koimsurai/Arke/commits/main))。この速度は通常の手作業の水準を大きく超えるので、人手のチームが GPUI アプリを作る工数の目安にはならない。

Arke 以外にも、GPUI 製で Windows 版を配布している画像ツールが少なくとも 4 本ある。

| アプリ | 種類 | 画像まわりの特徴 | 開始時期と規模 |
|---|---|---|---|
| Pixora | Windows フォトの置き換え | ズーム 1〜1000%、GIF/WebP アニメーション。「プログラムから開く」と既定のアプリに登録される | 2026-11-30〜、約 7k 行 ([README](https://github.com/Galaxy-VN/Pixora/blob/main/README.md)) |
| Lumia | クロスプラットフォームの画像ビューア | テクスチャ上限を超える画像は 512×512 のタイルで表示する。隣接画像を先読みする | 2026-06〜、約 34k 行 ([README](https://github.com/iFence/Lumia/blob/master/README.md)) |
| reveal | 高速な画像ビューア | 自前の Element から `paint_image` を呼ぶ。wgpu の上限に合わせて長辺を 8192px に制限する | 2026-09〜、約 13k 行 ([render/mod.rs](https://github.com/knst0/reveal/blob/main/src/render/mod.rs)) |
| Handpic | RAW の選別ツール | RAW に埋め込まれた JPEG だけを読む。GPUI の Windows 層を独自にフォークしている | 2026-09〜、約 105k 行 ([README](https://github.com/minodisk/handpic/blob/main/README.md)) |

どれも開始から半年未満で利用者も少なく、長期保守の実績にはならない。

WebView 系からの移行例としては、Git クライアントの GitVolt がある。GitVolt は Tauri + CEF から GPUI へ移り、2.0 で起動 0.79→0.21 秒、メモリ 486→125MB、Windows インストーラ 193→36MB という前後比較を公開した ([GitVolt v2.0.0](https://github.com/GitVoltApp/gitvolt/releases/tag/v2.0.0))。ただし計測は Linux 上で行われている。また旧版は Chromium を同梱する CEF 構成なので、システムの WebView2 を使う Spica とは前提が違う。作者自身も、ブラウザ技術が暗黙に与えてくれる細かな操作感が再現できておらず、それを見つけるのに大量の手動テストが要ったと書いている ([HN](https://news.ycombinator.com/item?id=50771404))。Discord も Electron 版を GPUI で書き直すと発表し、初期の Windows ビルドが約 290MB の RAM で動く画面を示した。ただし計測方法は公開されていない ([Windows Latest](https://www.windowslatest.com/2026/11/05/discord-is-killing-its-electron-app-that-can-eat-4gb-of-ram-on-windows-11-and-the-rust-rebuild-uses-just-290mb/))。

## Spica の温まったナビゲーションは既に 10〜16ms で、伸びしろは冷えた経路と起動に集中する

Spica の現行ベースライン（release ビルド、N=7）では、ナビゲーション系の目標がすべて大きな余裕をもって達成済みである ([baseline.json](../bench-results/baseline.json))。プリロード済みの `ImageBitmap` を canvas に描くだけの温まった経路は、中央値で **NAV_visible 10.0ms、NAV_rapid 11.4ms、NAV_warm 16.3ms**（hit_rate 1.0）だ。これは CLAUDE.md の目標 100ms の 1/6 以下で、実質的には 1 フレームと計測用の double-rAF の分しかかかっていない。

ここに到達するまでの経緯は、そのまま「WebView 税」を取り除いてきた記録でもある ([PERFORMANCE_AUTONOMY_PLAN](../docs/PERFORMANCE_AUTONOMY_PLAN.md))。

| 段階 | 問題 | 対策と効果 |
|---|---|---|
| base64 IPC 時代 | TTFI_cold 1,771ms の **71% が IPC** だった | `spica-img` プロトコルで 484ms まで短縮 |
| デコード済みキャッシュ | Chromium が 20MP 画像のデコード結果を勝手に捨てていた | `ImageBitmap` の明示保持で NAV_rapid 377→33.7ms |
| 可視サムネイルへの移動 | NAV_visible が 531ms かかっていた | プレビュー層の導入で 10ms |

ホットパスの WebView 税は、すでに工学的に取り除かれている。GPUI に替えても、ここで得られる改善は数 ms にとどまる。

残っているコストは、20MP JPEG の原寸デコードに集中している。Chromium での取得とデコードは中央値 381ms かかる ([baseline.json](../bench-results/baseline.json))。同じ画像を Rust（`image`/zune-jpeg）でデコードした場合は約 170〜205ms だった ([PERFORMANCE_AUTONOMY_PLAN](../docs/PERFORMANCE_AUTONOMY_PLAN.md))。GPUI 版なら、Rust でデコードした結果をそのまま GPU に渡せる。そのため原寸を必要とする TTFI_cold（465ms）と ZOOM_full（422ms）は、おおむね半分程度まで縮むと見込まれる。ただしこれは 2 つのデコード実測値からの外挿で、直接比較した計測はない。GPUI で約 80MB のテクスチャを転送する時間も、まだ誰も測っていない。

起動では、WebView2 の生成コストがまるごと消える。Spica の記録では、WebView2 の初期化だけで約 480〜550ms かかっている。Spica はその間にサムネイル生成とフォルダ走査を並行して走らせ、このコストを隠している ([startup-latency-design](../docs/superpowers/specs/2026-09-05-startup-latency-design.md), [startup.rs](../src-tauri/src/commands/startup.rs))。プロセス起動から最初の描画までの時間は、16 枚・20MP・キャッシュなしのシナリオで 1,031ms、2,000 枚・キャッシュありのシナリオで 591ms と計測されている (同上)。GPUI では、これが D3D11 デバイスの生成に置き換わる。その時間は Arke が「約 260ms」、rustyfiles が約 220ms と記録している ([instance.rs](https://github.com/Koimsurai/Arke/blob/main/crates/app/src/instance.rs), [FORK.md](https://github.com/gelenmedya/gpui-pre-windows/blob/2db16dabfd5cba5b61da3ee512605d5e7150f6c8/FORK.md))。デバイス生成と画像のデコード・縮小（約 200〜240ms）を並行させれば、最初の描画は数百 ms 規模で早まる計算になる。ただし WebView2 の約 500ms をそのまま削れるわけではない。GPU の初期化とプレビュー生成が、新しいクリティカルパスになる。

メモリは「減る部分」と「減らない部分」に分かれる。WebView2 はコントロールごとにブラウザ・レンダラ・GPU の各プロセスを起動する ([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/performance))。単一プロセスの GPUI では、この分が消える。一方、画像 1 枚あたりの二重保持は残る。Spica は現在、`ImageBitmap` と canvas のバッキングストアで同じピクセルを 2 回持っている ([canvasDraw.ts](../src/utils/canvasDraw.ts))。GPUI でも、CPU 側の `Arc<RenderImage>` を捨てると GPU テクスチャも回収される設計である。そのため、表示している間は CPU と GPU に 1 コピーずつ、計 2 コピーが必要になる ([window.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L1237-L1400))。Arke の記録によれば、統合 GPU では GPU 側のメモリもプロセスのプライベートメモリに数えられる ([third_party/README.md](https://github.com/Koimsurai/Arke/blob/main/third_party/README.md))。そもそも Spica には全プロセス合計のメモリの実測値がないため、改善幅は現時点では数字にできない。

最も確実な利益は、性能指標に表れない表示品質にある。WebView2 では次の 2 つの表示崩れが起き、Spica はそれぞれに回避策を入れている ([code-rationale.md §W6/§W7](../docs/code-rationale.md), [window_transition.rs](../src-tauri/src/commands/window_transition.rs))。

| 問題 | 症状 | 現在の回避策 |
|---|---|---|
| W6 | 起動時に about:blank の暗い背景が約 3 フレーム見える | ページ読み込みまで WebView2 を隠す |
| W7 | 最大化・復元のたびに、古いフレームが新しい位置に表示される | 画面を BitBlt したカバーウィンドウを被せる（771 行） |

設計記録自身が、これを「Picasa のように描画が窓と同じプロセスで同期していれば起きない種類の問題」と書いている。GPUI は同一プロセスで描画するので、この種の問題は原理的に減る。ただし GPUI も DirectComposition と vsync スレッドを介して画面に表示するため、リサイズとの同期が本当に取れるかは、実機で確認するまで断定できない。

| 指標 | 現状（中央値） | GPUI 版の見込み | 根拠 |
|---|---|---|---|
| NAV_visible / NAV_rapid / NAV_warm | 10.0 / 11.4 / 16.3ms | ほぼ同じ | 既にフレーム律速 |
| NAV_cold（プレビューをディスクから読む） | 62.1ms | 小幅に改善 | プロトコルと bitmap 生成は消えるが、2〜3MP の JPEG デコードは残る |
| TTFI_cold / ZOOM_full | 465 / 422ms | 半分程度（推定） | Chromium 381ms に対し Rust 170〜205ms。GPU への転送時間は未計測 |
| 起動から最初の描画まで | 591〜1,031ms（手動計測） | 数百 ms 短縮（推定） | WebView2 約 500ms が GPU 初期化 約 220〜260ms に置き換わる |
| 全プロセス合計のメモリ | 未計測 | Edge 系プロセスの分だけ減る | 1 枚あたりの CPU/GPU 二重保持は残る |
| W6/W7 の表示崩れ | 回避コードで対処 | 回避コードを削除できる見込み | 同一プロセスで描画する。実機での検証が必要 |

## 素朴な移植はかえって遅くなる: GPUI 標準の画像経路は 24MP を UI スレッドで丸ごと転送する

GPUI の `img(path)` をそのまま使うと、上の見込みは逆転する。標準の画像経路は、まずファイル全体を読み込み、背景スレッド（Windows では Win32 スレッドプール）で `image` クレートを使ってデコードする。続いて `into_rgba8()` で 2 つ目の全画素バッファを確保し、画素ごとのループで RGBA を BGRA に並べ替える ([platform.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3538-L3557))。描画時には `paint_image` がフレーム全体を 1 枚のタイルとして扱い、**初回描画の最中に、UI スレッドで D3D11 の `UpdateSubresource` を使って原寸のまま GPU に転送する** ([window.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L5987-L6100), [directx_atlas.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_atlas.rs#L182-L262))。24MP なら約 92MiB である。対照的に Chromium は、複数のスレッドでデコードし、縮小表示される画像は解像度を落としたミップレベルで GPU に上げる ([gpu_image_decode_cache.h](https://chromium.googlesource.com/chromium/src.git/+/main/cc/tiles/gpu_image_decode_cache.h))。Spica が WebView から「無料で」受け取っていたこの仕組みを、GPUI では自分で作る必要がある。

テクスチャ管理も、写真ビューアを想定した作りではない。512px を超える画像は専用テクスチャになるが、`MipLevels: 1` なのでミップマップがない。サンプラは異方性フィルタなしの `MIN_MAG_MIP_LINEAR` 1 種類だけである ([directx_renderer.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui_renderer_d3d11/src/directx_renderer.rs#L1186-L1199))。そのため、大きな写真を強く縮小するとエイリアシングやモアレが出やすい。等倍を超えてピクセルを確認するための最近傍補間も選べない。どちらかの辺が 16384px を超える画像は、ログを残すだけで描画されない。

描画されなくなったテクスチャは、ウィンドウあたり **64MiB** の LRU に入る ([window.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L1237-L1400))。24MP の写真 1 枚はこの予算を超えるので、画面から外れた直後に GPU から追い出され、戻るたびに再転送になる。隣接画像のテクスチャを事前に GPU に載せておく公開 API もない。また Windows では、独自シェーダや外部テクスチャを差し込む手段もない（`surface` 要素は macOS/iOS 専用）([scene.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/scene.rs#L589-L599), [window.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/window.rs#L6104-L6120))。このテクスチャアトラスは 2026 年にメモリリークの修正を何度も重ねており、現在の LRU の設計自体が 2026-12-01 の修正で入ったばかりである ([commit 1fab41c](https://github.com/zed-industries/gpui/commit/1fab41c07b92d1f149090d03ebfc62ba67401e7a))。

色とアニメーションの面では、機能が後退する。GPUI のデコーダ・シェーダ・スワップチェーンには ICC プロファイルの扱いが一切なく、8bit の SDR で完結している ([platform.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L3538-L3557))。Spica は現在、元画像が RGB の場合はプレビュー JPEG に ICC プロファイルを付け直し ([preview.rs](../src-tauri/src/utils/preview.rs))、表示時の色変換を Chromium に任せている。Chromium がプロファイル付きの画像を正しく扱うという記述は、古い議論にしか見つからない ([chromium-dev](https://groups.google.com/a/chromium.org/g/chromium-dev/c/qRLRdgQFcMg))。それでも GPUI に移った場合、Adobe RGB や Display P3 で撮った写真の色ずれを防ぐには、lcms2 や qcms による変換を自前で入れるしかない。Windows は、Advanced Color が無効のときアプリの出力を sRGB とみなし、何も補正しない ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/wcs/advanced-color-icc-profiles))。GIF アニメーションは、全フレームを先に BGRA へ展開して保持する方式である。修正 PR の作者自身が、全フレームを保持するのをやめることが本当の修正だと認めている ([commit 693f1be](https://github.com/zed-industries/gpui/commit/693f1be84c05f312cdf26fd8618ac06eff47448e))。

救いは、Spica がすでに持っている設計が、そのまま処方箋になることだ。GPUI では `ImageSource::Render(Arc<RenderImage>)` を渡すと、キャッシュもデコードも経由せずに描画される ([img.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/elements/img.rs#L541-L559))。そこで Spica は標準の画像経路を使わず、既存の Rust コード（zune-jpeg でデコードし、`fast_image_resize` の Lanczos3 で画面サイズへ縮小する）から BGRA を直接作って渡せばよい。

画面サイズのプレビュー（1920×1080〜3840×2160 の枠、[preview.rs](../src-tauri/src/utils/preview.rs)）なら、2560×1440 でも約 14MiB なので転送は軽い。縮小品質の問題も、プレビュー生成時の Lanczos3 で解決済みになる。ズーム時の原寸表示は、4096px 以下のタイルに分けて、見えている部分だけを描く。予算付きの LRU から追い出すときには `drop_image` を呼ぶ。Lumia の 512×512 タイル、reveal の 8192px 上限、Arke の明示的な追い出しは、いずれもこの同じ問題への答えである。

さらに、セッション中のプレビューを JPEG に再エンコードせず BGRA のまま持てば、エンコード（約 37〜45ms）とブラウザ側の再デコードを省ける。ただし、ディスクキャッシュに残す以上、エンコードと、冷えた起動時のデコードは残る。

逆に、GPUI の UI 側の負荷は Spica にはほとんど関係しない。GPUI は、`cx.notify()` が何が変わったかを伝えられないため、3,000 行のリストでラベル 1 つの変更に 8.4ms かかる、と批判されている ([A Critique of GPUI](https://blog.zortax.de/posts/a-critique-of-gpui))。しかし Spica が持つのは、表示範囲の前後 16 個に仮想化されたサムネイルバーだけである ([memory.ts](../src/constants/memory.ts))。テキスト入力欄もないので、IME や入力部品の未成熟も影響しない。Spica にとっての GPUI の弱点は、ほぼ画像経路だけに集中している。

## 機能維持の本当のコストは、UI 約 5k 行と Web 前提の検証基盤約 13k 行の作り直し

Spica の機能は、JPEG/PNG/WebP/GIF の表示、サムネイルバー、ズーム・パン、全画面、キーボード操作、ファイル関連付けと、数としては少ない。しかし Picasa と同じ操作感を出すための細部が多い ([PROJECT_SPEC.md](../PROJECT_SPEC.md))。移植の内訳を整理すると、引き継げる部分と書き直す部分がはっきり分かれる。

| 領域 | 現在の実装 | GPUI での扱い |
|---|---|---|
| デコード・EXIF 回転・リサイズ・ディスクキャッシュ・Explorer の並び順検出・「プログラムから開く」 | Rust（約 2,000 行） | ほぼそのまま流用できる ([preview.rs](../src-tauri/src/utils/preview.rs), [cache.rs](../src-tauri/src/commands/cache.rs), [explorer_sort.rs](../src-tauri/src/commands/explorer_sort.rs), [file.rs](../src-tauri/src/commands/file.rs)) |
| `spica-img` プロトコル、W6、W7 のカバーウィンドウ、Tauri との配線 | Rust（約 1,000〜1,200 行） | 不要になり、削除できる ([protocol.rs](../src-tauri/src/protocol.rs), [window_transition.rs](../src-tauri/src/commands/window_transition.rs)) |
| 画像に合わせた窓サイズ調整（W1）、起動時の z オーダーと配置（W3/W5） | Win32 のコード | GPUI が公開する HWND ([platform.rs](https://github.com/zed-industries/gpui/blob/29358526635178823e10facbc4c0d1f713deeb0f/crates/gpui/src/platform.rs#L1199)) 経由で流用し、GPUI の窓生成に合わせて再検証する |
| ナビゲーション、ズーム計算、プリローダー、サムネイル生成キュー、バーのジェスチャー | TypeScript 約 5.0k 行（ストア 1,054 行、ImageViewer 845 行） | Rust で書き直す ([store/index.ts](../src/store/index.ts), [useImagePreloader.ts](../src/hooks/useImagePreloader.ts)) |
| 0.1 秒のズーム遷移、バーの自動非表示とフェード、ズーム表示のフェード | CSS 614 行 ([App.css](../src/App.css)) | GPUI のアニメーションで作り直す |
| GIF アニメーション、About のアニメーション SVG ロゴ | `<img>` が無償で再生している | GIF は GPUI 標準で表示できる。SVG は resvg でラスタライズされる ([crates.io deps](https://crates.io/api/v1/crates/gpui/0.3.0/dependencies)) ので、SVG 内の CSS アニメーション ([orbit-animation-design](../docs/superpowers/specs/2026-09-29-orbit-animation-design.md)) は別の方法で作り直す |
| ICC 色管理 | Chromium に任せている | lcms2/qcms で自前実装する |
| インストーラ・ファイル関連付け | Tauri bundler の NSIS とフック ([installer-hooks.nsh](../src-tauri/installer-hooks.nsh)) | cargo-packager などで組み直し、フックを移植する |
| OS からのドラッグ&ドロップ | 未実装 ([DropZone.tsx](../src/components/DropZone.tsx)) | GPUI の `IDropTarget` で追加しやすくなる |
| アクセシビリティ | WebView2 の UI Automation | AccessKit（0.3.0 で公式化。Windows での実績は少ない）([gpui.rs docs](https://gpui.rs/docs/app/accessibility/)) |

Rust の本番コード約 4,050 行のうち、半分は流用でき、4 分の 1 強は削除される。重いのは残りの部分である。Zed 自身の画像ビューアは、ズーム範囲こそ 0.1〜20 倍と Spica（10〜2000%）と同じだが、レイアウトを拡大するだけの実装で、タイル分割もミップ生成もない ([image_viewer.rs](https://github.com/zed-industries/zed/blob/3eac46f51dbe8de1931d2d6a617278879551c5fd/crates/image_viewer/src/image_viewer.rs#L89-L135))。流用できる部品は、GPUI 側にもほとんどない。

見落とされやすいのが、検証基盤である。Spica には Vitest の単体テストが約 8,700 行（451 ケース）あり、e2e・ベンチ・視覚ゲートを担う WebdriverIO のコードが約 4,300 行ある。後者は、アプリに組み込んだ WebDriver サーバー経由で `window.__SPICA_TEST__` や `window.__PERF__` を読み取る仕組みだ ([wdio.conf.ts](../e2e/wdio.conf.ts))。どちらも GPUI には持ち込めない。GPUI のテストハーネスは決定論的なスケジューリングと入力のシミュレーションを備えているが、スクリーンショットを比較する仕組みはない ([gpui.rs docs: Testing](https://gpui.rs/docs/concepts/testing/))。そして CLAUDE.md は、性能変更を採用する条件として、同じベンチで 10% 以上改善し、視覚ゲートにも合格することを求めている ([CLAUDE.md](../CLAUDE.md))。つまり GPUI 版が速いと主張するには、まずこの計測系を作り直さなければならない。

さらに、上流の変化も速い。GPUI の画像まわりだけで、2026-12-01 から 12-11 までの間に 4 件の変更が入った。テクスチャアトラスの作り直し ([#67659](https://github.com/zed-industries/gpui/commit/1fab41c07b92d1f149090d03ebfc62ba67401e7a))、読み込みサイズの上限 ([#68008](https://github.com/zed-industries/zed/pull/68008))、デコード後サイズの上限 ([#291](https://github.com/zed-industries/gpui/commit/693f1be84c05f312cdf26fd8618ac06eff47448e))、アトラス端のにじみの修正 ([#370](https://github.com/zed-industries/gpui/commit/d3d0489b532ef19c1b5a4ebe9ec13aff6cc3b2b5)) である。Arke や rustyfiles と同じように、Windows 層の一部をフォークして保守する覚悟が要る。

## 結論

今回の調査で見えた最も重要な点は、Spica を GPUI に移す理由が「ナビゲーションを速くすること」ではない、ということだ。ナビゲーションの速さは、WebView のままですでに目標を大きく上回っている。GPUI が実際にもたらすのは、別プロセスの非同期合成器に由来する一群の問題（W6/W7、二重デコード、2 プロセスにまたがる計測の突き合わせ）を構造的に消すことと、起動・原寸表示・メモリの改善である。皮肉なことに、Spica が Chromium の制約を回避するために作り込んだプレビュー層、明示的なプリロード窓、予算付きのキャッシュは、GPUI で写真を正しく速く表示するためにまさに必要な設計であり、この投資は移行後もそのまま有効に働く。逆に、色管理や縮小品質のように Chromium が黙って肩代わりしていた部分は、移行して初めて見えるコストになる。また、残るコストの最大要因である 20MP 1 枚あたり約 288ms のプレビュー生成はデコード律速で、UI フレームワークとは無関係だ。libjpeg-turbo の DCT 縮小デコード（1/2 縮小で約 1/4 のコスト）や EXIF 埋め込みサムネイルの活用は、Tauri のままでも GPUI に移っても同じように有効な改善策として残る ([startup-latency-design](../docs/superpowers/specs/2026-09-05-startup-latency-design.md))。

実務的には、全面移行の前に小さなプロトタイプを作るのが筋がよい。GPUI のウィンドウに既存の Rust のプレビュー・キャッシュのコードをつなぎ、`RenderImage` とタイル分割によるズームだけを実装したうえで、同じコーパスを使って NAV_cold、ZOOM_full、TTFI_cold、起動から最初の描画までの時間、全プロセス合計のワーキングセットの 5 つを測る。ここで CLAUDE.md の採用基準を満たして初めて、UI 約 5k 行と検証基盤約 13k 行を書き直す価値が裏付けられる。公式の `gpui` 0.3.0 は公開から 3 日しか経っておらず、GPUI Kit などの周辺ライブラリはまだ `gpui-pre` に依存しているので、数か月待ってリリース周期と周辺の追随を見極めてから着手するのも合理的な選択である。
