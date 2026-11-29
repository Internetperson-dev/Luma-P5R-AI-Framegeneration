# Persona 5 Royal — OptiScaler frame generation

The P5R mod now publishes its existing HUDless scene colour to OptiScaler through the NGX
parameter keys `Opti.Hudless` / `Opti.Hudless.Flip`. No HUD or UI shader path is changed:
the resource is `merged_texture`, which contains the resolved scene after the alpha merge and
before UI drawing. OptiScaler copies it at Present, after post-processing has filled it.

`CHECK_GRAPHICS_API_COMPATIBILITY` is enabled because OptiScaler's frame generation wraps the
DX11 swapchain in a DX11-on-DX12 swapchain. The core then ignores foreign D3D12 devices/command
lists instead of asserting.

OptiScaler source is vendored under `Source/External/OptiScaler`. Windows CI builds it alongside
Luma and puts both in the same release ZIP.

## OptiScaler setup

Extract a release ZIP into the P5R folder. The package already contains Luma, OptiScaler as
`dxgi.dll`, and ReShade as `ReShade64.dll`; no separate OptiScaler install is needed. Open Luma's
**Settings** tab and use the **OptiScaler integration** section:

| Luma option | What it controls |
|---|---|
| Mode | `Off`, `Upscaling only`, `Frame generation only`, `Upscaling + frame generation` |
| FG backend | FSR FG only (`[FrameGen] FGOutput=FSRFG`); DLSS FG is not shipped and XeSS is upscaling-only |
| Upscaler model (Luma -> OptiScaler) | The only upscaler selector: the SR model OptiScaler substitutes for Luma's NGX call (`[Upscalers] Dx11Upscaler`) |
| Low latency | `Off`, `Auto`, NVIDIA Reflex, AMD Anti-Lag 2 or Intel XeLL (`[fakenvapi]`) |

Choose the upscaler in Luma's **Upscaler model (Luma -> OptiScaler)** combo. Do not select an
upscaler in the game's graphics settings, and do not change it in OptiScaler's own menu; that menu
only reports the backend Luma selected. Luma writes these choices to `OptiScaler.ini` automatically
and stores them in `ReShade.ini`. Changing any of them prompts you to restart: **Yes** closes the
game immediately, while **No** keeps the saved settings for the next launch. They are applied on
the next game launch. Luma always uses `FGInput=Upscaler`, so the HUDless scene colour supplied
through `Opti.Hudless` is used instead of OptiScaler's automatic HUDFix.

The **Mode** control is the only place you need to change behaviour. Luma automatically selects
the DLSS SR dispatch that OptiScaler intercepts:

- `Off` disables both Luma SR and OptiScaler FG.
- `Upscaling only` enables SR and disables FG.
- `Frame generation only` enables both the SR dispatch and FG; with P5R rendering at output
  resolution this becomes DLAA + FG.
- `Upscaling + frame generation` enables both with normal P5R render scaling.

The **Upscaler model (Luma -> OptiScaler)** option still replaces the visual SR model with FSR or
XeSS while Luma performs the NGX dispatch. The FSR choice writes `Dx11Upscaler=fsr22`, which uses
OptiScaler's native DX11 FSR 2.2 backend instead of the DX11-on-DX12 FFX path that is fragile under
Wine/Proton. XeSS is only an upscaler here: the old **XeSS Frame Generation** option was removed
because that output mode is not reliable in this package. **DLSS Frame Generation** was removed too:
OptiScaler's DLSSG output needs `OptiScaler/streamline/sl.interposer.dll`, which is not included in
this package, and NVIDIA's Streamline runtime does not provide DLSS FG on RTX 20/30 cards anyway.
Saved `XeFG` and `DLSSG` settings are migrated to FSR FG on load. Luma's separate **Upscaler status
(managed by Luma)** combo is read-only in this build; it mirrors the Luma selection so it cannot
disagree with OptiScaler's own menu.

The equivalent manual configuration is:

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

Notes:

- `CreateD3D12DeviceForLuma` and `DontUseNTShared` are shipped as defaults in `OptiScaler.ini`.
  Luma no longer rewrites them on every launch, so changes made in OptiScaler's own menu survive.
- An existing `FGOutput=DLSSG` or saved DLSS-FG choice is rewritten to `FSRFG` on the next launch,
  which removes the "Can't init DLSSG Output / Are you missing the streamline folder?" message.
- On Wine/Proton, `nvapi64.dll` can fail to load while OptiScaler is still in `DllMain`. OptiScaler
  now checks Wine's PCI registry first so an NVIDIA GPU is not mistaken for a non-NVIDIA GPU and
  used to force DLSS off / substitute FSR.
- If OptiScaler reports an upscaler failure, Luma shows the original unscaled scene instead of
  sampling an unwritten texture; this avoids the frozen/black 3D frame seen on some Wine/Proton
  setups. Luma logs a one-time `SR output probe` line in `ReShade.log` with the backend, backend
  result, render/output sizes and whether the backend actually wrote its texture. To capture the
  backend-specific error, add `LogToFile=true` and `LogLevel=1` under `[Log]` in `OptiScaler.ini`
  before launching.
- `Auto` latency selects Reflex on NVIDIA, Anti-Lag 2 on AMD RDNA and XeLL on Intel. Anti-Lag 2
  requires an RDNA GPU; XeLL needs Intel's low-latency runtime. NVIDIA "Boost" behaviour is
  driver-side and follows an enabled Reflex mode.
- P5R's default 120 FPS cap still limits the base frame rate without an external frame-rate
  unlocker. With your uncapper installed, frame generation can add frames above that cap, provided
  the FG backend is stable on your GPU/driver.
- Without OptiScaler, the NGX parameter writes are ignored and behaviour is unchanged.
