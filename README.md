# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.1 preview 5 for Windows — about 331 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.1-preview.5/ArmoredCombat-0.0.1-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose the named Windows ZIP under Assets. [Release notes, screenshots, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.1-preview.5).

## Current preview

The stationary original T-26 blockout can be inspected from straight overhead or from a low upward angle beside the vehicle. Yaw remains stable through the overhead position. Floor, hull, roof and nearby-object clearance constrain the camera; zooming recomputes the low-angle limit. Full horizontal orbit, wheel zoom and the corrected inspection mouse sensitivity remain included.

The original workbench, cabinet, crate, service barrel, training ramp and concrete barrier remain included. Simple prototype art is temporary; grounded historical realism is the longer-term direction. Vehicle driving, aiming, shooting and multiplayer belong to later milestones.

The guarded Editor, Development, Shipping, cook and staging pipeline passed. Eight automated camera/UI steps, ten rendered-view projections and full-orbit collision suites passed. Source review found no blocking defect. All 3,097 ZIP entries independently matched the extraction. Both exact-hash Shipping launches exited through the menu with code 0. Native input demonstrated overhead and low views, rotation at the pole, departure on the same side, zoom, Settings, scene travel, mouse look, pose restoration and F10 exclusion. No security prompt appeared.

**Input observations and performance issues remain open.** Three injected drags produced no visible turn; the cause is unresolved. Physical feel, sustained held input, beyond-window capture and exact cursor restoration remain unverified. Close zoom can crop the vehicle, and the ceiling limits overhead camera height. Frame pacing remains unresolved under its approved deferral. The Development startup-CSV shutdown failure is corrected for the tested direct Windows launch: threaded recording remains enabled, six corrected runs exited normally, and independent review passed. Administrator-dependent diagnosis remains deferred. The owner reported a successful short camera playtest and has now accepted 0.0.1 with these disclosed limits. Testing is on one PC; this download remains the 0.0.1 foundation build.

The frame-pacing investigation has an explicit deferral through 0.0.2, with review before 0.0.3. Further deferral is permitted if needed with a recorded reason and next checkpoint; reassess sooner if playability suffers. The issue remains open and the original performance evidence is preserved. The startup-CSV issue has since been corrected within the documented Development scope. The owner has separately approved 0.0.2 First drive: the existing T-26, third-person driving, automatic gears, road/field/mud responses, a small test course with reset, and driving telemetry. Implementation has started; no driving build has yet passed review or been released. Aiming, firing, sound and later milestones remain outside the current scope. Owner review is required before 0.0.3.

Build tooling now guards the whole pipeline against cooperating overlap and detects unexpected shared-PCH changes. Independent source review, 37 fixture checks and real-engine integration passed. External commands that ignore the lease can still interfere.

## Controls

Garage: left-drag over the scene to orbit, scroll to zoom. Drag down to rise overhead and up to descend beside the vehicle; horizontal dragging turns the overhead view. Esc opens the placeholder menu.

Enter test scene opens the inspection range: W/S forward/back, A/D sideways, E/Q up/down and mouse to look. Esc releases the pointer; Back resumes. Return to workshop restores the opening view. Exit closes the game. Settings is a placeholder.

The public Shipping ZIP is unchanged; no new download is required for this Development-only diagnostic correction.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. Native Unreal source and detailed evidence remain local. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down, three-wave browser arena has been retired. Its original source remains in Git history, and the browser entry displays a retirement notice. Earlier Windows previews remain available in release history.
