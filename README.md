# crt-tv-and-monitor

Coming soon to Fab.com

A Blueprint-only CRT television and monitor system for Unreal Engine 5.8. Unlike flat post-process CRT filters, this is a physical TV setup with channels, external inputs, a TV-native OSD, animated remote, realistic real-time light cast from the screen, and a modular screen shader with multiple performance tiers.

Beware: The CRT material requires Holdout Composite, which renders the screen surface separately from the rest of the scene to prevent motion blur and TSR from smearing the image. This necessary tweak brings serious limitations such as: no lighting or reflections on the screen, limited post-processing, higher performance cost, aliasing issues, and project settings tweaks when migrating.
## Key Features

### CRT Screen Shader
Built from 18 material functions and 15 static switches, so unused stages do not waste performance:
- Phosphor masks: consumer slot mask, pro aperture grille, and shadow mask
- Signal stages: source blur, chroma bleed and delay, animated NTSC dot crawl, edge sharpening, corner defocus, RF snow, multipath ghosting, line noise, and interlace
- Tube optics: scanlines with beam-brightness response, halation, raster bloom, faceplate floor, phosphor wear grain, cross-coupling, and overscan
- Power on/off animation and temporal phosphor persistence/afterglow driven per TV by `BP_CRT_UltraDriver`
- Includes `M_CRT_Standalone`, a lightweight single-material shader for simple prop screens.

### Interactive TV, Remote, and Multi-TV Control
- `BP_CRT_TVRemoteSetup` gives you a TV and remote already wired together; `BP_CRT_TV` and `BP_CRT_RemoteControl` are also available separately for custom layouts
- Separate tuner channels (10 slots by default) and external inputs (`VIDEO 1`, etc.), supporting textures, Render Targets, `MediaSource`, `MediaPlaylist`, and optional external audio overrides
- TV-native bitmap OSD in white (`DA_CRT_OSD_Mid90s`) and phosphor green (`DA_CRT_OSD_Mid90s_Green`), composited onto the raster so it stays readable during channel blackouts while picking up scanlines and phosphors
- Physical remote with animated buttons, tilting volume rocker, and spring-damped housing tilt/sink reaction (extra unmapped keys fire `OnRemoteCommand` for your own menus)
- Multi-TV safe: each `BP_CRT_TV` creates its own runtime material, feedback targets, OSD target, and Rect Light output without overwriting other TVs
- Control Numbers and Control Groups (`Ctrl+1` to `Ctrl+9` on keyboard, or unlimited IDs from Blueprints/UI via `BFL_CRT_TVControl`)

### Lighting
- Each TV/Monitor feeds its live screen and Native OSD into an attached Rect Light, casting realistic light and reflections that match what is actually on screen.

### 4 Playable Maps
- `L_CRT_Starter`: A room with a fixed 4:3 camera and playable TV+Remote Blueprint
- `L_Overview`: Main showcase (Performance tiers, customization, technical details, and Extras)
- `L_CRT_Presets`: 9-bay side-by-side preset gallery (Home TV, Display, Vintage)
- `L_CRT_SecurityCam`: Live 4-camera CCTV demo
### Extras
- 4-camera CCTV feed: Quad, Cam 1 to 4, and Auto Sequence modes, B&W/noise controls, and OSD.
- 3 real-time customizable screensavers: Pipes, 3D Text , and Bouncing Logo
- PC CRT Monitor prop
- 3D logo creator for front of TV

## Technical Details

- Engine: Unreal Engine 5.8 (100% Blueprint-only, no C++, no third-party runtime plugins)
- Size: ~140 MB (372 assets in `/Game/CRT_TV_Material`)
- Blueprints: 24
- Materials: 31 Materials, 33 Material Instances, 18 Material Functions
- Static Meshes: 172 (Most are letters for the logo creator) 
- Textures: 50 (`64x64` Low-tier masks up to `4096x4096` prop maps) + 16 Render Targets
- Data & Input: 5 DataAssets, 2 DataTables, 3 Structs, 5 Enums, 7 Enhanced Input assets, 1 internal Media Playlist
- Maps: 4 (`L_CRT_Starter`, `L_Overview`, `L_CRT_Presets`, `L_CRT_SecurityCam`; Lumen GI/reflections, manual exposure)
- Tested Platform: Windows (DirectX 12, SM6)
- Docs: Full V1.0 User Guide at www.grahamrust.me/tvdocs
