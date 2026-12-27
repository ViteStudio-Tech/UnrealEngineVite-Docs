# ueVite26 November Major

<tldr>
<p>
November は September Major と比べて<b>10〜22% のパフォーマンス向上</b>をもたらし、オプトインの <b>UE5.8 および Vite HDR モード</b>、<b>Uncharted 2 トーンカーブ</b>、シェーダー単位の DDC キャッシュを備えた <b>STB シェーダープリプロセッサ</b>、<b>UE5 Flat UI</b> エディタテーマ、検索可能な Slate コンテキストメニュー、バックポートされた <b>UE 5.9 MCP サーバー</b>とエディタツールセット、<b>Graph DSL</b>、および <b>MSVC 14.52</b> 対応を追加します。
</p>
<p>
ブランチ <code>ueVite26-NovemberMajor-release</code> &middot; ベース:
<a href="ueVite26-SeptemberMajor.md">ueVite26 September Major</a>
</p>
</tldr>

| 状態 | 開発期間 | ベース | コミット数 |
|---|---|---|---:|
| Major | 2026 年 10〜11 月（2026 年 12 月 15 日まで保守） | [ueVite26 September Major](ueVite26-SeptemberMajor.md) | 16 |

## ハイライト

<deflist>
<def title="レンダリングとパフォーマンス（10〜22% 向上）">
シャドウ、レイトレーシング、リフレクション、ボリュメトリックフォグとクラウド、半透明、GPU カリングのビジュアル品質を改善し、複数のホットパスにおける CPU/GPU オーバーヘッドを削減しました。あわせて UE 5.7 のメモリアロケーション更新（<code>MallocBinned2</code>、<code>MallocBinned3</code>、<code>MallocMimalloc</code>）をバックポートしています。直近リリース比で <b>10%〜22%</b> の性能向上が見込まれます。
</def>
<def title="HDR とポストプロセス">
既定の UE4 モード（<code>0</code>）に加えて、オプトインの <b>UE5.8</b>（<code>r.Vite.HDR.Mode 1</code>）および <b>Vite（SDR 基準）</b>（<code>r.Vite.HDR.Mode 2</code>）HDR モードを追加しました。事前補正付きの scRGB 出力、ワーキングカラースペース設定、ローカルエクスポージャー制御、Filmic および Standard ACES と並ぶ <b>Uncharted 2</b> トーンカーブを備えます。
</def>
<def title="シェーダーコンパイル">
従来のプリプロセッサに代えて <b>STB プリプロセッサ</b>（<code>stb_preprocess</code>）を導入し、<code>r.ShaderCompiler.JobCacheDDC</code> によるシェーダー単位の DDC キャッシュ、非同期ジョブ投入（<code>r.ShaderCompiler.AsyncSubmitJobs</code>）、ワーカーポーリングの改善、決定論的な D3D シェーダーバイトコードを追加しました。
</def>
<def title="UE5 Flat UI と Slate メニュー">
Content Browser、Details、Outliner、アセットエディタ全般に <b>UE5 Flat UI</b> テーマを追加しました（<b>Editor Preferences &gt; General &gt; Flat UI</b> で設定可能、10 種類のフォントを同梱）。Slate のコンテキストメニューがネストされた結果の検索に対応しました。
</def>
<def title="エディタ自動化（UE 5.9 MCP、Toolset、Graph DSL）">
UE 5.9 の <b>Model Context Protocol（MCP）</b>サーバー（<code>Engine/Plugins/Experimental/ModelContextProtocol</code>）、<code>ToolsetRegistry</code>、30 以上のエディタツールセット（<code>AllToolsets</code> で集約）、およびグラフアセット編集用の S 式ランタイム <b>GraphDsl</b> をバックポートしました。
</def>
<def title="MSVC 14.52 対応">
<b>Visual Studio 2026 18.12.11</b>（MSVC 14.52、<code>_MSC_VER 1952</code>）および Windows SDK 10.0.26100 で検証済みです。MSVC 14.50 と 14.51 も引き続きサポートされます。
</def>
</deflist>

## 新機能と変更点

### レンダリングとパフォーマンス

- **ビジュアルとホットパスの改善:** シャドウ、レイトレーシング、リフレクション、ボリュメトリックフォグ・クラウド、半透明、GPU カリングを改善し、ホットパスの CPU/GPU オーバーヘッドを削減しました。
- **メモリアロケーション（UE 5.7 バックポート）:** `MallocBinned2`、`MallocBinned3`、`MallocMimalloc`、`MemoryBase`、`UnrealMemory` およびプロキシクラスを更新しました。
- **Single-layer water とボリュメトリクス:** `r.Water.SingleLayer.UnderwaterFogWhenCameraIsAboveWater`、`r.VolumetricFog.LightScatteringSampleJitterMultiplier`、`r.VolumetricFog.UpsampleJitterMultiplier`、`r.VolumetricRenderTarget.UvNoiseSampleAcceptanceWeight`（既定値 `20.0`）を追加。
- **GPU カリングと HZB:** `r.Forward.LightGridHZBCull`、`r.SceneDepthHZBAsyncCompute`（既定値 `0`）、`r.OcclusionQueryDispatchOrder` を追加。
- **性能向上:** 直近リリースと比べて **10%〜22%** のパフォーマンス向上が見込まれます。

