# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.2 First Drive Preview for Windows — about 331 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2-preview.1/ArmoredCombat-0.0.2-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose **Test drive** in the workshop. [Release notes, screenshots, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.1).

## Current preview

**Handling correction in progress:** stationary A/D turning is not yet available in preview 1. The corrected build will be published after verification; the current download remains unchanged.

Drive the original refined T-26 in third person: accelerate, steer, brake, reverse and use automatic gears. The small original course has road, field and mud responses, a rise, barriers, boundaries and reset. The compact display shows speed, gear, surface and simulated time to the 110 m finish. The garage retains its tank-focused orbit and zoom.

The T-26 now has clearer turret, mantlet, bogie, fender, hatch and rear-deck details. It represents an intact vehicle; the museum references' damage and heavy corrosion were excluded. Historical variant, exact fittings and handling values remain provisional. Simple geometry and materials are temporary; grounded historical realism remains the longer-term direction.

## Controls

W accelerates forward. S brakes then reverses. A/D steer while moving. Space brakes. Move the mouse to look around the tank. R resets the vehicle, clock and chase view. Esc opens/resumes the menu; use Return to workshop or Exit there.

Garage: left-drag to orbit, scroll to zoom. Settings remains a placeholder. Crossing the outer amber boundary resets the driving course.

## Verification and limits

The guarded Editor, Development, Shipping, vehicle import, cook and staging passed. The initial source review passed. Subsequent owner feedback reproduced a handling issue: A/D alone cannot start a turn from rest. A 0.0.2 correction is in progress, covering stationary turning, turning load, reverse behavior and gearing. The current download still contains that issue. Automated checks covered surface transitions, automatic shifts, braking, reverse, turning, collision, reset and track contact. Tests at 30/60/120/144 updates per second produced the same simulated course time; these are not display-FPS measurements.

Packaged Development course/input checks and a 1,500-frame boot CSV recording exited normally. Native Shipping checks covered launch, course entry, mouse view, reset, menus and exit with code 0. All 3,097 ZIP files matched the pristine Shipping stage. The five release assets' server digests matched local files, and anonymous download access and the public checksum were verified.

**Physical held-key driving remains unverified.** Sustained movement passed through Unreal's injected bindings. The native desktop tool only sends instantaneous taps, which did not advance the timer. Please playtest W/S, A/D, Space and R on your keyboard, plus camera comfort and handling.

**Frame pacing remains unresolved.** Its owner-approved deferral extends through 0.0.2, with review before 0.0.3 and earlier reassessment if driving is disrupted. Further deferral requires a recorded reason and checkpoint. No performance-fix or final FPS-target claim is made. Testing is on one Windows PC; extended physical-input edge cases remain unverified.

Tracks and suspension are static visual assemblies over an analytical prototype surface. No aiming, firing, combat, sound, multiplayer or progression is included. Owner playtesting and milestone acceptance are pending. No 0.0.3 work has begun.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. Native Unreal source and private planning/evidence remain local. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down browser arena has been retired; it is unrelated to this game's approved gameplay. Its original source remains in Git history. Earlier Windows previews are preserved in release history.
