# Armored Combat 0.0.3 Preview 9

[Download Preview 9 for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.3-preview.9/ArmoredCombat-0.0.3-Win64.zip)

Extract the entire ZIP into a new folder. Run **Play.cmd** and choose **Test drive**, or run **Play-Physics.cmd** for the course with slopes and different surfaces.

### Engine sound

- The tank now has an engine sound. It idles at rest, rises and falls with engine speed through the gears, and gets louder when the engine pulls.
- It comes from the rear of the tank and fades with distance.
- It drops briefly while the guns fire, so you can hear both.
- The sounds are temporary. They are not a recorded T-26.
- The garage is silent. The engine starts with **Test drive**. The game also goes silent when you switch to another window.

### Changing between forward and reverse

- Hold S while driving forward: the tank brakes to a stop, stands for one second with the brakes on, then reverses. W does the same while reversing.
- Let go before it moves and it stays where it is, also on slopes.
- Starting from rest is still immediate.

### Known limits

- After you let go at a standstill, pressing S again counts as a normal start, so it moves at once.
- If the ground is too slippery and the tank slides, it changes gear only after it has stopped for a full second.
- Checked with automated tests, including a recording of the sound the game sends to Windows. Nobody has listened to it yet, and driving feel and frame rate on a display have not been tested. Stutter is a known open issue.

This is a single-player practice build. Stable remains 0.0.2.

### Windows ZIP verification

353,018,225 bytes, 3,534 files

SHA-256    b741dbe3543ebcd0795b7a65bf80c574dd1bf46081ce6b9d7871413ef69c024c
