# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 Preview 9 for Windows — about 335 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.9/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, source-rig study, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.9).

## Current preview

Preview 9 adds articulated T-26 Model 1938 bogies, paired wheel rockers and quarter-elliptic spring packs. The spring roots move with the castings; overlapping free sections approximate bending. Wheels and lower tracks follow terrain, with bounded aggregate hull heave, pitch and roll. Spring tuning is estimated, not historically measured. This is a prototype with no physical track chain, individual wheel-load or leaf-stress simulation.

The owner deferred the remaining model-shape discrepancy. A08 body forms remain the working baseline without visual acceptance or historical dimensional certification. External antenna ring/supports and twin gun lamps remain absent. Hatches, periscopes and covered hull headlight remain. Assets are original; earlier previews are preserved.

Drive in third person on a small original course with road, field, mud, a rise, obstacles, boundaries, telemetry and reset. Accepted acceleration, braking, reverse, automatic gears and horizontal steering are unchanged. A/D alone powers the outer track around the braked inside track; moving turns lose speed and reverse steering follows travel direction. Independent wheel/track phase follows signed distance. Garage orbit and zoom remain available.

Shipping retains an explicit opt-in headless shutdown route for unattended, non-rendering NullRHI/null-application operation. It checks Workshop assets and requests normal shutdown. Normal play is unchanged when absent; Development gameplay automation remains excluded from Shipping.

## Controls

W accelerates forward. S brakes then reverses. A/D steer or turn from rest. Space brakes and holds against throttle or steering. Mouse looks around, R resets vehicle/clock/chase view, and Esc opens or resumes the menu. Use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the course.

## Verification and limits

Independent source review required and verified corrections to spring mounting, track tangent/clearance, cache invalidation and fail-closed test assertions. Guarded builds, import, cook and staging passed. Parent matched all **3,353 ZIP files** against pristine Shipping and screened archive paths. Public asset digests, anonymous ZIP access and checksum were verified.

Four live Development headless runs at configured caps 30/60/120/144 each passed 17 ordered steps and 362 loaded suspension poses. Actual transforms checked pins, spring root/junction/eye, wheel rims, wheel/backing separation, track clearance and the cache regression. Four-rate model regressions and 22 monitor assertions passed. Every simulated course finish remained 20.566667 seconds. Barrier observations stayed within unchanged accepted bounds. These are not display-FPS measurements or continuous collision proof.

All ten Shipping expected outcomes passed: normal headless startup/exit, four invalid durations, missing hull, missing spring mesh, stale evidence and timeout cleanup. Positive cases require fresh process-bound readiness and normal exit; exit code alone is insufficient.

**No desktop control or hardware input was used.** This build's rendering, interactive Shipping UI, native controls/focus, graphics performance and subjective suspension feel remain unverified. The attached Blender source-rig study is not a packaged-game screenshot. Previous native checks apply only to their earlier builds. Camera collision uses conservative prototype geometry; tread patterns can alias at speed.

**Frame pacing remains unresolved.** FND-001 is deferred through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC.

Earlier handling feedback was positive. Preview 9 playtesting, formal milestone acceptance and 0.0.3 approval remain pending. No aiming, firing, combat, audio, multiplayer or progression is included.

## Project updates

Verified Windows downloads, release notes and accurate status are maintained here. Native Unreal source and private planning/evidence remain local. Release notes identify source checkpoints. GitHub's automatic Source code archives contain the public repository snapshot, not the Windows game.

The retired top-down browser arena is unrelated to this game's approved gameplay; its original source remains in Git history.
