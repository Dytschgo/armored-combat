# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 Preview 7 for Windows — about 334 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.7/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, actual game images, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.7).

## Current preview

**Preview 7 refines the original T-26 Model 1938's mechanical details.** A curved gun shield with central cradle and lower chin, a closed sloping cover over the hull headlight, angled fender-box braces and tapered fixed bogie castings improve the previous model. The external antenna ring/supports and paired lamps above the gun remain absent. Roof hatches/periscopes remain, and the hull headlight is under its closed cover. Ten other meshes, all pivots/parents/camera convexes and the retained material values match Preview 6. Dimensions and some fittings are still estimates; these are original prototype assets, not a surveyed factory reconstruction.

Drive the tank in third person on the small original course: accelerate, turn from rest, steer while moving, brake and reverse with automatic gears. Road, field and mud responses, a rise, obstacles, boundaries, telemetry and reset are included. A/D alone powers the outer track around the braked inside track. Moving turns lose speed; reverse steering follows travel direction.

Road wheels, return rollers, sprockets, idlers and raised tread segments follow signed left/right travel. The inside track stays still during a tight turn; pause stops animation and reset restores its pose. The reconstructed rigid running gear remains simplified. Detailed suspension articulation, sag and tracks conforming to bumps are deferred. The garage retains tank-focused orbit and zoom.

**Shipping now has an optional headless shutdown route.** An explicit whole-second duration from 1 through 30 requires unattended, non-rendering NullRHI/null-application mode. It checks Workshop assets, then requests normal shutdown. Normal play is unchanged when the option is absent. Development gameplay test commands remain excluded from Shipping.

## Controls

W accelerates forward. S brakes then reverses. A/D turn from rest and steer while moving. Space brakes and holds against throttle or steering. Move the mouse to look around the tank. R resets the vehicle, clock and chase view. Esc opens/resumes the menu; use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the driving course.

## Verification and limits

Independent source/model review inspected the saved references and final renders, confirmed fitting exclusions and matching geometry contracts, and found no blocking issue. Guarded builds, import, cook and staging passed. All **3,265 ZIP files** matched pristine Shipping. Public asset hashes, anonymous ZIP access and the checksum were verified. Earlier previews are preserved.

All nine Shipping checks behaved as expected: normal headless startup/exit, invalid durations, missing hull, stale evidence and timeout cleanup. Positive startup/exit runs returned code 0 with a fresh process-bound Workshop-readiness report, without an observed window or forced cleanup. Exit code alone is insufficient.

All 17 live Development headless steps passed at configured cap 60, checking movement, 248 running-gear transforms, body support, collision, pause, reset, camera logic and scene transitions. Four-rate standalone driving regressions, sampled geometry sweeps and 19 monitor assertions passed. The accepted handling and animation logic are unchanged. These are not graphics-FPS measurements.

**The headless runs used no desktop control or hardware input.** They do not verify rendering, physical controls, focus, interactive Shipping menus or graphics performance. Attached images are background Blender renders of the new source model, not screenshots of the packaged game. Previous native checks apply to their exact earlier builds. Sustained hardware-key/focus coverage remains open. Collision uses discrete fixed steps; the simple gun proxy excludes the lowest 3 cm of the decorative chin, without a demonstrated camera defect. Repeated tread patterns can alias at speed. Sampled geometry sweeps do not prove continuous pairwise clearance.

**Frame pacing remains unresolved.** Its owner-approved deferral extends through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC.

The owner reported positive handling feedback after preview 2. Preview 7 playtesting and formal milestone acceptance remain pending. No aiming, firing, combat, audio, multiplayer, progression or 0.0.3 implementation is included.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. Native Unreal source and private planning/evidence remain local. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down browser arena has been retired; it is unrelated to this game's approved gameplay. Its original source remains in Git history.
