# ueVite26 November Major

<tldr>
<p>
November delivers a <b>10&ndash;22% performance uplift</b> over the September Major alongside opt-in
<b>UE5.8 and Vite HDR modes</b>, an <b>Uncharted 2 tone curve</b>, the <b>STB shader preprocessor</b> with
per-shader DDC caching, the <b>UE5 Flat UI</b> editor theme, searchable Slate context menus, a backported
<b>UE 5.9 MCP server</b> with editor toolsets and <b>Graph DSL</b>, and <b>MSVC 14.52</b> support.
</p>
<p>
Branch <code>ueVite26-NovemberMajor-release</code> &middot; builds on
<a href="ueVite26-SeptemberMajor.md">ueVite26 September Major</a>.
</p>
</tldr>

| Status | Development window | Builds on | Commits |
|---|---|---|---:|
| Major | Oct &ndash; Nov 2026, maintained to 15 December 2026 | [ueVite26 September Major](ueVite26-SeptemberMajor.md) | 16 |

## Highlights

<deflist>
<def title="Rendering and performance (10&ndash;22% uplift)">
Visual improvements across shadows, ray tracing, reflections, volumetric fog and clouds, translucency,
and GPU culling, paired with CPU and GPU overhead reductions in several hot paths and updated memory
allocators backported from UE 5.7 (<code>MallocBinned2</code>, <code>MallocBinned3</code>, and
<code>MallocMimalloc</code>). Expected performance uplift is <b>10% to 22%</b> compared to the previous
release.
</def>
<def title="HDR and post-processing">
Opt-in <b>UE5.8</b> (<code>r.Vite.HDR.Mode 1</code>) and <b>Vite (SDR-anchored)</b>
(<code>r.Vite.HDR.Mode 2</code>) HDR modes sit alongside the unchanged UE4 default (<code>0</code>).
Adds scRGB output with pre-compensation, working color space settings, expanded local exposure controls,
and an <b>Uncharted 2</b> tone curve alongside Filmic and Standard ACES.
</def>
<def title="Shader compilation">
Replaces the legacy preprocessor with the <b>STB preprocessor</b> (<code>stb_preprocess</code>), adds
per-shader Derived Data Cache (DDC) lookups via <code>r.ShaderCompiler.JobCacheDDC</code>, async job
submission (<code>r.ShaderCompiler.AsyncSubmitJobs</code>), worker polling improvements, and
deterministic D3D shader bytecode.
</def>
<def title="UE5 Flat UI and Slate menus">
Adds the <b>UE5 Flat UI</b> editor theme across the Content Browser, Details, Outliner, and asset
editors, configured under <b>Editor Preferences &gt; General &gt; Flat UI</b> (with 10 bundled fonts).
Slate gains searchable context menus with nested results.
</def>
<def title="Editor automation (UE 5.9 MCP, Toolsets and Graph DSL)">
Backports the UE 5.9 <b>Model Context Protocol (MCP)</b> server
(<code>Engine/Plugins/Experimental/ModelContextProtocol</code>), the <code>ToolsetRegistry</code>,
30+ editor toolsets (aggregated by <code>AllToolsets</code>), and the <b>GraphDsl</b> S-expression
runtime for authoring and editing graph assets.
</def>
<def title="MSVC 14.52 support">
Validated on <b>Visual Studio 2026 18.12.11</b> (MSVC 14.52, <code>_MSC_VER 1952</code>) with Windows SDK
10.0.26100. MSVC 14.50 and 14.51 remain supported.
</def>
</deflist>

## What's new

### Rendering and performance

- **Visual and hot-path improvements:** updates across shadows, ray tracing, reflections, volumetric fog
  and clouds, translucency, and GPU culling, plus CPU and GPU overhead reductions in renderer hot paths.
- **Memory allocation (UE 5.7 backport):** updates to `MallocBinned2`, `MallocBinned3`,
  `MallocMimalloc`, `MemoryBase`, `UnrealMemory`, and allocator proxy classes.
- **Single-layer water and volumetrics:** adds `r.Water.SingleLayer.UnderwaterFogWhenCameraIsAboveWater`,
  `r.VolumetricFog.LightScatteringSampleJitterMultiplier`, `r.VolumetricFog.UpsampleJitterMultiplier`,
  and `r.VolumetricRenderTarget.UvNoiseSampleAcceptanceWeight` (default `20.0`).
- **GPU culling and HZB:** adds `r.Forward.LightGridHZBCull`, `r.SceneDepthHZBAsyncCompute` (default `0`),
  and `r.OcclusionQueryDispatchOrder`.
