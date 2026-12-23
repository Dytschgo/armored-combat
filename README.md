# Armored Combat 0.0.4b Preview 2

[Download Armored Combat 0.0.4b Preview 2 for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.4b-preview.2/ArmoredCombat-0.0.4b-Win64.zip)

Development build for testing. The stable version is 0.0.3.

Extract the entire ZIP into a new folder. Run **Play.cmd**.

The ZIP has the same file name as the first 0.0.4b, and the game still shows 0.0.4b. Keep the two in separate folders.

### Changed: armour hits across a seam

- When a line of fire runs exactly inside a flat armour surface and crosses the seam between two joined plates, that place now counts as one hit. The first 0.0.4b could count it twice.
- Separate armour layers still count separately. So do the way in and the way out.
- Each armour hit is now marked internally as passing through, grazing or lying in the plate. Nothing in the game uses this yet.
- **You will not see a difference while playing.** Armour shapes, thicknesses, driving, aiming, shells and the armour view are unchanged.

### Worth trying

- Armour view: key **N**. In the workshop, point at a plate. On the test drive, hold **C** and look at the tank.
- Driving, aiming and firing should feel the same as in the first 0.0.4b.

### Tests

- 231,000 earlier test lines repeated: 90 wrong answers corrected, all others identical.
- A new separate calculation finds no wrong hits in 222,000 lines through the tank. For 112 of them it cannot tell whether one or two hits is right.
- All automatic game checks were repeated and passed.

### Known limits

- A line that runs along one plate and ends at the edge of another still counts both. This is about 7% of lines aimed exactly along a face, and practically never an ordinary shot. The first 0.0.4b notes gave too low a number.
- An armour query takes slightly longer than before, about 7 millionths of a second for an ordinary line.
- Shots still do no damage. Penetration, ricochet, fragments and crew are not in this version.
- Some thicknesses are estimates or unknown, as listed for the first 0.0.4b.
- Tested automatically, not yet by hand. Stutter is a known open issue.

### Source

- [Woop, Benthin and Wald, Watertight Ray/Triangle Intersection, 2013](https://jcgt.org/published/0002/01/05/)

### Windows ZIP verification

353,411,270 bytes, 3,548 files

SHA-256    747fe6091dde68e3aa1e021508df9478a386585b3472052697a6875da48676f3
