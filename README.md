# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 Preview 10 for Windows — about 336 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.10/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, source-rig study, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.10).

## Current preview

Preview 10 reconstructs the original T-26 Model 1938 radio configuration against historical photographs and published multi-view drawings. The upright fighting compartment, turret/bustle, belly, deck and roof fittings are revised. The handrail antenna/supports and paired gun lamps are included. Earlier original assets and previews remain preserved.

The new suspension stretch is behind the starting point: turn around and follow **SUSPENSION**. It includes a 75 mm crest, paired 55 mm crests and repeated 35 mm crests, with a dashed diagonal approach to stagger track contact. The exit has recovery space before the amber boundary. R restores the original straight-course start.

Garage and driving views now reach true overhead and low upward angles while remaining above ground. The camera arm shortens around obstructions and preserves yaw through the overhead position. Camera sphere/near-plane clearance and obstruction recovery have CPU-side verification.

Accepted driving tuning, automatic gears and signed left/right track travel remain unchanged. Articulated paired rockers, spring packs and aggregate hull response remain in place. Rates/travel are estimated, springs use a two-section approximation, and there is no individual wheel-load or physical track-link simulation.

Shipping retains its explicit opt-in headless startup/normal-exit route. Normal play is unchanged when the option is absent; Development gameplay automation remains excluded from Shipping.

## Controls

W accelerates forward. S brakes then reverses. A/D steer or turn from rest. Space brakes and holds against throttle or steering. Mouse looks around, R resets vehicle/clock/chase view, and Esc opens or resumes the menu. Use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the course.

## Verification and limits

Independent source/model reviews required and verified corrections before import, including the floating circular hatch and collision envelopes. Guarded builds, import, cook and staging passed. Parent matched all **3,405 ZIP files** against pristine Shipping and screened archive paths. All seven public asset digests, anonymous ZIP access and checksum were verified.

Four final Development headless runs at configured caps 30/60/120/144 each passed 17 steps, 4,320 garage views, 1,080 driving views/recovery, 362 original hill poses, 1,602 suspension-lane poses and 1,377 lane collision traces. Four-rate model regressions, 16 real-integrator lane traversals and 29 monitor assertions passed. Every straight-course finish remained 20.566667 simulated seconds. These are not display-FPS measurements or continuous collision proof.

A loaded test exposed a real collision miss on an inclined lane mesh. Matching oriented collision boxes at unit scale corrected it without relaxing height tolerance. An initially rejected report also led to separate strict parser validation of lane and collision summaries. Failed evidence is preserved locally.

All ten Shipping expected outcomes passed: normal headless startup/exit, four invalid durations, missing hull, missing spring mesh, stale evidence and timeout cleanup. Positive cases require fresh process-bound readiness and normal exit; exit code alone is insufficient.

**No desktop control or hardware input was used.** Rendering, interactive Shipping UI, native controls/focus, graphics performance and subjective camera feel remain unverified for this build. Attached Model-*.png files are original background Blender source-model renders, not packaged-game screenshots. Earlier native checks apply only to their exact earlier builds.

The model is an original reference-based reconstruction with simplified details. The published plates differ in scale by about 2.8%; the fender envelope is about 104 mm longer than a published length of uncertain applicability. Roof/gun-axis picks differ by about 24/30 mm. No exact pixel match or historical dimensional certification is claimed. Sampled geometry and conservative camera collision do not establish continuous collision freedom; tread patterns can alias at speed.

**Frame pacing remains unresolved.** FND-001 is deferred through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC.

The owner liked the suspension in Preview 9. Preview 10 playtesting, model acceptance, formal milestone acceptance and 0.0.3 approval remain pending. No aiming, firing, combat, audio, multiplayer or progression is included.

## Project updates

Verified Windows downloads, release notes and accurate status are maintained here. Native Unreal source and private planning/evidence remain local. Release notes identify source checkpoints. GitHub's automatic Source code archives contain the public repository snapshot, not the Windows game.

The retired top-down browser arena is unrelated to this game's approved gameplay; its original source remains in Git history.
