# Armored Combat

An independent standalone Windows PC game, built with Unreal Engine 5.9 and C++. The name is provisional.

## Download and play

**[Download 0.0.1 preview 3 for Windows — about 332 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.1-preview.3/ArmoredCombat-0.0.1-Win64.zip)**

Extract the entire ZIP into a fresh folder and open **Play.cmd**. Keep all extracted files together. Unreal Editor and T3 Code are unnecessary. Select the named Windows ZIP under Assets. [Release notes, screenshots, checksum and known limitations](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.1-preview.3).

## Current preview

The workshop contains an original stationary T-26 blockout, workbench, tool cabinet, crate and service barrel. The test environment includes a ramp and concrete barrier with camera collision. Vehicle driving, aiming, shooting and multiplayer belong to later gameplay milestones. Simple geometry and materials serve the current prototype, with grounded historical realism as the longer-term art direction.

All three targets compiled. Mesh scale, pivots, materials and camera collision passed automated checks. Packaged Development navigation, restart and exit checks passed, and all 3,105 ZIP entries matched the Shipping extraction.

**Shipping-native navigation, F10 and normal exit checks are deferred.** The Shipping workshop rendered behind a Windows Firewall prompt. The owner has deferred Windows-dependent checks to a later combined session. Uneven frame pacing and the startup CSV profiler issue remain unresolved. These limitations are listed in the release notes. Milestone review is pending.

The recorded Firewall requests were traced to a Development diagnostic listener, despite the dialog appearing over the Shipping game. A local fix removed that listener; two Development regression runs exited normally with no observed network endpoints or new matching Firewall events. Existing dialogs still require manual dismissal. This fix is not included in the preview 3 download.

A newer local foundation candidate adds faster mouse response, tank-centered 360-degree left-drag rotation, wheel zoom and a completed background beyond the open workshop bay. All three targets compiled, eight automated camera/UI checks passed, independent source review found no concrete defects, and all 3,097 archive entries matched the extraction. Direct mouse feel, native capture/focus recovery and the final Shipping launch/navigation/exit remain unverified. The candidate is being held locally until those checks are completed; the public download above remains preview 3. The frame-pacing issue remains unresolved.

## Controls

Choose Enter test scene. W/S moves forward/back, A/D sideways, E/Q up/down and mouse moves the view. Esc opens the placeholder menu and releases the pointer. Back resumes, Return to workshop returns to the garage and Exit closes the game. Settings is a placeholder.

## Project updates

Tested Windows downloads, release notes and current status are maintained here after verified changes. The native Unreal source and detailed development evidence are maintained locally. The release notes identify the game source checkpoint. GitHub's automatic Source code archives contain the repository snapshot.

The previous top-down, three-wave browser arena has been retired. Its original source remains in Git history, and the browser entry displays a retirement notice. Earlier Windows previews are available in release history.
