# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 Preview 4 for Windows — about 332 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.4/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, actual game images, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.4).

## Current preview

**Preview 4 implements the selected T-26 Model 1938 direction.** The original replacement body has a vertical-sided upper hull below the retained conical turret, revised gun-shield ends, dissimilar closed roof hatches and side stowage. Historical photographs and corroborating sources informed the change. Exact fittings, dimensions and production-batch details remain provisional. Simple geometry and materials are temporary; grounded historical realism remains the longer-term direction.

Drive the tank in third person on the small original course: accelerate, turn from rest, steer while moving, brake and reverse with automatic gears. Road, field and mud responses, a rise, obstacles, boundaries, telemetry and reset are included. A/D alone powers the outer track around the braked inside track. Moving turns lose speed; reverse steering follows travel direction.

Road wheels, return rollers, sprockets, idlers and raised tread segments follow signed left/right travel. The inside track stays still during a tight turn; pause stops animation and reset restores its pose. Running-gear proportions and rigid loops remain simplified. Detailed suspension articulation, sag and tracks conforming to bumps are deferred. The garage retains tank-focused orbit and zoom.

**Shipping now has an optional headless shutdown route.** An explicit whole-second duration from 1 through 30 requires unattended, non-rendering NullRHI/null-application mode. It checks Workshop assets, then requests normal shutdown. Normal play is unchanged when the option is absent. Development gameplay test commands remain excluded from Shipping.

## Controls

W accelerates forward. S brakes then reverses. A/D turn from rest and steer while moving. Space brakes and holds against throttle or steering. Move the mouse to look around the tank. R resets the vehicle, clock and chase view. Esc opens/resumes the menu; use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the driving course.

## Verification and limits

Independent source review covered the model and headless exit. Missing-mesh and stale-report false successes were reproduced and corrected before delivery. Guarded Editor, Development, Shipping, cook and staging passed. All **3,147 ZIP files** matched pristine Shipping. Public asset hashes, anonymous ZIP access and the checksum were verified. Earlier previews are preserved.

All nine Shipping checks behaved as expected: normal headless startup/exit, invalid durations, missing hull, stale evidence and timeout cleanup. The final startup/exit run returned code 0 in 5.71 seconds without a window or forced cleanup. A fresh process-bound report is also required; exit code alone is insufficient.

All 17 live Development headless steps passed, checking movement, gear transforms, body support, collision, pause, reset, camera logic and scene transitions. Four-rate driving regressions and 19 monitor assertions passed. Earlier live runs also matched course finish time and stopping position at four configured update caps. These are not graphics-FPS measurements.

**The headless runs used no desktop control or hardware input.** They do not verify rendering, physical controls, focus, interactive Shipping menus or graphics performance. Attached images are actual packaged Development captures of the same A04 model, made before the shutdown-only change. Previous native checks apply to their exact earlier builds. Sustained hardware-key/focus coverage remains open. Collision uses discrete fixed steps; repeated tread patterns can alias at speed.

**Frame pacing remains unresolved.** Its owner-approved deferral extends through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC.

The owner reported positive handling feedback after preview 2. Preview 4 playtesting and formal milestone acceptance remain pending. No aiming, firing, combat, audio, multiplayer, progression or 0.0.3 implementation is included.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. Native Unreal source and private planning/evidence remain local. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down browser arena has been retired; it is unrelated to this game's approved gameplay. Its original source remains in Git history.