### HDR とポストプロセス

新しい HDR モードはすべて **オプトイン** です。既定の UE 4.27 HDR（`r.Vite.HDR.Mode 0`）は変更されず、新しい `r.Vite.HDR.*` コンソール変数は参照されません。[カラーマネジメント](Color-Management.md) およびエンジンリポジトリ内の `Docs/HDR/README.md`・`Docs/Tonemapper/README.md` も参照してください。

- **HDR モード（`r.Vite.HDR.Mode`）:**
  - `0`（**UE4**、既定）&mdash; 従来の UE 4.27 固定 1000/2000 nit ACES 出力変換。
  - `1`（**UE5.8**）&mdash; 任意のディスプレイピーク、ペーパーホワイト（`r.HDR.PaperWhite`、既定値 `203`）、ウィンドウ単位のディスプレイ情報、UE 5.8 LUT ビルダー、Filmic の自動 HDR。
  - `2`（**Vite、SDR 基準**）&mdash; ペーパーホワイトの 40%（`r.Vite.HDR.Knee`）以下は SDR と一致させ、それ以上をディスプレイピークへ滑らかに拡張（`r.Vite.HDR.RollOff`、`r.Vite.HDR.MinHeadroom`、`r.Vite.HDR.SDREOTF`、`r.Vite.HDR.HighlightChroma`、`r.Vite.HDR.ACESMidAnchor`）。
- **プロジェクト設定:** **Project Settings &gt; Engine &gt; Rendering &gt; Postprocessing &gt; HDR Mode**。
- **scRGB 出力:** モード 1 と 2 のエディタウィンドウは事前補正付きの scRGB（Rec.709 リニア、`1.0 = 80 nits`）を使用し、従来の UE 4.27 デコードによる色味を解消します。Vulkan では FP16 バックバッファ使用時にデバイス 5/6 に対して `VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT` を要求します。
- **Uncharted 2 トーンカーブ:** ポストプロセスボリュームの **Film &gt; Method**（`ETonemappingMethod::Uncharted2`）または `r.Tonemapper.Type` で Filmic・Standard ACES と切り替えて使用できます。プリセット（`r.Tonemapper.Uncharted2.Preset`）やピーク/ペーパーホワイト調整、ES3.1 モバイル SDR に対応し、旧 `VITE_TONEMAPPER_UNCHARTED2` スイッチは廃止されました。
- **ローカルエクスポージャーと自動露出:** `r.LocalExposure.ExposureFusion.NumLevels`、`r.LocalExposure.ExposureFusion.TargetLuminance`、`r.Bloom.ApplyLocalExposure`、`r.AutoExposure.IgnoreMaterials.*`、および `r.HDR.Aces.Version`（`1` = ACES 1.3、`2` = ACES 2.0）を追加。

### シェーダーコンパイル

- **STB プリプロセッサ:** `ShaderPreprocessor` に `stb_preprocess` を統合し、スレッドローカルバッファ（`r.ShaderCompiler.ThreadLocalPreprocessBuffer`）と生成ソースキャッシュ（`r.ShaderPreprocessor.GeneratedSourceCacheMaxEntries`）を追加。
- **シェーダー単位の DDC キャッシュ:** `r.ShaderCompiler.JobCacheDDC`（既定値 `1`）で個別シェーダージョブ出力を DDC にキャッシュし、シェーダーマップがミスした際の全再コンパイルを回避します。`-noshaderddc` で無効化できます。
- **ワーカーとマネージャの改善:** バックグラウンドでハッシュ計算と DDC 検索を行う `r.ShaderCompiler.AsyncSubmitJobs`（既定値 `1`）、`r.ShaderCompiler.IdlePollInterval`（既定値 `0.005` 秒）、`r.ShaderCompiler.TooLongIOThreshold` を追加。
- **決定論的な D3D シェーダーコード:** リソースカウントのパディングバイトをゼロクリアして再現性を確保。

### エディタと Slate

