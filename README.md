# Armored Combat 0.0.4b Preview 4

[Download Armored Combat 0.0.4b Preview 4 for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.4b-preview.4/ArmoredCombat-0.0.4b-Win64.zip)

Development build for testing. The stable version is 0.0.3.

Extract the entire ZIP into a new folder. Run **Play.cmd**. Play-Physics.cmd opens the course with seven surfaces.

The ZIP has the same file name as the earlier 0.0.4b builds, and the game still shows 0.0.4b. Keep them in separate folders.

### New: provisional sounds

**These sounds are generated interpretations, not recordings of a T-26.** The game says so in the menu and in the workshop. They can be replaced later.

- Engine, tracks, gearbox and gear changes, suspension on rough ground, brakes, and the ground: firm, loose or wet.
- Turret handwheel, and the inside of the tank in the gun sight.
- Each cannon and machine gun shot, the steps of reloading, the breech, hits on steel and earth, quiet surroundings.
- They follow the real state of the tank. The menu silences them. A reset cuts off shots and knocks, and the engine idles on. The old test tones are gone.

### New: tracks, wheels, suspension and mudguards

- The armour view (**N**) shows them in grey. Point at one for its name, material and everything behind it. They are not armour.

### New: how sure each armour value is

- All 55 plates have a thickness and a class: 22 Verified, 21 Inferred, 12 Provisional, with the reason and evidence.
- Every value is in the text file `armour.json` and can be corrected without a new build.

Driving, aiming and shells are unchanged.

### Worth trying

- Drive off, change gears, brake hard, turn on the spot and cross the ridges behind the start.
- Turn the turret, switch to the sight, fire both guns, then open the menu during a shot.
- Is anything too loud, too quiet or annoying after a few minutes?

### Tests

- Every sound was recorded alone and in the mix inside the packaged game: right sound, right moment, no clicks, no clipping.
- All 55 automatic game checks passed, plus an independent review.

### Known limits

- Nobody has listened to the sounds in the game yet, only measured them. Balance and character need your ears.
- Which recording fits which ground was chosen by measurement. Single knocks in the track and brake loops can still repeat audibly.
- A braked inside track in a turn has no brake sound of its own.
- Nose roof and engine deck are set to 6 mm by deduction. One table can be read as 10 mm. Sheet thickness of the mudguards is unknown.
- Shots do no damage. Penetration, ricochet, fragments and crew are not in this version.
- Not yet played by hand. Stutter is a known open issue.

### Windows ZIP verification

357,955,036 bytes, 3,616 files

SHA-256    ffbf96ae00f7fbc1f0f0fa69a3c8274d0b492f04b19ebf141f65f30875f89e68
