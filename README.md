# Armored Combat 0.0.3 Preview 8

[Download Preview 8 for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.3-preview.8/ArmoredCombat-0.0.3-Win64.zip)

Extract the entire ZIP into a new folder. Run **Play.cmd** and choose **Test drive**, or run **Play-Physics.cmd** for the course with slopes and different surfaces.

### Slowing down when you let go of W or S

- The tank no longer rolls on for so long. The engine now drags through the gears, and a light brake assist helps.
- From top speed on asphalt it stops in about 33 m instead of 105 m. It stops sooner on soft ground.
- To change the assist, press Escape and find **Brake assist when coasting**: Off, Light, Standard or Strong. Standard is the default. Off leaves only the engine and the ground, about 67 m on asphalt.

### Holding on slopes

- When the tank stands still and you press nothing, it holds its own brakes. It stays put facing up or down the 20% and 26% slopes.
- W, S, A or D releases the brakes at once.
- If the ground is too slippery, the tank slides. It holds again once it has grip.
- Left Shift still brakes hardest.

### Known limits

- The hold starts only once the tank has stopped. If it is already rolling downhill, stop it with Left Shift.
- The tank does not slide sideways on a cross slope.
- Checked with automated tests. Driving feel and frame rate on a display have not been tested. Stutter is a known open issue.

This is a single-player practice build. Stable remains 0.0.2.

### Windows ZIP verification

352,584,538 bytes, 3,528 files

SHA-256    cc67a50471763e77626e2b4a12b39f783e2fe103d4c3a95cd39bf52a3895f07b