- **Expected uplift:** **10% to 22%** performance improvement compared to the previous release.

### HDR and post-processing

All new HDR modes are **opt-in**. Stock UE 4.27 HDR (`r.Vite.HDR.Mode 0`) remains the default and reads
none of the new `r.Vite.HDR.*` console variables. See [Colour Management](Color-Management.md) and
`Docs/HDR/README.md` / `Docs/Tonemapper/README.md` in the engine repository.

- **HDR modes (`r.Vite.HDR.Mode`):**
  - `0` (**UE4**, default) &mdash; stock UE 4.27 fixed 1000/2000 nit ACES output transforms.
  - `1` (**UE5.8**) &mdash; arbitrary display peak, paper white (`r.HDR.PaperWhite`, default `203`),
    per-window display info, UE 5.8 LUT builder, and automatic HDR for Filmic.
  - `2` (**Vite, SDR-anchored**) &mdash; matches SDR unchanged up to 40% of paper white
    (`r.Vite.HDR.Knee`), then extends smoothly to the display peak (`r.Vite.HDR.RollOff`,
    `r.Vite.HDR.MinHeadroom`, `r.Vite.HDR.SDREOTF`, `r.Vite.HDR.HighlightChroma`,
    `r.Vite.HDR.ACESMidAnchor`).
- **Project setting:** **Project Settings &gt; Engine &gt; Rendering &gt; Postprocessing &gt; HDR Mode**.
- **scRGB output:** editor windows use scRGB (Rec.709 linear, `1.0 = 80 nits`) in modes 1 and 2 with
  LUT pre-compensation to eliminate the stock UE 4.27 decode tint. Vulkan requests
  `VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT` for devices 5 and 6 when an FP16 back buffer is used.
- **Uncharted 2 tone curve:** selectable alongside Filmic and Standard ACES via the post-process volume
  **Film &gt; Method** (`ETonemappingMethod::Uncharted2`) or `r.Tonemapper.Type`. Includes presets
  (`r.Tonemapper.Uncharted2.Preset`), paper white/peak/mid-grey controls, and ES3.1 mobile SDR support.
  The old `VITE_TONEMAPPER_UNCHARTED2` compile switch is removed (zero cost when unselected).
- **Local exposure and auto-exposure:** adds `r.LocalExposure.ExposureFusion.NumLevels`,
  `r.LocalExposure.ExposureFusion.TargetLuminance`, `r.Bloom.ApplyLocalExposure`, and
  `r.AutoExposure.IgnoreMaterials.*` controls, plus `r.HDR.Aces.Version` (`1` = ACES 1.3, `2` = ACES 2.0).

### Shader compilation

- **STB preprocessor:** integrates `stb_preprocess` in `ShaderPreprocessor` with thread-local buffer
  support (`r.ShaderCompiler.ThreadLocalPreprocessBuffer`) and a generated-source cache
  (`r.ShaderPreprocessor.GeneratedSourceCacheMaxEntries`).
- **Per-shader DDC caching:** `r.ShaderCompiler.JobCacheDDC` (default `1`) caches individual shader job
  outputs in the DDC keyed on the job input hash, avoiding full recompiles when a shader map misses the
  DDC. Disabled by `-noshaderddc`.
- **Worker and manager improvements:** adds `r.ShaderCompiler.AsyncSubmitJobs` (default `1`) to run job
  hashing and DDC lookups on a background task, `r.ShaderCompiler.IdlePollInterval` (default `0.005` s),
  and `r.ShaderCompiler.TooLongIOThreshold`.
- **Deterministic D3D shader code:** zeroes the resource-counts padding byte for reproducible shader
  bytecode.

### Editor and Slate

- **UE5 Flat UI theme:** modern flat editor styling across the Content Browser, Details panel, Outliner,
  docking tabs, toolbars, and asset editors. Configured in `UFlatUISettings`
  (**Editor Preferences &gt; General &gt; Flat UI**), offering background lightness (`Dark`, `Darker`,
  `Darkest`), temperature, primary accent color, header/button/icon styles, and 10 bundled fonts under
  `Engine/Content/Editor/Slate/FlatUI/Fonts`.
- **Slate SVG replacement:** the November SVG implementation replaces the September PR #173 Slate SVG
  backport.
- **Searchable context menus:** Slate menus gain search filtering with nested results across the editor.

### Editor automation

