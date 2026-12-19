# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.1 preview 4 for Windows — about 331 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.1-preview.4/ArmoredCombat-0.0.1-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Choose the named Windows ZIP under Assets. [Release notes, screenshots, checksum and limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.1-preview.4).

## Current preview

The stationary original T-26 blockout can now be inspected with a tank-centered 360-degree garage orbit and bounded wheel zoom. Test-range mouse response is faster after correcting multiplied input sensitivity. A simple original apron and workshop boundary close the previously exposed black background. The workbench, cabinet, crate, service barrel, training ramp and concrete barrier remain included.

All three targets compiled, eight automated camera/UI checks passed, and independent source review found no concrete defects. All 3,097 archive entries matched the Shipping extraction. The exact Shipping executable launched twice on Windows and exited through the menu with code 0 both times. Native input demonstrated full orbit, zoom limits, pitch extremes, menu access, scene travel, range mouse look, workshop pose restoration and F10 exclusion.

The recorded Firewall requests were traced to a Development diagnostic listener, which is removed locally. Unused online facilities are disabled in this preview. No new security prompt appeared during the two final Shipping launches.

**Input observations and performance issues remain open.** Some injected drags produced no visible turn; the cause is unresolved. Exact cursor restoration, sustained keyboard movement on this build, physical sensitivity, beyond-window capture and focus loss during a held drag remain unverified. Uneven frame pacing and the startup CSV profiler issue remain unresolved. Administrator-dependent graphics diagnosis is deferred. Testing is on one PC, owner playtesting and milestone approval remain pending, and this is still version 0.0.1.

Simple prototype art remains temporary. Grounded historical realism is the longer-term direction. Vehicle driving, aiming, shooting and multiplayer belong to later gameplay milestones.

## In development

The extended garage camera adds straight-overhead and safe low upward views. It is still being verified locally; the download above remains preview 4. The large editor compilation is complete and its failed file-locked links have been recovered. Build/cook integration and final in-game tests must finish before the next preview is published.

A project build guard now covers the whole pipeline with a cooperative engine lease, competing-use checks and shared-cache fingerprints. Independent source review and fixture checks passed; real-engine integration is in progress. External tools that ignore the lease can still interfere.

## Controls

Garage: left-drag over the scene to orbit, scroll to zoom, Esc for the placeholder menu. Enter test scene opens the inspection range: W/S forward/back, A/D sideways, E/Q up/down and mouse to look. Esc releases the pointer; Back resumes. Return to workshop restores the opening view. Exit closes the game. Settings is a placeholder.

## Project updates

Tested Windows downloads, release notes and accurate status are maintained here after verified changes. The native Unreal source and detailed development evidence are maintained locally. Release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the public repository snapshot, not the playable Windows build.

The previous top-down, three-wave browser arena has been retired. Its original source remains in Git history, and the browser entry displays a retirement notice. Earlier Windows previews remain available in release history.
