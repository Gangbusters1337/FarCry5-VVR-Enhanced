# Phase 2F implementation and verification

## Files changed in the enhanced checkout

- `fc5vr/extern/vrframework/src/` contains changes to `Framework.cpp`, `WindowsMessageHook.cpp` and the new `WindowShutdown.hpp`. Lifecycle messages bypass input capture. The monitor and queued rehook check the tracked HWND before testing or replacing the hook. The font atlas keeps 3x2 oversampling.
- `fc5vr/src/FarCry5/` contains `FarCry5Shutdown.h`, `FarCry5DesktopInput.cpp`, `FarCry5VodkaStyle.h`, `FarCry5VodkaStyle.cpp`, `FarCry5Stereo.cpp` and `FarCry5OfxrControl.cpp`. The shared shutdown policy handles Alt+F4 and close messages. F11 uses 38 px body text, 46 px titles, 80 px rows and a 62 px header close control. The centered panel eases toward measured content height with a 1960 by 780 maximum. The HUD uses 30 and 32 px text. One section picker, 91 initially closed drawers, opaque backing and the emerald APPLIED badge remain.
- `tests/` includes updated `run-phase2-tests.bat` and `phase2_fixture.cpp`, plus new `shutdown_tests.cpp` and `shutdown_worker_tests.cpp`.
- `launcher-enhanced/` adds `FC5VR.cs`, `RuntimeTile.cs`, `AppUI.cs`, `Play.ps1`, `Runtime.ps1`, `Manage.ps1`, `Launcher-UI.ps1`, `Dialog-Visibility.ps1` and `Setup-Reminder.ps1`. Supporting scripts copied from the read-only v2 reference are `Cloud-ProfilePath.ps1`, `Debug-Session.ps1`, `Desktop-Shortcut.ps1`, `LaunchPlan.ps1` and `ProfileSession.ps1`. Build and test files are `Build-EnhancedLauncher.ps1`, `LauncherSmoke.cs`, `Test-EnhancedLauncher.ps1` and `.gitignore`.
- `TASKS.md` tracks this work. This report is `docs/PHASE2F.md`.

## Safety and integration

The Win32 worker starts a 2.5 s grace period at the first destroy event or confirmed window loss after close. A new tracked window cancels the old worker. Before forced termination it checks HWND validity and enumerates visible top-level windows owned by the process. It bounds the log flush wait to 100 ms and checks again. Forced termination bypasses normal engine cleanup.

VDXR is the fallback for older preferences. Both probes, the bridge and direct game launch receive the selected manifest through XR_RUNTIME_JSON. An existing storefront may ignore this override on URI launches. Only dead manual OFXR registrations in HKCU qualify for removal. File deletion is limited to temporary manifests. SteamVR startup has a cancellable 30 s server wait.

## Verification

- `tests/run-phase2-tests.bat` passed. The isolated child survived cancellation for 2.7 s, then exited on the rearmed watchdog. The final run took 5.266 s for that child. The suite also checked input, OpenXR submission, OFXR, menu interaction and geometry.
- `launcher-enhanced/Build-EnhancedLauncher.ps1` passed. It compiled `FC5VR.exe`, staged matching scripts under `internal/scripts` and tested path selection, legacy preferences, mock registration cleanup, child environment inheritance, icon fallbacks and hidden form construction.
- The generated launcher still requires the installed package manifest, helpers and game payload. No full mod build, deployment, live registry cleanup, game launch or headset test was performed.
