# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 First Drive Preview for Windows — about 331 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.2/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, screenshots, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.2).

## Current preview

**Basic running-gear animation is implemented locally within 0.0.2; the new download is held for final native verification.** Moving tracks, road wheels, return rollers, sprockets and idlers follow actual left/right travel, including a stopped inside track during a tight turn. Guarded builds, geometry checks and eleven packaged Development scenarios passed; all 3,129 candidate ZIP files matched Shipping. A Windows Security dialog naming Microsoft .NET Host blocked final native interaction; it has not been attributed to the game. The current preview 2 download still uses static running-gear visuals. Detailed suspension articulation and 0.0.3 remain outside this approval.

**Preview 2 includes the T-26 movement correction.** A/D alone now initiates a tight powered turn around the braked inside track. Moving turns lose speed, reverse steering follows travel direction, and the provisional configuration has five forward gears with a 3 km/h reverse limit.

Drive the original refined T-26 in third person: accelerate, turn from rest, steer while moving, brake, reverse and use automatic gears. The small original course has road, field and mud responses, a rise, barriers, boundaries and reset. The compact display shows speed, gear, surface and simulated time to the 110 m finish. The garage retains its tank-focused orbit and zoom.

The T-26 now has clearer turret, mantlet, bogie, fender, hatch and rear-deck details. It represents an intact vehicle; the museum references' damage and heavy corrosion were excluded. Historical variant, exact fittings and handling values remain provisional. Simple geometry and materials are temporary; grounded historical realism remains the longer-term direction.

## Controls

W accelerates forward. S brakes then reverses. A/D initiate tight turns from rest and steer while moving. Space brakes and holds against throttle or steering. Move the mouse to look around the tank. R resets the vehicle, clock and chase view. Esc opens/resumes the menu; use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the driving course.

## Verification and limits

The original A/D-from-rest failure is corrected in preview 2. Independent review found no blocking movement defect in the correction. Guarded Editor, Development, Shipping, cook and staging passed; the existing original vehicle assets were reused. Automated checks covered surface transitions, automatic shifts, braking, reverse, turning, collision, reset and track contact. Tests at 30/60/120/144 updates per second produced the same simulated course time; these are not display-FPS measurements.

Packaged Development course/input checks and a 1,500-frame boot CSV recording exited normally. Native Shipping checks covered launch, course entry, mouse view, reset, menus and exit with code 0. All 3,097 ZIP files matched the pristine Shipping stage. The five release assets' server digests matched local files, and anonymous download access and the public checksum were verified.

**Initial owner handling feedback is positive.** After the movement correction, the owner reported that the handling feels good. Automated sustained-input checks use Unreal's injected bindings; exhaustive hardware-key and focus-transition coverage remains open. Milestone acceptance and approval for the proposed 0.0.3 aiming/firing/sound scope are still pending.

**Frame pacing remains unresolved.** Its owner-approved deferral extends through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC; extended physical-input edge cases remain unverified.

Tracks and suspension are static visual assemblies over an analytical prototype surface. No aiming, firing, combat, sound, multiplayer or progression is included. Owner playtesting and milestone acceptance are pending. No 0.0.3 work has begun.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. Native Unreal source and private planning/evidence remain local. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down browser arena has been retired; it is unrelated to this game's approved gameplay. Its original source remains in Git history. Earlier Windows previews are preserved in release history.
