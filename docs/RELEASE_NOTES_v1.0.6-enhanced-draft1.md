# Far Cry 5 VR (VVR v1.0.6 Enhanced — Draft 1)

**First Draft · `v1.0.6-enhanced-draft1`**

Based on [Homard’s Far Cry VVR v1.0.6](https://github.com/Homflattovr/FarcryVVR_Release). Thanks to Homard and the upstream contributors for the VR mod, and to [OFXR Bridge](https://github.com/tig3rmast3r/OFXR-Bridge) for frame generation. EasyInstall includes OFXR 0.3.1 (v681).

## What’s new

- Redesigned the F11 menu with the **Vodka Vice Glass** theme, larger controls, an opaque background and a top-right **X**. One dropdown switches sections. All 91 drawers start collapsed in a single column.
- Improved keyboard and cursor release when switching to the desktop. Right-trigger firing now works independently of mouse capture.
- Added a watchdog for cases where the game keeps running after its window closes.
- Added Virtual Desktop and SteamVR launcher icons. The launcher checks again every three seconds while waiting for a headset. Automatic selection can fall back to the runtime with a live headset.
- Added cleanup for stale OFXR registrations left by exited processes.
- Fixed OpenXR layer validation and shutdown issues affecting SteamVR. Selecting a real headset via `XR_RUNTIME_JSON` no longer triggers simulator handling.

## Choose a download

- **FCVVR-v1.0.6-Enhanced-Draft1-EasyInstall.exe** — Run the installer and confirm the game folder. Open **Prerequisites / Diagnostics** to check for missing components.
- **FCVVR-v1.0.6-Enhanced-Draft1-EasyInstall.zip** — Extract the full portable folder and run **Setup.exe**.
- **FCVVR-v1.0.6-Enhanced-Draft1-Manual.zip** — Copy the seven files into the game’s `bin` folder. Add `nvngx_dlss.dll` and `openxr_loader.dll` from [the official v1.0.6 ZIP](https://github.com/Homflattovr/FarcryVVR_Release/releases/tag/v1.0.6). Keep the Enhanced `dxgi.dll`. Use `FC5VR_Launcher.exe` to play. The enhanced launcher and OFXR are exclusive to the EasyInstall packages.

Check your download against **SHA256SUMS.txt**. Remove any previous EasyInstall copy first. See the [installation guide](https://github.com/Gangbusters1337/FarCry5-VVR-Enhanced#install) for setup and credits.

**SteamVR is still being tuned.** Start with Virtual Desktop (VDXR) if available. A running storefront may ignore a per-launch runtime selection. Further SteamVR optimization & tuning is on the roadmap.
