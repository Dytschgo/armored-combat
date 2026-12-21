# Armored Combat 0.0.2 · First Drive

**[Download Armored Combat 0.0.2 for Windows (64-bit) · 352.5 MB](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.2/ArmoredCombat-0.0.2-Win64.zip)**

This is the final 0.0.2 release of First Drive. Drive the T-26 Model 1938, inspect it in the workshop and test the suspension on uneven ground. The game runs offline with one player-controlled tank.

### What changed since Preview 13

- The game reuses terrain queries and checks fewer nearby track positions when placing the road wheels. This reduces CPU work while preserving the driving model and suspension motion.
- The renderer keeps track of moving parts between frames and checks visibility as the camera moves.
- The vehicle model, controls and both driving courses carry over from Preview 13.

### How to play

1. Download **ArmoredCombat-0.0.2-Win64.zip** above. GitHub’s automatic source archives contain no playable game.
2. Extract the entire ZIP into a fresh folder on Windows. Keep the files together.
3. Open **Play.cmd** for the workshop and select **Test drive**. Turn around at the start and follow **SUSPENSION** to try the bumps.
4. Open **Play-Physics.cmd** instead for the proving ground with seven surfaces and two grades.

Use **W/S** for forward and reverse, **A/D** to steer, **Space** to brake, **R** to reset and **Esc** for Settings. In the workshop, drag with the left mouse button to orbit and scroll to zoom.

### Verification and known limits

Automated driving checks passed at 60 and 120 Hz. The packaged Windows executable reached the workshop and exited cleanly in a headless test. These checks cover simulation and startup. Sustained 120 FPS on reference hardware and physical input feel remain unverified.

Occasional frame-time spikes remain under investigation. Some close views of the leaf springs show small visual differences or overlaps. Historical fittings and terrain response are approximations. The tank can stop short of some obstacles on slopes.

**ZIP** · 352,461,374 bytes · 654,889,728 bytes extracted · 3,518 files

**SHA-256** `6e2f405296a530582f020b93d1709d52f13df8ec7a6e8d5f59f369c222416d54`

[Release page](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2) · [Previous preview](https://github.com/Dytschgo/armored-combat/releases/tag/v0.0.2-preview.13) · [All releases](https://github.com/Dytschgo/armored-combat/releases)
