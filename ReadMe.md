# Luma — Persona 5 Royal frame generation

Standalone, P5R-only build containing **Luma + OptiScaler**. It includes Luma's shared Core and
P5R addon project, with all other game projects removed, plus vendored OptiScaler source under
`Source/External/OptiScaler`. GitHub Actions builds both and packages them into a single ZIP.

Luma is the GUI/control surface. OptiScaler is the backend that performs frame generation, SR
model replacement and Reflex/Anti-Lag 2/XeLL latency handling. The addon supplies P5R's existing
SR resources (scene colour, depth, decoded motion vectors) through NGX parameters, including the
HUDless `merged_texture`; HUD/UI shader paths are untouched.

OptiScaler is GPL-3.0. Its upstream source, license and provenance are included in
`Source/External/OptiScaler`.

## Known issues

- **HDR on Linux/Proton:** see [Luma HDR10+ queries](#known-linuxproton-limitation-luma-hdr10-queries) below.
- **Upscaling on Linux/Proton:** Luma sizes the FidelityFX scratch buffer for the full FSR3 context,
  refuses to dispatch without a valid context, and logs failures in `ReShade.log`. OptiScaler now
  reports an upscaler failure back to Luma instead of returning success with an unwritten output, so
  a failed SR pass falls back to the original scene instead of leaving a frozen/black 3D frame. Luma
  also performs a one-time readback of the first SR output to catch backends that still report
  success without writing it. If
  FSR3 context creation fails, install the Visual C++ 2015-2022 and `msvcrt40` runtimes in the active
  Proton prefix and restart. DLSS or XeSS through OptiScaler remain available if FSR3 still does not
  work on a given Proton version.

## Build on Windows

Requirements:

- Windows 11 (Windows 10 likely works)
- Visual Studio 2022 or 2026 with the C++ desktop workload
- Windows 11 SDK (`10.0.26100.0` recommended)

Open `Luma.sln`, select an `x64` configuration, and build. The project uses the v143 toolset with VS2022 and automatically switches to v145 under VS2026.

Equivalent command line:

```bat
msbuild Source\External\OptiScaler\OptiScaler.sln /m /p:Configuration=Release /p:Platform=x64
msbuild Luma.sln /m /p:Configuration=Development-Release /p:Platform=x64
```

Packaging (after both builds):

```bat
pwsh -ExecutionPolicy Bypass -File Scripts/package.ps1 -Project "Persona 5 Royal" -Config "Development-Release" -Platform x64 -OptiScalerDir "Source\External\OptiScaler\x64\Release\a"
```

The ZIP then contains OptiScaler as `dxgi.dll`, ReShade as `ReShade64.dll`, the Luma addon, shaders and runtime DLLs. GitHub Actions builds and packages all of this on Windows for `Development-Release`, `Test-Release`, and `Publishing-Release`.

## Frame rate unlocker (recommended)

Frame generation is most useful when P5R is not limited by its default 120 FPS cap, so using a
frame rate unlocker is recommended. This fork is intended to be used with
[p5rpc.fpsUnlocker](https://github.com/Internetperson-dev/p5rpc.fpsUnlocker). Without an unlocker,
the game's default cap still limits the base frame rate before frame generation is applied.

## OptiScaler setup

See [`Source/Games/Persona 5 Royal/OPTISCALER_FG.md`](Source/Games/Persona%205%20Royal/OPTISCALER_FG.md).

Extract the release ZIP into the P5R game folder. Do **not** install a separate OptiScaler build:
the package already contains OptiScaler as `dxgi.dll` and ReShade as `ReShade64.dll`.

Luma's **Settings** tab is now the only control surface. Its **OptiScaler integration** section
exposes:

- Mode: Off / Upscaling only / Frame generation only / Upscaling + frame generation
- FG backend: FSR FG only (DLSS FG needs Streamline and is not supported on RTX 20/30; XeSS is upscaling only)
- Upscaler model (Luma -> OptiScaler): DLSS / FSR / XeSS
- Low latency: Off / Auto / Reflex / Anti-Lag 2 / XeLL

Choose the upscaler in Luma. Do not select one in the game's graphics settings or in OptiScaler's
menu; OptiScaler only reports what Luma selected. Luma automatically selects the DLSS SR dispatch
that OptiScaler intercepts, so the separate Luma **Upscaler status (managed by Luma)** menu is
read-only and does not need to be touched. Choices are saved in `ReShade.ini` and written to
`OptiScaler.ini` automatically. Luma prompts to restart the game when any of these options change;
choosing **Yes** closes the game immediately, while **No** keeps the saved settings for the next
launch. The DX11/DX12 compatibility flags below are shipped defaults; Luma no longer rewrites them
on every launch, so changes made in OptiScaler's own menu are preserved. The equivalent manual
`OptiScaler.ini` settings are:

```ini
[Plugins]
LoadReShade=true

[Inputs]
EnableDlssInputs=true

[Upscalers]
Dx11Upscaler=dlss

[Hotfix]
CreateD3D12DeviceForLuma=true

[Dx11withDx12]
DontUseNTShared=true

[FrameGen]
Enabled=true
FGInput=Upscaler
FGOutput=FSRFG
DisableHudless=false

[fakenvapi]
UseFakenvapi=true
LowLatencyInput=1
LowLatencyOutput=1
ForceReflex=0
```

## HDR is opt-in

Luma's HDR integration is now a user toggle in the Display settings and is **off by default**.
With it off (including at startup), Luma does not initialize its own NVAPI display helpers, does
not query Windows advanced-color display state, does not engage HDR10+ GAMING, and reports an SDR
display to the rest of the mod. Upscaling, frame generation and SDR gameplay are unchanged.

This toggle only controls Luma's HDR integration. It does not disable Proton's NVAPI or DLSS.

## Known Linux/Proton limitation: Luma HDR10+ queries

Luma's HDR10+ display queries are skipped under Wine/Proton even when the HDR toggle is enabled.
Wine does not implement `DISPLAYCONFIG_DEVICE_INFO_GET_ADVANCED_COLOR_INFO_2` (packet type 15), and
Luma's HDR10+ peak-brightness / output-mode calls through NVAPI can crash with dxvk-nvapi.

This does **not** mean all HDR on Linux is broken. Proton/DXVK can still present HDR through DXGI,
and games that only use swapchain HDR color spaces may work. The problem is specific to Luma's
Windows advanced-color and NVAPI HDR10+ display-control path, especially with P5R's swapchain
behavior.

When HDR integration is enabled, Luma detects Wine/Proton at runtime, logs a one-time warning, and
skips those Luma HDR10+/advanced-color display queries. It falls back to swapchain display-state
detection where available. This does **not** disable NVAPI globally, so DLSS remains available;
`PROTON_DISABLE_NVAPI=1` is not the fix for this crash. Luma's native HDR10+ toggling and peak-
brightness detection remain unsupported on Linux until Wine/Proton implement the required display
APIs.
