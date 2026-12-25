# Far Cry 5 VR (VVR v1.0.6 Enhanced — Draft 1)

**First Draft · `v1.0.6-enhanced-draft1`** · [Download Enhanced](https://github.com/Gangbusters1337/FarCry5-VVR-Enhanced/releases/tag/v1.0.6-enhanced-draft1) · [Release notes](docs/RELEASE_NOTES_v1.0.6-enhanced-draft1.md)

Built on **[Homard’s Far Cry VVR v1.0.6](https://github.com/Homflattovr/FarcryVVR_Release)**. Homard and the upstream contributors created the VR mod, including stereo rendering, motion controls and the original settings launcher. **[OFXR Bridge](https://github.com/tig3rmast3r/OFXR-Bridge) 0.3.1 (v681)** provides optional frame generation in EasyInstall.

This community fork adds a larger in-headset menu and a launcher for Virtual Desktop and SteamVR. VDXR is the recommended starting point. SteamVR still needs headset testing and tuning.

## Install

You’ll need 64-bit Windows, a PC copy of Far Cry 5, an OpenXR headset and runtime, ViGEmBus and the Visual C++ x64 runtime. Run the unmodded game once to create your profile, then close it. Uninstall any previous EasyInstall copy and move conflicting mods out of the game’s `bin` folder before installing.

Choose **one** download. Compare its SHA-256 with `SHA256SUMS.txt` using `Get-FileHash` in PowerShell.

| Download | How to use it |
| --- | --- |
| **EasyInstall.exe** | Run it, confirm the game folder containing `bin` and `data_final`, then select **Install Far Cry 5 VR**. Leave the save backup checked to copy local saves. |
| **EasyInstall.zip** | Extract the whole portable folder outside the game and run **Setup.exe**. Keep `FC5VR.exe` and `internal` together. Choose a separate, empty tool folder for installation. |
| **Manual.zip** | Copy the seven files directly into the game’s `bin` beside `FarCry5.exe`. Also copy **`openxr_loader.dll` and `nvngx_dlss.dll`** from the `bin` folder of [upstream FC5VR_v1.0.6.zip](https://github.com/Homflattovr/FarcryVVR_Release/releases/tag/v1.0.6). Keep the Enhanced `dxgi.dll`. Run `FC5VR_Launcher.exe`. This option omits the enhanced launcher and OFXR bundle. |

### First launch with EasyInstall

1. Open **Prerequisites / Diagnostics** in the installed launcher. Install any missing prerequisites from the included installers. Restart if prompted.
2. Connect your headset and select **Virtual Desktop** or **SteamVR**, then **Play in VR**. With OFXR frame generation enabled, turn off Synchronous Spacewarp in Virtual Desktop or Motion Smoothing in SteamVR.
3. Press **F11** to open the VR settings. Choose a section, expand the settings you need and close the menu with **X**. Use **Official VVR Launcher** for Homard’s settings.

To remove EasyInstall, close the game and OFXR and choose **Uninstall** in the launcher. Review any backups in `internal\state` before deleting the tool folder. For more options see the [EasyInstall guide](packaging/README.txt), [upstream controls and setup](https://github.com/Homflattovr/FarcryVVR_Release#readme) and [known issues](release/KNOWN_ISSUES.txt).

## What changed

- **Vodka Vice Glass F11 menu.** A single column, one section dropdown and 91 drawers that start collapsed. Larger text and controls, an opaque background and a top-right **X** make it easier to use in VR.
- **Desktop input.** DirectInput8 filtering and hooks for `SetCursorPos` and `ClipCursor` help release the keyboard and cursor when you switch to the desktop. Right-trigger firing is independent of mouse capture.
- **Game exit.** The watchdog gives the game time to exit after its window closes. It checks again for a visible game window before stopping a process left running headless.
- **Two runtime icons.** The launcher targets VDXR or SteamVR per launch with `XR_RUNTIME_JSON`. It rechecks every three seconds while waiting for a headset. With no explicit selection, it can use the other runtime if it detects a live headset there. It cleans up stale manual OFXR registrations for dead process IDs. A running storefront may ignore the runtime override.
- **SteamVR and OpenXR.** Added checks for invalid eye and HUD layers, empty swapchains and session shutdown. Fixed `fc5_simulator_runtime()` handling so selecting a real headset through a runtime manifest no longer trips the simulator check.

## Build from source

Use Visual Studio 2022 with Desktop development with C++, CMake, Ninja, a Windows SDK and Git. Place the NVIDIA DLSS SDK headers and library under `deps\ngx` as described in [BUILDING.md](BUILDING.md). Run `build.bat` from the repository root for the **Release LTO** DLL. The separate `build.bat test` preset is for local testing.

Packaging uses Windows PowerShell 5.1 and the x64 .NET Framework C# compiler. Prepare an external asset directory with this layout. The packager reads these inputs without modifying them.

```text
assets/
  FC5VR_v1.0.6.zip
  deps/
    VC_redist.x64.exe
    ViGEmBus_1.22.0_x64_x86_arm64.exe
    OFXR-v681-source.zip
  kit/
    ofxr/OFXR-BRIDGE-0.3.1-v681/
    ofxr-profile/ofxr-bridge.ini
    ofxr-profile/Profiles/FarCry5.exe.ini
  wait_headset.exe
  wait_headset.cpp
```

From the repository root, with `assets` beside the checkout, run the following in Windows PowerShell.

```powershell
$assets = (Resolve-Path ..\assets).Path
$inputs = @{
    DllPath        = '.\fc5vr\build\build-release-msvc\dxgi.dll'
    OfficialZip    = "$assets\FC5VR_v1.0.6.zip"
    DepsCache      = "$assets\deps"
    OfxrKit        = "$assets\kit"
    WaitHeadsetExe = "$assets\wait_headset.exe"
    WaitHeadsetSrc = "$assets\wait_headset.cpp"
}
.\packaging\Build-EnhancedRelease.ps1 @inputs
```

The script verifies the official ZIP against SHA-256 `7BA7AD1E5458AFCDC1FF1B07BD70F96A02243642DAFCE328C7C0A1A22A098221` and checks both prerequisite signatures. It compiles the enhanced launcher, preserves the eight upstream companion files and packages the supplied DLL unchanged.

The default output is `dist\`. Review `build-result.json` for hashes, sizes and the `dllHasUserPaths` warning before publishing the three packages and `SHA256SUMS.txt`. Use `-OutDir` for a separate test run. `-Version` sets the metadata version and `-ReleaseName` sets the artifact prefix and EasyInstall identity. For the ImGui test fixture, set `$env:FCVVR_DEPS_CACHE` to the same dependency folder.

## Roadmap

- Further SteamVR optimization & tuning

## Credits and licences

Thanks to Homard, the VR Framework and REFramework contributors, the Flat2VR community and the OFXR team. See [ACKNOWLEDGMENTS.txt](ACKNOWLEDGMENTS.txt) and the MIT licences for [Far Cry VVR](fc5vr/LICENSE) and [VR Framework](fc5vr/extern/vrframework/LICENSE).

EasyInstall includes the OFXR v681 source archive and headset helper source in `internal\sources`. The combined bridge uses GPL-3.0 and retains the original OFXR LGPL-3.0 notices. See `internal\ofxr\licenses` and `internal\licenses` for component terms, including NVIDIA DLSS. Each dependency retains its own licence.

Far Cry 5 is a trademark of Ubisoft. This unofficial fan project is independent of Ubisoft and NVIDIA.