- **UE 5.9 MCP server:** backported under `Engine/Plugins/Experimental/ModelContextProtocol`
  (`EnabledByDefault: false`, automatically pulled in by `AllToolsets`). Serves HTTP/MCP on
  `http://localhost:8000/mcp` (`ServerPortNumber = 8000`, `ServerUrlPath = "/mcp"`), with
  `bAutoStartServer = false` by default and on-demand tool discovery enabled (`bEnableToolSearch = true`).
- **Editor toolsets:** `ToolsetRegistry` plus 30+ toolset plugins under
  `Engine/Plugins/Experimental/Toolsets/` (including `EditorToolset`, `BlueprintToolsets`,
  `MaterialGraphToolset`, `LandscapeToolset`, `NiagaraToolsets`, `SequencerToolset`, `GASToolsets`,
  `PlayInEditorToolset`, `ViewportToolset`, `SlateInspectorToolset`, `PerfToolset`, `PhysicsToolsets`,
  and more), bundled with agent `Skills/` markdown references and aggregated by `AllToolsets`.
- **Graph DSL:** `Engine/Plugins/Experimental/GraphDsl` (`EditorOnly: true`, `EnabledByDefault: false`)
  provides an S-expression language runtime for authoring and editing Unreal graph assets.

### Toolchain and platforms

- **MSVC 14.52:** preferred Visual Studio 2026 toolchain (`18.12.11`, `_MSC_VER 1952`) with Windows SDK
  10.0.26100. MSVC 14.50 and 14.51 remain supported.
- **iOS:** backports the UIScene-based app lifecycle (Apple TN3187) and iPhone Duo multi-screen/Split
  View support (scene-lifecycle builds only).

### Release fixes

- Corrected material casts and related backport regressions (including split-screen separate translucency
  and sky irradiance buffer initialization).
- Bound the missing underwater cloud depth sampler.
- Released PhysX cookers after async jobs (`FPhysXCookHelper::CreatePhysicsMeshesAsync_Concurrent` now
  calls `PhysXCookingModule->Terminate()` on non-game threads for clean shutdown).
- Fixed a render-thread assert when custom depth was released while still marked valid, and ensured
  Niagara script factories always provide a display name.

## Maintenance after release

The `ueVite26-NovemberMajor-release` branch received follow-up fixes through 15 December 2026:

| Date | Change |
|---|---|
| 1 December | MSVC 14.52 / VS 18.12.11 validation; Control Rig skeleton crash fix; mobile auto-exposure crash fix; factory fixes; preserve Flat UI window style in place |
| 6 December | D3D12 residency manager rewrite; keep D3D12 linear query heap chunks at fixed addresses |
| 7 December | Fix Flat UI search boxes and match highlighting |
| 15 December | Fix `Ctrl+Space` snapping actors instead of opening the Content Drawer; hide white boxes for missing template category art; center small app icon in window title bars |

## Upgrade notes

- **Toolchain:** update to Visual Studio 2026 with MSVC 14.52 (or keep 14.50/14.51) and Windows SDK
  10.0.26100. Run `ViteSetup.bat` and regenerate project files. See
  [Toolchain Requirements](Toolchain-Requirements.md).
- **HDR is opt-in:** existing projects stay on `r.Vite.HDR.Mode 0` (stock UE 4.27 HDR) until you select
  mode `1` or `2`. Only the LUT global shaders (`FLUTBlenderPS`, `FLUTBlenderCS`) recompile once after
  updating.
- **Uncharted 2:** remove any custom `VITE_TONEMAPPER_UNCHARTED2` build override; the compile switch is
  no longer needed.
- **MCP / GraphDsl:** `ModelContextProtocol` and `GraphDsl` are experimental and disabled individually
  by default; `AllToolsets` has `EnabledByDefault: true`. Review your project's plugin list if you do not
  want editor automation endpoints active.

<!-- BEGIN GENERATED COMMIT RECORD -->

## Full commit history {id="commit-history"}

Branch: [`ueVite26-NovemberMajor-release`](https://github.com/GapingPixel/UnrealEngineVite-PhysX/tree/ueVite26-NovemberMajor-release)

### Commits by area

| Area | Commits |
|---|---:|
| Other | 6 |
| Rendering | 4 |
| Toolchain and platforms | 4 |
| Editor and workflow | 2 |

### Public release branch — 16 commits {collapsible="true" default-state="collapsed"}

16 commits (1 merge commits omitted from the table).

| Date | Commit | Author | Change |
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

## See also

- [All release notes](Release-Notes.md)
- [ueVite26 September Major](ueVite26-SeptemberMajor.md)
- [Colour Management](Color-Management.md)
- [Shader Compilation and PSO](Shader-Compilation-And-PSO.md)
- [Toolchain Requirements](Toolchain-Requirements.md)
