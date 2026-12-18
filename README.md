# Armored Combat

An independent standalone **Windows PC game**, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download the 0.0.1 Windows Foundation Preview 2 — about 332 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.1-preview.2/ArmoredCombat-0.0.1-Win64.zip)**

1. Right-click the ZIP and choose **Extract All** into a new folder.
2. Keep all extracted files together and open **Play.cmd**.
3. Unreal Editor and T3 Code are not required.

[Release notes, controls, checksum and known limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.1-preview.2). Download the named Windows ZIP; GitHub's automatic Source code archives are not the playable game.

## Current status

**0.0.1 is a foundation preview, with an unresolved frame-pacing issue.** It contains a real-time workshop with an original placeholder vehicle, a separate graybox test environment, a movable inspection camera, collision, navigation, a Settings placeholder and exit/relaunch. Only the camera moves; tank driving, aiming, shooting and multiplayer are not implemented.

Preview 2 corrects the placeholder hull's front slope and joins the upper and lower nose cleanly. Geometry probes, packaged visual checks and native Shipping navigation passed. After the owner dismissed the Windows Firewall prompt, Exit returned code 0. This is a hull correction; the frame-pacing issue remains unresolved. Preview 1 remains available in the release history.

Functional checks passed on one Windows development PC. A second PC has not yet been tested. Performance investigation and owner review remain open; development has not advanced to 0.0.2.

In the test scene use **W/S** forward/back, **A/D** sideways, **E/Q** up/down and the mouse to look. **Esc** opens the placeholder menu. **Back** resumes, **Return to workshop** returns to the garage and **Exit** closes the game.

## Project updates

The owner has deferred administrator-dependent performance diagnostics for a later combined Windows session. The frame-pacing issue remains unresolved. Two Astra 6.3 resource tasks are preparing an original rough T-26 Blender blockout and a small modular workshop/training kit in parallel. These resources are under preparation and are not yet included in the playable download.

Tested Windows downloads, release notes, launch instructions and current status are maintained here after verified changes. The native Unreal source and detailed development evidence remain local; this repository's source snapshot is not the packaged game's source checkpoint. The release notes identify the build checkpoint.

The previous top-down, three-wave browser arena has been retired. It is not the approved game or a preview of its gameplay. Its original source remains in Git history; the browser entry displays a retirement notice.
