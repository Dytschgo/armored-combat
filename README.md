# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

**[Download 0.0.2 Preview 11 for Windows — 336 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.11/ArmoredCombat-0.0.2-Win64.zip)**

[Release page and known limits](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.11). [Previous Preview 10](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.10) remains available.

This single-player preview adds force/traction/power-based T-26 driving, automatic gears and clutch/brake steering, seven surface lanes, grades and obstacles, suspension rocking and synchronized running gear. The tank artwork remains the earlier Preview 10 model; the newly approved Blender assembly is not imported.

Extract the complete Windows ZIP into a fresh folder and run **Play-Physics.cmd** for the proving course. **Play.cmd** retains the workshop. W/S drive/reverse, A/D steer, Space brakes, R resets and Escape opens Settings. Physics-Controls.txt is included.

Independent source review, guarded builds, standalone regressions, actual headless course tests at 60/120 Hz, Shipping readiness fixtures and D3D12 offscreen rendering passed. All 3,407 packaged files were verified. Cook had zero errors and one successful cleanup-fallback warning.

Known limits: physical driving feel and physical-display 120 FPS are not certified. Frame-pacing issue FND-001 remains deferred. No playable multiplayer is included; remote networking is untested. Contact/collision is bounded to the T-26 test-course adapter. Several historical acceleration/braking and soil-response values remain engineering tuning.

Windows ZIP: ArmoredCombat-0.0.2-Win64.zip, 336,042,548 bytes.

SHA-256: F0595E211F98D88133D93611404AA6F01F117753DB68DEB31CE8051ACB2B6EE1

Build provenance: physics-p01-final07; exact frozen build-source manifest SHA-256 `4f47df94c1dcb17c0b59d87c30968ae7d837dbea4d32a2d0584075eb3637db81`. Native Unreal source and private asset/research ledgers remain local. The release tag contains public delivery metadata, not the native game source; automatic Source code archives are not the playable download.