- **UE5 Flat UI テーマ:** Content Browser、Details、Outliner、ドッキングタブ、ツールバー、アセットエディタ全般にフラットな UI を導入。`UFlatUISettings`（**Editor Preferences &gt; General &gt; Flat UI**）から明るさ（`Dark`、`Darker`、`Darkest`）、色温度、アクセントカラー、ヘッダー・ボタン・アイコンスタイル、および `Engine/Content/Editor/Slate/FlatUI/Fonts` 同梱の 10 フォントを設定できます。
- **Slate SVG の置き換え:** 9 月の PR #173 による Slate SVG バックポートを 11 月版 SVG 実装で置き換えました。
- **検索可能なコンテキストメニュー:** ネストされた結果を含む検索フィルタリングを Slate メニューに追加しました。

### エディタ自動化

- **UE 5.9 MCP サーバー:** `Engine/Plugins/Experimental/ModelContextProtocol`（`EnabledByDefault: false`、`AllToolsets` から自動有効化）。`http://localhost:8000/mcp`（`ServerPortNumber = 8000`、`ServerUrlPath = "/mcp"`）で待機し、既定では `bAutoStartServer = false`、`bEnableToolSearch = true` です。
- **エディタツールセット:** `ToolsetRegistry` と `Engine/Plugins/Experimental/Toolsets/` 配下の 30 以上のプラグイン（`EditorToolset`、`BlueprintToolsets`、`MaterialGraphToolset`、`LandscapeToolset`、`NiagaraToolsets`、`SequencerToolset`、`GASToolsets`、`PlayInEditorToolset`、`ViewportToolset`、`SlateInspectorToolset`、`PerfToolset`、`PhysicsToolsets` など）。各ツールセットにエージェント向け `Skills/` ドキュメントが付属し、`AllToolsets` で集約されます。
- **Graph DSL:** `Engine/Plugins/Experimental/GraphDsl`（`EditorOnly: true`、`EnabledByDefault: false`）は Unreal のグラフアセットを作成・編集するための S 式言語ランタイムです。

### ツールチェーンとプラットフォーム

- **MSVC 14.52:** Visual Studio 2026（`18.12.11`、`_MSC_VER 1952`）と Windows SDK 10.0.26100 を推奨ツールチェーンとして検証済み。MSVC 14.50 と 14.51 も引き続きサポートされます。
- **iOS:** UIScene ベースのアプリライフサイクル（Apple TN3187）と iPhone Duo マルチスクリーン/Split View 対応をバックポート（シーンライフサイクルビルドのみ）。

### リリース修正

- マテリアルキャストの誤りやバックポート由来の回帰（分割画面の分離半透明、スカイ放射照度バッファ初期化）を修正。
- 欠落していた水中クラウド深度サンプラーのバインドを修正。
- 非同期ジョブ後の PhysX クッカー解放を修正（`FPhysXCookHelper::CreatePhysicsMeshesAsync_Concurrent` が非ゲームスレッドで `PhysXCookingModule->Terminate()` を呼び出し、安全にシャットダウン）。
- 有効扱いのまま解放されたカスタムデプスに対するレンダースレッドのアサートを修正し、Niagara スクリプトファクトリが常に表示名を返すように改善。

## リリース後の保守

`ueVite26-NovemberMajor-release` ブランチには 2026 年 12 月 15 日まで以下の修正が追加されました。

| 日付 | 変更内容 |
|---|---|
| 12 月 1 日 | MSVC 14.52 / VS 18.12.11 検証、Control Rig スケルトンクラッシュ修正、モバイル自動露出クラッシュ修正、ファクトリ修正、Flat UI ウィンドウスタイルの保持 |
| 12 月 6 日 | D3D12 レジデンシーマネージャの書き直し、リニアクエリヒープチャンクの固定アドレス維持 |
| 12 月 7 日 | Flat UI 検索ボックスと一致ハイライトの修正 |
| 12 月 15 日 | `Ctrl+Space` で Content Drawer が開かずアクタがスナップされる問題を修正、欠損テンプレートアートの白枠表示を抑制、タイトルバーの小アイコンを中央配置 |

## アップグレード時の注意点

- **ツールチェーン:** Visual Studio 2026（MSVC 14.52、または 14.50/14.51）と Windows SDK 10.0.26100 を使用し、`ViteSetup.bat` とプロジェクトファイル再生成を実行してください。[ツールチェーン要件](Toolchain-Requirements.md) を参照してください。
- **HDR はオプトイン:** 既存プロジェクトは `1` または `2` を選ぶまで `r.Vite.HDR.Mode 0`（従来の UE 4.27 HDR）のままです。更新後に LUT グローバルシェーダー（`FLUTBlenderPS`、`FLUTBlenderCS`）のみ一度再コンパイルされます。
- **Uncharted 2:** `VITE_TONEMAPPER_UNCHARTED2` のカスタムビルド指定がある場合は削除してください。
- **MCP / GraphDsl:** `ModelContextProtocol` と `GraphDsl` 単体は既定で無効ですが、`AllToolsets` は `EnabledByDefault: true` です。不要な場合はプロジェクトのプラグイン一覧を確認してください。

