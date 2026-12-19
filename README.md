# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 First Drive Preview for Windows — about 331 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.3/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, screenshots, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.3).

## Current preview

**The T-26 Model 1938 correction is implemented locally, and headless Development verification passed.** Historical research informed the vertical-sided upper hull, retained conical turret and revised roof, shield and stowage details. Independent source review, guarded builds, geometry checks and eleven packaged Development scenarios passed; all 3,147 candidate ZIP files matched Shipping. The rebuilt Development game completed 17 ordered headless steps in 29.8 seconds and exited normally, without Computer Use or an observed native window. Tests checked live movement, wheel/cleat transforms, body support, pause, reset, collision and scene transitions; four-rate regressions, live runs at configured caps of 30/60/120/144 and 19 launcher assertions also passed. The live runs matched simulated finish time and stopping position; the caps are not measured FPS. No supported bounded unattended exit route was identified for the existing Shipping build, so it was not launched. These results do not verify rendering, hardware input/focus, Shipping lifecycle or graphics performance. The original Shipping ZIP and preview 3 public download remain unchanged. Exact fittings and running-gear proportions remain provisional.

**Preview 3 adds moving tracks and wheels within 0.0.2.** Road wheels, return rollers, sprockets, idlers and raised tread segments follow actual signed left/right travel. The braked inside track stays still during a tight turn. Pause freezes animation and reset restores the initial pose. Detailed suspension articulation and tracks conforming to bumps remain deferred.

**The T-26 movement correction is retained.** A/D alone now initiates a tight powered turn around the braked inside track. Moving turns lose speed, reverse steering follows travel direction, and the provisional configuration has five forward gears with a 3 km/h reverse limit.

Drive the original refined T-26 in third person: accelerate, turn from rest, steer while moving, brake, reverse and use automatic gears. The small original course has road, field and mud responses, a rise, barriers, boundaries and reset. The compact display shows speed, gear, surface and simulated time to the 110 m finish. The garage retains its tank-focused orbit and zoom.

The T-26 now has clearer turret, mantlet, bogie, fender, hatch and rear-deck details. It represents an intact vehicle; the museum references' damage and heavy corrosion were excluded. Historical variant, exact fittings and handling values remain provisional. Simple geometry and materials are temporary; grounded historical realism remains the longer-term direction.

## Controls

W accelerates forward. S brakes then reverses. A/D initiate tight turns from rest and steer while moving. Space brakes and holds against throttle or steering. Move the mouse to look around the tank. R resets the vehicle, clock and chase view. Esc opens/resumes the menu; use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the driving course.

## Verification and limits

The original A/D-from-rest failure remains corrected. Independent running-gear review found an end-wheel speed mismatch; it was corrected with a regression that failed before and passed afterward. Guarded Editor, Development, Shipping and cook passed. Geometry sweeps checked the new original moving parts. Model checks at 30/60/120/144 update rates preserve the handling and course time; these are not display-FPS measurements.

Eleven packaged Development scenarios covered movement, forward/reverse track animation, the stopped inside track, braking, reset, pause and boot CSV recording. Native Shipping checks covered Workshop/orbit, Settings, F10 exclusion, course entry, mouse look, reset at rest, pause/resume, return and normal Exit with code 0. No security prompt obstructed the final run. Instant W/D taps did not demonstrate movement: sustained hardware driving, moving gear in Shipping, reset from displacement and held-key focus transitions remain unverified. Motion evidence is from packaged Development.

All 3,129 ZIP files matched pristine Shipping. The release includes actual game captures, notes and a checksum. Earlier previews are preserved.

**Initial owner handling feedback is positive.** After the movement correction, the owner reported that the handling feels good. Automated sustained-input checks use Unreal's injected bindings; exhaustive hardware-key and focus-transition coverage remains open. Milestone acceptance and approval for the proposed 0.0.3 aiming/firing/sound scope are still pending.

**Frame pacing remains unresolved.** Its owner-approved deferral extends through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC; extended physical-input edge cases remain unverified.

Tracks now move around rigid loops with fixed wheel centres over an analytical prototype surface; detailed suspension and dynamic track conformity are deferred. Repeated tread patterns can alias at speed. No aiming, firing, combat, sound, multiplayer or progression is included. Owner playtesting and milestone acceptance are pending. No 0.0.3 work has begun.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. Native Unreal source and private planning/evidence remain local. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down browser arena has been retired; it is unrelated to this game's approved gameplay. Its original source remains in Git history. Earlier Windows previews are preserved in release history.
