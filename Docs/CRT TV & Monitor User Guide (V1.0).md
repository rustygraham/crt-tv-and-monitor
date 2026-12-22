
This guide is for customers using the CRT TV & Monitor pack (`/Game/CRT_TV_Material`) in Unreal Engine 5.8. It focuses on the normal setup path and the controls most users are likely to need. Everything is Blueprint-only, with no C++ or third-party plugins.

Beware: The TV/Monitor material requires Holdout Composite, which renders the screen surface separately from the rest of the scene to prevent motion blur and TSR from smearing the phosphor mask and scanlines. This necessary tweak brings serious limitations: no lighting or reflections on the screen, limited post-processing, higher performance cost, aliasing issues, and project settings tweaks when migrating. See Holdout Composite section for more info.

## Contents

- [Maps and Main Blueprints](#maps-and-main-blueprints)
- [Quick Start](#quick-start)
- [Adding to Your Own Project](#adding-to-your-own-project)
- [Holdout Composite, Glass, and Screen Light](#holdout-composite-glass-and-screen-light)
- [Channels, Inputs, Audio, and OSD](#channels-inputs-audio-and-osd)
- [Remote, Multi-TV, and Blueprint Control](#remote-multi-tv-and-blueprint-control)
- [CRT Materials, Presets, and the CRT Monitor](#crt-materials-presets-and-the-crt-monitor)
- [Included Extras](#included-extras)
- [Viewing Cameras and Experimental `BP_Digicam`](#viewing-cameras-and-experimental-bp_digicam)
- [Troubleshooting](#troubleshooting)

## Maps and Main Blueprints

Maps (`/Game/CRT_TV_Material/Maps/`):

- `L_Overview`: Showcase map covering material tiers, Composite vs. S-Video, Slot vs. Aperture masks, Holdout Composite vs. default rendering, Front Glass, Rect Light, screensavers, the CRT Monitor, and the 3D logo creator.
- `L_CRT_Starter`: Quick-start room with a fixed 4:3 camera and a playable TV + Remote Blueprint.
- `L_CRT_Presets`: A comparison map of CRT material presets based on various types of displays.
- `L_CRT_SecurityCam`: Live 4-camera CCTV example.

Main Blueprints (`/Game/CRT_TV_Material/Blueprints/`):

- `BP_CRT_TVRemoteSetup` (`Blueprints/TV/`): TV and physical remote already connected as one drop-in setup.
- `BP_CRT_TV` (`Blueprints/TV/`): Standalone TV when you do not want a remote or want a custom setup (for example, one remote with multiple TVs, or Blueprint-only control).
- `BP_CRT_RemoteControl` (`Blueprints/RemoteControl/`): Standalone physical remote. Set `TargetTV` to pair it with a specific TV, or leave it empty to auto-pair with the nearest `BP_CRT_TV` at play start.
- Camera Blueprints (`Blueprints/Camera/`): `BP_CRT_ViewCamera_Base`, `BP_HumanEye`, and `BP_Digicam`. `BP_Digicam` is experimental, contains custom HLSL code, and needs an extra `DefaultEngine.ini` setting when migrated (already enabled in this project).

## Quick Start

### Test the TV in `L_CRT_Starter`

Open `L_CRT_Starter` and press Play (PIE). The starter camera uses a 4:3 aspect ratio.

Basic controls: `Enter` (Power), `O` / `L` (Channel Up / Down), `T` (TV/VIDEO Input), `=` / `-` (Volume), `M` (Mute), and `Ctrl+1` through `Ctrl+9` (select TV Control Number). See Remote, Multi-TV, and Blueprint Control section for all keys and command names.

### Fly Around the Showcase Maps

`L_Overview`, `L_CRT_Presets`, and `L_CRT_SecurityCam` use a free-fly camera (`BP_CRT_ShowcaseCameraPawn`):

- `W/A/S/D` or Arrow keys (Gamepad Left Stick): Move
- `E` / `Q` (Gamepad RB / LB): Up / down
- Mouse (Gamepad Right Stick): Look
- `Shift` (Gamepad LT): Fast (2.75x)
- `Ctrl` (Gamepad RT): Slow for close-ups (0.12x; overrides Shift)
- Mouse Wheel: Scale base speed (0.25x to 4.0x)

### Put Your Own Video on Channel 2

Channel 1 defaults to a test pattern texture, and Channels 2 through 10 start empty (None).

1. In the Content Browser, right-click and choose Media -> File Media Source. Open it and set File Path to your video file. Keep project videos inside `Content/Movies/` so Unreal stages them when packaging.
2. In `L_CRT_Starter`, select `CRT TV + Remote` (or select your own placed `BP_CRT_TV` / `BP_CRT_TVRemoteSetup`).
3. In Details, open `CRT | Channels -> Channels -> Index [1]` (Channel 2).
4. Set `SourceType` to `MediaSource` and set the File Media Source dropdown to `MediaSource`.
5. Press Play and press `O` to switch to Channel 2.

### Swap the CRT Preset on a TV

`BP_CRT_TV` and `BP_CRT_TVRemoteSetup` default to `MI_CRT_Ultra_Consumer20_Composite_Default`. To swap to another preset from `/Game/CRT_TV_Material/Materials/`:

- On a standalone `MediaPlate` using `SM_CRT_ScreenMediaPlate`, put the preset in Material Slot 1 and keep `M_BlackUnlit` in Slot 0 (the black border).
- On a placed `BP_CRT_TV` or `BP_CRT_TVRemoteSetup`, select its `Screen` ChildActorComponent (or child `MediaPlate` actor in the Outliner) and change Material Slot 1 on `StaticMeshComponent`. At play start, `BP_CRT_TV` creates its runtime dynamic material from Slot 1. `[VERIFY: Confirm whether editing Screen -> Child Actor Template -> StaticMeshComponent -> Element 1 persists across level save/reload on a placed BP_CRT_TV instance in UE 5.8, or if subclassing/duplicating BP_CRT_TV is required.]`

## Adding to Your Own Project

Either add the pack directly to an existing UE 5.8 project from Fab, or open this project, right-click `/Game/CRT_TV_Material`, and run Asset Actions -> Migrate to your target project's `Content` folder. Assets use normal Unreal references (no hardcoded path strings), so moving or migrating the folder keeps links intact.

### 1. Check Built-In Plugins

Open Edit -> Plugins in your target project and make sure these two built-in Unreal plugins are enabled (both are on by default in UE 5.8, so you only need to re-enable them if your project turned them off):

- `MediaPlate`: Drives the TV screen, video playback, and Holdout Composite. It enables Epic's `CompositeCore` (Beta) plugin automatically, so you do not need a separate Holdout plugin.
- `EnhancedInput`: Used by `BP_CRT_ShowcaseCameraPawn` in the three showcase maps. If you only drop `BP_CRT_TV` and materials into your own levels, your gameplay does not depend on the showcase camera inputs.

### 2. Enable Holdout Composite in `DefaultEngine.ini`

Add these lines to your target project's `Config/DefaultEngine.ini` (or enable the matching options in Project Settings -> Engine -> Rendering), then restart the Editor: `[VERIFY: Confirm exact UE 5.8 Project Settings UI checkbox names for r.Deferred.SupportPrimitiveAlphaHoldout and r.PostProcessing.PropagateAlpha.]`

```ini
[/Script/Engine.RendererSettings]
r.Deferred.SupportPrimitiveAlphaHoldout=True
r.PostProcessing.PropagateAlpha=True
```

Only add the block below if you plan to use the experimental `BP_Digicam` overlay over Holdout Composite screens (copies the backbuffer every frame; requires an Editor restart):

```ini
[ConsoleVariables]
Slate.CopyBackbufferToSlatePostRenderTargets=1
```

### 3. Things to Know When Migrating

- `NearClipPlane=0.001`: This project uses a tiny near clip plane only for millimeter-range macro shots of the phosphors. Do not copy `NearClipPlane=0.001` into a normal game project. For close-ups, set `CustomNearClippingPlane` on an individual CineCamera instead (for example, `0.05` on `BP_CRT_ShowcaseCameraPawn`).
- Keyboard conflicts: `BP_CRT_RemoteControl` binds directly to Player 0 keys (`Enter`, `O`, `L`, `T`, `=`, `-`, `M`, `Ctrl+1..9`, arrows, `Space`, `Backspace`, `Tab`, `I`, `G`, `R`). If those conflict with your game controls, skip placing a physical remote and drive `BP_CRT_TV` through Blueprints (`BFL_CRT_TVControl`), or edit the key events in `BP_CRT_RemoteControl`.
- Lumen: The included maps use Lumen GI and reflections. If your project disables Lumen or uses baked lighting, adjust `ScreenLight` intensity and room lighting accordingly.

## Holdout Composite, Glass, and Screen Light

Standard UE5 mesh rendering runs through TSR and motion blur, which causes artifacts and inconsistent motion blur. Holdout Composite composites the `MediaPlate` screen after TSR and main post-processing so fine phosphor detail stays sharp (compare left vs. right in `L_Overview` Bay 4.0).

Limitations to plan around:

- The screen material is emissive-only. Holdout Composite ignores Roughness, Specular, and Metallic, so reflections cannot be built into the CRT material.
- Room lights will not reflect off or cast shadows onto the screen. The included maps keep ambient lighting low and rely on the TV's Rect Light to light nearby surfaces.
- Normal translucent or Thin Translucent glass placed in front of a Holdout screen turns the screen solid black (see Front Glass below).
- Standard Post Process Volume effects (bloom, vignette, grain, lens effects) do not consistently affect the Holdout screen.
- Because the screen skips TSR, dense phosphor masks can show moire waves at certain distances or lower resolutions.
- Alpha propagation and Holdout compositing add extra GPU cost compared to a regular unlit mesh.

### Front Glass (`SM_CRT_FrontGlass`)

An optional curved front glass mesh (`Meshes/SM_CRT_FrontGlass`) and two materials are compared live in `L_Overview` Bay 5.0:

- `M_CRT_FrontGlass` (`Materials/M_CRT_FrontGlass`): Renders After DOF so it works in front of Holdout Composite screens. It is very basic and not realistic glass.
- `M_CRT_GlassNonHoldout` (`Materials/M_CRT_GlassNonHoldout`): Thin Translucent glass for setups where you turn Holdout Composite off on the screen mesh.

### Screen Rect Light

`BP_CRT_TV` includes a `ScreenLight` (`RectLightComponent`) that automatically mirrors the live picture and Native OSD. Each TV drives its own light texture independently, so multiple TVs in one room will not bleed into each other's lights. You do not need to animate `ScreenLight` intensity when turning the TV on or off; the light fades out on its own as the screen powers down.

## Channels, Inputs, Audio, and OSD

Select `BP_CRT_TV` or `BP_CRT_TVRemoteSetup` and configure these categories in Details.

### Tuner Channels (`CRT | Channels`)

`Channels` is an array of `ST_CRT_ChannelDefinition` entries (10 by default: Channel 1 shows `T_CRT_TestPattern`, Channels 2 to 10 are `None`).

- Array order sets the surfing order for `O` / `L`; `ChannelNumber` is the number displayed on the OSD and sent to `OnChannelChanged`.
- `SourceType` (`None`, `Texture`, `MediaSource`, or `MediaPlaylist`) selects the active slot. There is no fallback to other fields: if you put a video in `MediaSource` while `SourceType` is still `None` or `Texture`, the screen stays blank.
- `Texture` accepts any `Texture2D` or `TextureRenderTarget2D`. `MediaSource` accepts assets like `FileMediaSource` or `ImgMediaSource`.
- `ExternalAudioOverride` plays an optional `SoundBase` instead of the media file's own audio track. `LoopMedia` and `AutoPlayMedia` both default to `True`.

Channel switches briefly blank the picture while the next source loads (3-second timeout if media fails to open). Rapid `O` / `L` presses jump straight to your latest requested channel.

### External Inputs (`CRT | Inputs`)

`ExternalInputs` (`ST_CRT_InputDefinition` array) works like `VIDEO 1` / `AV` inputs on a real TV, separate from tuner channels. It starts with one entry (`InputLabel = "VIDEO 1"`, `SourceType = None`) and uses the same fields as `Channels`, with `InputLabel` replacing `ChannelNumber` (blank labels default to `VIDEO 1`, `VIDEO 2`, and so on).

Pressing `T` (`Source`) cycles through your active tuner channel, then each entry in `ExternalInputs` in order, then back to the remembered tuner channel without firing `OnChannelChanged`. Pressing `O` or `L` while on an input exits input mode and tunes directly to the next or previous tuner channel. Your selected input persists across power cycles.

In V1.0, switching away from a `MediaSource` or `MediaPlaylist` channel or input does not keep that clip playing in the background or save its timestamp; returning to it may restart playback. For feeds that must keep running off-screen, render into a `TextureRenderTarget2D` and assign it as a `Texture` source. I plan to add background playback in a future update.

### Audio (`CRT | Audio`)

- `EnableAudio` (`True`): Master audio enable for the TV.
- `TVVolume` (`1.0`): Normalized volume from `0.0` to `1.0`.
- `VolumeStep` (`0.05`): Volume step per press.
- `StartMuted` (`False`): Starts muted (shows persistent `MUTE` on the OSD).

`BP_CRT_TV` already manages media audio (`TVMediaAudio`) and `ExternalAudioOverride` (`TVExternalAudio`). Leave audio disabled on the nested `MediaPlate` actor.

### Native OSD (`CRT | OSD`)

Toggle `EnableNativeOSD` (`True`) and pick an `OSDProfile` (`PDA_CRT_OSDProfile`) under `/Game/CRT_TV_Material/Blueprints/TV/OSD/`:

- `DA_CRT_OSD_Mid90s`: White 90s OSD with hard black shadow (default).
- `DA_CRT_OSD_Mid90s_Green`: Classic 90s phosphor-green OSD.

The OSD is composited onto the CRT raster so it stays visible during channel blackouts while still going through the CRT scanlines, phosphor mask, power-off collapse, and Rect Light. To change colors, layout, display duration (`3.0`s), volume bar segments (`20`), or `MuteText`, duplicate `DA_CRT_OSD_Mid90s` and assign your copy to `OSDProfile`.

## Remote, Multi-TV, and Blueprint Control

### Keyboard Controls (`BP_CRT_RemoteControl`)

The remote is keyboard-only (clicking buttons with the mouse is not supported).

| Key | Remote Button | Command | Built-In TV Action |
|---|---|---|---|
| `Enter` | `BTN_POWER_MAIN` | `Power` | Toggle TV power (works on or off) |
| `O` | `BTN_PAGE_UP` | `PageUp` | Channel up |
| `L` | `BTN_PAGE_DOWN` | `PageDown` | Channel down |
| `T` | `BTN_TV_VIDEO` | `Source` | Cycle tuner and external inputs |
| `=` / `-` | `BTN_VOLUME_ROCKER` | `VolumeUp` / `VolumeDown` | Adjust volume |
| `M` | `BTN_MUTE` | `Mute` | Toggle mute |
| `Ctrl+1` to `Ctrl+9` | *(Selector)* | *(None)* | Pick target Control Number (1 to 9) |

Extra wired keys: Arrow keys (`NavigateUp/Down/Left/Right`), `Space Bar` (`Select`), `Backspace` (`Back`), `Tab` (`Menu`), `I` (`Info`), `G` (`Guide`), and `R` (`Recall`). These animate the physical button and broadcast `OnButtonPressed` on the remote and `OnRemoteCommand` on the TV, with no built-in TV action so you can hook up your own menus or gameplay logic.

### Multi-TV Setups and Control Numbers

Each `BP_CRT_TV` owns its own runtime materials and render targets, so multiple TVs in the same level run independently with separate channels, inputs, power states, and Rect Lights.

Configure targeting under `CRT | Controls` on each TV:

- `AutoAssignControlNumber` (`True`): Assigns the lowest available positive integer at play start (reserves any manual numbers; no 1 to 9 cap).
- `ControlNumber` (`1`): Used when `AutoAssignControlNumber` is `False`. Set any positive integer (`1`, `27`, `500`, etc.); `0` or negative leaves the TV unassigned. Giving multiple TVs the same positive number creates a Control Group where one command triggers all of them (each TV keeps independent state).
- `EnableKeyboardShortcuts` (`True`): Enables or blocks physical keyboard shortcuts for this TV without blocking Blueprint API calls. `[VERIFY: Confirm BFL_CRT_TVControl.SendCRTCommandToControlNumber still targets TVs with EnableKeyboardShortcuts = False, matching CRT_DECISIONS.md D033 rather than Pass3's summary note.]`

`BP_CRT_RemoteControl.TargetTV` is permanent direct pairing (`BP_CRT_TVRemoteSetup` pairs its child remote to its own TV automatically). Switching targets with `Ctrl+1..9` never overwrites `TargetTV`. If multiple remotes exist in a level, one remote handles keyboard input automatically, with standalone remotes taking priority over remotes inside `BP_CRT_TVRemoteSetup`.

### Blueprint Control and Remote Animation

Use `/Game/CRT_TV_Material/Blueprints/TV/BFL_CRT_TVControl` from any Blueprint, widget, or trigger without placing a physical remote:

- `SendCRTCommandToControlNumber(ControlNumber, Command)`: Sends `Power`, `PageUp`, `PageDown`, `Source`, `VolumeUp`, `VolumeDown`, `Mute`, or a custom command `FName` to all matching TVs. Works for any positive integer and respects the powered-off guard.
- `GetCRTTVsForControlNumber(ControlNumber)`: Returns all matching `BP_CRT_TV` actors.

On a direct `BP_CRT_TV` reference:
- Command entry (obeys powered-off guard): `HandleRemoteCommand(Command)`
- Direct functions (always execute, even when powered off): `ToggleTVPowerWithAudio`, `ChannelUp`, `ChannelDown`, `RequestChannelIndex`, `CycleTVInput`, `RequestInputIndex`, `SetTVVolume`, `AdjustTVVolume`, `SetTVMuted`, `ToggleTVMute` (plus getters for current channel, volume, and mute state)
- Event Dispatchers: `OnRemoteCommand(Command)`, `OnChannelChanged(ChannelNumber)`

On `BP_CRT_RemoteControl`:
- Body press tilt/sink is enabled by default under `CRT | Remote | Body Reaction` (Tick turns off automatically once settled). `ButtonPressedClearanceCm` (default `0.02`) keeps depressed buttons above the housing face.
- For scripted or Sequencer animation, call `SetButtonPressAlpha(Button, PressAlpha)` (`0.0` to `1.0`), `PressButton`, or `ReleaseButton`, or bind `OnButtonPressed(ButtonId)`.

## CRT Materials, Presets, and the CRT Monitor

All main presets live under `/Game/CRT_TV_Material/Materials/` and inherit from `M_CRT_Master`.

### Quality Tiers and Presets

| Tier | Presets | Notes |
|---|---|---|
| `Low/` | `MI_CRT_Low_Consumer20`, `MI_CRT_Low_Bedroom14`, `MI_CRT_Low_Pro_ApertureGrille` | 0 static switches enabled, 64px masks. Cheapest option for distant or background TVs. |
| `Medium/` | `MI_CRT_Medium_Consumer20`, `MI_CRT_Medium_Bedroom14`, `MI_CRT_Medium_Pro_ApertureGrille` | Adds color response, faceplate stripe, and phosphor cross-coupling without signal blur or feedback. |
| `High/` | `MI_CRT_High_Consumer20_Composite`, `MI_CRT_High_Consumer20_SVideo`, `MI_CRT_High_Bedroom14_Composite`, `MI_CRT_High_Pro_ApertureGrille`, `MI_CRT_High_Aged`, `MI_CRT_High_RF_Antenna`, `MI_CRT_High_Vintage_BlackAndWhite`, `MI_CRT_High_WeakRF_1970s` | Full analog signal and optical look (dot crawl, chroma bleed, corner focus, halation, optional RF noise/ghosting/interlace) without temporal feedback. Best default for static/driverless screens. |
| `Ultra/` | `MI_CRT_Ultra_Consumer20_Composite_Default`, `MI_CRT_Ultra_Consumer20_SVideo`, `MI_CRT_Ultra_Pro_ApertureGrille`, `MI_CRT_Ultra_RF_Antenna`, `MI_CRT_Ultra_GreenTextAfterglow` | Adds live phosphor persistence/afterglow and optical feedback driven by `BP_CRT_UltraDriver`. |

Specialty instances for the demo maps live in `Materials/Screensavers/`, `Materials/Security/`, and `Materials/SideBySide/`.

Ultra presets (`Use_FeedbackSource = True`) need an active `BP_CRT_UltraDriver`. `BP_CRT_TV` and `BP_CRT_TVRemoteSetup` wire this automatically. Assigning an `MI_CRT_Ultra_*` preset directly to a plain static mesh or standalone `MediaPlate` without a driver will render black or frozen (base `BP_CRT_UltraDriver` expects Blueprint MID binding via `SetVisibleScreenMID`; use `High/`, `Medium/`, or `Low/` on driverless meshes, or look at `L_CRT_Presets` Bays 4.0 and 9.0 to see how `BP_CRT_GreenTextAfterglow` wires a standalone bay).

`BP_CRT_TV` also runs its built-in `UltraDriver` (60 Hz default) for power collapse and Rect Light sync even if you put a `Low`, `Medium`, or `High` preset in Slot 1. `[VERIFY: Confirm exact High vs. Ultra visual difference when placed on BP_CRT_TV, since BP_CRT_TV's UltraDriver pushes InstanceFeedbackTarget to IncomingFeed.]` For walls of distant background TVs that do not need channels or remotes, static `SM_CRT_TV` + `MediaPlate` setups (like `L_Overview`) are much cheaper than placing dozens of `BP_CRT_TV` actors.

### Tuning `M_CRT_Master`

Duplicate a preset close to what you want rather than editing the shipped instances. Every parameter in `M_CRT_Master` has a tooltip inside Unreal; the main ones to start with are:

- `CRTMaskTexture` and `MaskScale`: Swap between `T_CRTMask_Slot_512` (consumer TV), `T_CRTMask_ApertureGrille_512` (pro/Trinitron), `T_CRTMask_Shadow_2048` (delta-dot shadow mask), and `T_CRT_P39_Coating` (monochrome). Slot masks have 2 RGB triads per tile (`MaskScale = 340` = 680 triads for a 20" TV, `230` = 460 triads for a 14" bedroom TV; shadow masks use ~`75`).
- `ScanlineStrength`, `ScanlineDensity`, `ScanlineBeamSharpness`, `BeamBrightnessResponse`: Scanline darkness, spacing, sharpness, and bright-line width.
- `SourceResolution`: Match `R, G` to your input resolution (default `640, 480`) so blur and edge artifacts scale properly.
- `EmissiveBoost`, `CRTBlackLevel`, `CRTContrast`, `CRTGamma`, `CRTSaturation`, `ColorTempPreset`, `CRTColorTint`: Brightness and color tuning.
- `Feature Switches` (`Use_*`, `UseCrossCoupling`, `UseSignalPath`): Turn major stages on or off (dot crawl, RF noise, multipath ghosting via `UseSignalPath`, interlace, halation, corner focus, overscan). Changing any static switch recompiles the shader.

Do not hand-edit `PowerLevel`, `ProgramVideoGate`, `OSDTexture`, `UltraFeedbackTexture`, or (on Blueprint TVs) `IncomingFeed`; `BP_CRT_TV` overwrites them at runtime.

### Tuning `BP_CRT_UltraDriver`

Select `UltraDriver` on `BP_CRT_TV` (Child Actor Template) to adjust persistence and power timing: `[VERIFY: Confirm whether editing UltraDriver -> Child Actor Template properties on a placed BP_CRT_TV instance persists cleanly in UE 5.8 since UltraDriver is marked transient.]`

- `DecayRGB` (default `0.38, 0.30, 0.23`): Per-channel afterglow decay (raise toward `0.774` for long P39 terminal trails).
- `PowerStartsOn` (`True`), `PowerOnDuration` (`0.4`s), `PowerOffDuration` (`0.7`s).
- `UpdateInterval` (`0.016667`s, ~60 Hz): Raise (for example, `0.0333`s for 30 Hz) to cut GPU cost on secondary TVs.

### Lightweight Option: `M_CRT_Standalone`

`/Game/CRT_TV_Material/Materials/M_CRT_Standalone` is a minimal single-material CRT shader exposing basic feed, mask, scanline, vignette, faceplate floor, and brightness controls. Use it on simple prop screens when you do not need `BP_CRT_TV`, power transitions, Native OSD, or analog signal effects.

### Assembling the CRT Monitor (`SM_CRTMonitor`)

The beige PC monitor is a two-actor assembly rather than a Blueprint wrapper (see `L_Overview` Bay 7.0 for one that is pre-assembled running a screensaver):

1. Place `Meshes/SM_CRTMonitor` in your level.
2. Place a `MediaPlate` actor (or `StaticMeshActor` if you do not need Holdout Composite) using `Meshes/SM_CRT_MonitorMediaPlate` at the exact same location and rotation (they share the same pivot).
3. Enable Holdout on the screen mesh, assign a `High/`, `Medium/`, or `Low/` CRT Material Instance to Material Slot 0 (named `M_ScreenPC`), and keep `M_BlackUnlit` in Slot 1 (`GlassEdge`).
4. Set the Material Instance's `IncomingFeed` texture parameter to the image or Render Target you want shown. Do not assign a playlist directly on a standalone `MediaPlate` with a custom CRT material, or MediaPlate may overwrite Slot 0.
5. Optionally place a `RectLight` in front of the screen and assign a compatible Render Target or texture to its `Source Texture` property.

## Included Extras

All content generators (`BP_CRT_SecurityFeed`, the screensavers, and `BP_CRT_DiagnosticSignal`) render to a `TextureRenderTarget2D`. To play one on `BP_CRT_TV`, place the generator in the level, set a channel or input's `SourceType` to `Texture`, and assign the generator's `OutputRenderTarget`.

Unlike `BP_CRT_TV`, these generators default to shared Render Target assets in the Content Browser. If you place multiple instances of the same generator in one level with different content, duplicate `OutputRenderTarget` (and `RectLightOutputRenderTarget` if enabled) and assign a unique Render Target per actor.

### 4-Camera CCTV Feed (`BP_CRT_SecurityFeed`)

Found in `Blueprints/Security/BP_CRT_SecurityFeed` (default output `Textures/RT_UE_Security_4x3`, shown in `L_CRT_SecurityCam`). Move and rotate `Camera1Root` through `Camera4Root` on the placed actor to aim the four camera props (`SM_CRT_Security_CamBox`, using `M_CRT_Security_CamBody`), or enable `HideCameraProps` to hide the meshes during play.

Configure layout (`Quad`, `Camera1..4`, `AutoSequence`), titles, `RetroYear`, monochrome/noise look, and OSD options in Details (`Security`, `Appearance`, and `Advanced`). Control it at runtime with `SetViewMode`, `SwitchToQuadView`, `SwitchToCamera(1..4)`, `StartAutoSequence`, `StopAutoSequence`, and `SetCameraEnabled(1..4, bEnabled)`. Each active slot runs a real `SceneCaptureComponent2D`, so uncheck unused cameras in `CameraEnabled` to save GPU cost. `Materials/Security/MM_Flickering` is also included as a fluorescent light-function material.

### Screensavers (`Blueprints/Screensavers/`)

- `BP_CRT_PipesScreensaver` (`RT_UE_Pipes_4x3`): Growing 3D pipes captured on a hidden stage (`HiddenStageZOffset = -10000`). Tune pipe count, speed, reset timing, colors, and rare teapot/candy-cane chances in Details.
- `BP_SText3D_Screensaver` (`RT_UE_Text3D_4x3`): Bouncing 3D text (up to 20 characters; supports letters, digits `0-9`, and `:`) or a live 12-hour system clock (`bShowCurrentTime = True`). Pick `AnimationMode` (`Spin`, `See-saw`, `Wobble`, `Tumble`), speed, and `UpdateInterval` (default 30 Hz), or update text at runtime with `SetScreensaverText`.
- `BP_UE_BouncingLogo_Source` (`RT_UE_BouncingLogo_4x3`): Corner-bouncing logo cycling through 24 default `Colors`. Swap `LogoTexture` (default `T_CRT_BouncingLogo_Default`), size, and `Velocity`. Enable `bEnableRectLightCompatibility` to also update `RT_UE_BouncingLogo_RectLight_4x3` for standalone static TVs.

### Logo Creator (`BP_CRT_LogoCreator`)

Drop `Blueprints/LogoCreator/BP_CRT_LogoCreator` onto the TV bezel to build custom 3D brand text in the Construction Script (see `L_Overview` Bay 8.0). Set `LogoText` (up to 30 characters), assign `LetterMaterialOverride` to `Meshes/Text/M_Letters_Silver`, `Meshes/Text/M_Letters_Gold`, or any custom material, and tweak scale, tracking, centering, or per-character X offsets.

`DT_LogoCreator_Glyphs` only includes uppercase `A-Z`, lowercase `a-z`, and spaces (case-sensitive). Digits and punctuation are skipped.

### Diagnostics and Green Terminal Preset

- `BP_CRT_DiagnosticSignal` (`Blueprints/Diagnostic/`, output `Media/Diagnostic/RT_CRT_Diagnostic_640x480`): 48-second looping calibration suite used in `L_Overview` and `L_CRT_Presets`. Enable `bFreezeFrame` or `bUseDebugPlateIndex` + `DebugPlateIndex` (`0` to `9`) to hold one test plate while tuning shaders.
- `BP_CRT_GreenTextAfterglow` (`Blueprints/Presets/`): Level-wired `BP_CRT_UltraDriver` subclass used in `L_CRT_Presets` (Bays 4.0 and 9.0) to drive standalone Ultra display bays like the P39 green serial terminal.

## Viewing Cameras and Experimental `BP_Digicam`

`BP_HumanEye` and `BP_CRT_ViewCamera_Base` (`Blueprints/Camera/`) are neutral, fixed-exposure CineCameras compatible with Holdout Composite without extra config. Placing a camera Blueprint in your own level does not activate it automatically: either set Auto Activate for Player to `Player 0` on the actor, or call `Set View Target with Blend` from your PlayerController or Level Blueprint (as `BP_CRT_StarterPlayerController` does in `L_CRT_Starter`).

`BP_Digicam` is **experimental**. Because normal Post Process Volumes do not consistently affect Holdout Composite screens, `BP_Digicam` applies a final-frame Slate UI overlay (`WBP_DigicamFinalFrame` / `WBP_DigicamFinalFrame_WideFlare`, using custom HLSL) to add compact-camera flare, vignette, and sensor noise across the whole frame.

- Requires `Slate.CopyBackbufferToSlatePostRenderTargets=1` in `Config/DefaultEngine.ini` plus an Editor restart (already set in this project; see Adding to Your Own Project section when migrating).
- `ViewingMode` (`Viewing | General`): `Auto` uses Digicam if the Slate setting is active and falls back to Human Eye otherwise; `Human Eye` turns off the overlay (`L_CRT_Starter` uses this by default); `Digicam` forces the overlay and shows a yellow warning if the Slate setting is missing.
- Tune the camera look under `Viewing | Digicam` (`DigicamLensProfile`: `Clean` or `Wide Flare`, plus flare, vignette, noise, and demosaic sliders; set any slider to `0` to disable it).
- Movie Render Queue limitation: UE's standard MRQ widget renderer does not capture the Slate backbuffer Holdout overlay, so `BP_Digicam` effects will not appear in standard MRQ renders.

## Troubleshooting

### Migrated TV screen is black, missing Holdout, or phosphors look smeared
Make sure `MediaPlate` is enabled, add `r.Deferred.SupportPrimitiveAlphaHoldout=True` and `r.PostProcessing.PropagateAlpha=True` under `[/Script/Engine.RendererSettings]` in `Config/DefaultEngine.ini`, and restart the Editor.

### A channel or external input stays blank even though a video or texture is assigned
`SourceType` has no fallback to other slots. Open `CRT | Channels` (or `CRT | Inputs`) and set `SourceType` to match the exact field you populated (`Texture`, `MediaSource`, or `MediaPlaylist`).

### Screen turns solid black after placing glass in front of the TV
Standard translucent and Thin Translucent materials (including `M_CRT_GlassNonHoldout`) break Holdout Composite behind them. Use `M_CRT_FrontGlass` (Holdout-compatible, basic look) or disable Holdout Composite on the screen mesh if you prefer standard glass reflections over sharp phosphors.

### An `MI_CRT_Ultra_*` preset renders black or frozen on a Static Mesh or standalone `MediaPlate`
Ultra presets have `Use_FeedbackSource = True` and require an active `BP_CRT_UltraDriver`. Use `BP_CRT_TV` / `BP_CRT_TVRemoteSetup`, or switch driverless meshes to a `High/`, `Medium/`, or `Low/` preset.

### Keyboard remote controls do not respond
- Press `Enter` first (powered-off TVs ignore channel, input, volume, and mute keys).
- Press `Ctrl+1` through `Ctrl+9` to match the TV's Control Number, and check that `EnableKeyboardShortcuts` is enabled.
- Click inside the PIE viewport so Unreal has keyboard focus (mouse clicking on the remote does nothing).
- If your own game uses the same keys, check for input priority conflicts.

### Rescaled TV casts oversized or misaligned Rect Light spill
Unreal does not scale `RectLightComponent` dimensions with actor scale. Select `ScreenLight` on the TV and multiply `SourceWidth` (`39.0`), `SourceHeight` (`29.5`), and `BarnDoorLength` by your TV's scale factor.

### Videos restart from the beginning after switching channels or inputs
Expected V1.0 behavior. Background playback and timestamp saving for inactive `MediaSource` / `MediaPlaylist` slots are not included in V1.0. For feeds that must keep advancing off-screen, render to a `TextureRenderTarget2D` and assign it as a `Texture` source.

### Video playback stutters or drops frames in Movie Render Queue (MRQ)
Real-time `MediaPlayer` playback is non-deterministic in MRQ. Use an `ImgMediaSource` image sequence with MRQ warmup frames for reliable offline renders.

### `BP_Digicam` shows a yellow warning or its effects are missing in MRQ
In a migrated project, add `Slate.CopyBackbufferToSlatePostRenderTargets=1` under `[ConsoleVariables]` in `Config/DefaultEngine.ini` and restart the Editor. For MRQ renders, use `BP_HumanEye` (or `ViewingMode = Human Eye`) and add flare or grain in compositing.

### Two screensavers or security feeds show the exact same image
Generator Blueprints share default Render Target assets. Duplicate `OutputRenderTarget` for each extra generator and assign the unique Render Target on both the generator and its TV channel or material.

### Frame rate drops when placing many TVs in one level
Every `BP_CRT_TV` runs a 60 Hz `UltraDriver` loop, an active Rect Light bridge capture, and a dynamic Rect Light regardless of which preset is in Slot 1. For distant or background TVs, build static `SM_CRT_TV` + `MediaPlate` assemblies using `Low/` or `Medium/` presets (like `L_Overview`), or raise `UltraDriver.UpdateInterval` and disable `ScreenLight` on off-screen TVs.

### Screen brightness looks wrong in your own level
This pack is tuned for fixed manual exposure (`AutoExposureBias = 0.0`). In levels using Auto Exposure, either lock exposure in a Post Process Volume or adjust `EmissiveBoost` on the CRT Material Instance and `Intensity` on `ScreenLight`.

### `BP_CRT_LogoCreator` skips numbers or punctuation
`DT_LogoCreator_Glyphs` only includes uppercase `A-Z`, lowercase `a-z`, and spaces (case-sensitive, max 30 characters). Add custom glyph rows to the DataTable if you need digits or symbols.

### Saving a modified TV Blueprint or level warns about private `MediaPlaylist` references
Do not point directly to a transient playlist subobject created inside a `MediaPlate` actor; it can compile and still fail package save. Always assign real Content Browser `MediaPlaylist` assets, and leave internal playback on `/Game/CRT_TV_Material/Media/Internal/MP_CRT_InternalPlayback`.