<!-- BEGIN GENERATED COMMIT RECORD -->

## 全コミット履歴 {id="commit-history"}

ブランチ: [`ueVite26-NovemberMajor-release`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/tree/ueVite26-NovemberMajor-release)

### 領域別のコミット数

| 領域 | コミット数 |
|---|---:|
| その他 | 6 |
| レンダリング | 4 |
| ツールチェーンとプラットフォーム | 4 |
| エディタとワークフロー | 2 |

### 公開リリースブランチ — 16 件 {collapsible="true" default-state="collapsed"}

16 件のコミット（マージコミット 1 件は表から除外）。

| 日付 | コミット | 作成者 | 変更内容 |
|---|---|---|---|
| 2026-12-15 | [`d39086ca17`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/d39086ca172daf35f1626e21e23c031434718736) | Carlo V. | Center the small app icon in window title bars |
| 2026-12-15 | [`59740b7581`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/59740b7581c83cd0d999171e8168196c0dee9881) | Carlo V. | Don't draw white boxes for missing template category art |
| 2026-12-15 | [`daf0e6c6c4`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/daf0e6c6c419f8b2c39b232e8b1c0ce7e99b8521) | Carlo V. | Fix Ctrl+Space snapping actors instead of opening the content drawer |
| 2026-12-07 | [`653777c821`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/653777c821e3c18518688a4a1cee4db12b561704) | nikol | Preserve the Flat UI window style in place |
| 2026-12-07 | [`1162020341`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/116202034151b080ed4b70532ca42e967bf0c23d) | Carlo V. | Fix flat UI search boxes and match highlighting |
| 2026-12-06 | [`d248f650ea`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/d248f650ea77ccddbf3e3999cf5a0503d5e7bda5) | Carlo V. | D3D12: keep linear query heap chunks at fixed addresses |
| 2026-12-06 | [`b527f1a32b`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/b527f1a32b8770a4f9f78cf1ca7746a64e52d798) | Carlo V. | D3D12 residency manager: rewrite from Syn's fork with fixes |
| 2026-12-01 | [`77b85ccffe`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/77b85ccffe470b92afd05db228d7f551491b3564) | RedPixel | Fix wonky factories |
| 2026-12-01 | [`fc3b3ee175`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/fc3b3ee175c00e7e22c97c7529613e1694a511b8) | Michael Taulli | Fix the mobile auto-exposure crash |
| 2026-12-01 | [`c94f9cfa10`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/c94f9cfa103ca8e4a6a916a54e0f5612f198e8c1) | RedPixel | Fix the Control Rig skeleton crash |
| 2026-12-01 | [`533fbf5b67`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/533fbf5b671c961886aaf7c62a9ddd548e66f929) | RedPixel | UE-VITE NOV compiling on VS 18.12.11(\_MSC\_VER 1952) and Windows SDK (10.0.26100) for Windows 11 |
| 2026-11-30 | [`66d9bc2a21`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/66d9bc2a216c30509861ab997ccd644ae6c9aa09) | stephane jacoby | \[iOS\] iPhone Duo support (backport of //UE5/Main CL 61036592, UE-399786): follow the window scene between the outer and inner screens, through Split View and rotation. Scene-lifecycle builds only. |
| 2026-11-30 | [`0f3436b81f`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/0f3436b81f87a318d2bcde12743fa923fb1857f6) | stephane jacoby | Backport UIScene-based lifecycle (Apple TN3187) for iOS from //UE5/Main. |
| 2026-11-30 | [`a788e4d9b3`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/a788e4d9b38c084f41e8290fed1fad020a9ad1f5) | RedPixel | ueVite26 November Major release: squash of ueVite26-NovemberMajor-staging-public-5-bugfixing |
| 2026-11-21 | [`539a1c51bb`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/539a1c51bbcc267cfe262bba5e33072a506c435f) | RedPixel | ueVite26 November Major staging: shader compiler upgrade and fixes |
| 2026-11-18 | [`f07e7b9c03`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/commit/f07e7b9c038f87b8033481662cbea81531d53ba9) | RedPixel | ueVite26 November Major staging |

<!-- END GENERATED COMMIT RECORD -->

## 関連項目

- [全リリースノート](Release-Notes.md)
- [ueVite26 September Major](ueVite26-SeptemberMajor.md)
- [カラーマネジメント](Color-Management.md)
- [シェーダーコンパイルと PSO](Shader-Compilation-And-PSO.md)
- [ツールチェーン要件](Toolchain-Requirements.md)
