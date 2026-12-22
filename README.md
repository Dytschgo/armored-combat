# Armored Combat 0.0.3 Preview 7

[Download Preview 7 for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.3-preview.7/ArmoredCombat-0.0.3-Win64.zip)

Extract the entire ZIP into a new folder, run **Play.cmd** and choose **Test drive**.

### Orange gun indicator

- The moving orange circle now marks the first surface straight along the barrel. It ignores your own tank. When nothing is ahead, it marks a point 10 km away.
- The fixed crosshair still shows where you are aiming. When the gun has caught up on a clear shot, the circle settles on the crosshair.
- This changes the display only. Aiming, gun movement, camera and shots work as in Preview 6.

### Known limits

- The circle jumps between near and far surfaces when the barrel crosses an edge.
- It does not predict the impact. Shell drop, spread and vehicle movement still shift the shot.
- If something hides the marked surface from the camera, the circle appears over it.
- The circle can overlap the reload timer.
- Checked with automated tests. Mouse feel and frame rate on a display have not been tested. Stutter is a known open issue.

This is a single-player practice build. Stable remains 0.0.2.

### Windows ZIP verification

352,572,801 bytes, 3,528 files

SHA-256    c810586415cf9911c529ee3c78fb333726e48ab65b3cc257692b7aaa148676fc
