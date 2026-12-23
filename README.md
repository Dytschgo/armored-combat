# Armored Combat 0.0.4a

[Download Armored Combat 0.0.4a for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.4a/ArmoredCombat-0.0.4a-Win64.zip)

Development build for testing. The stable version is 0.0.3.

Extract the entire ZIP into a new folder. Run **Play.cmd** and choose **Test drive**, or run **Play-Physics.cmd** for the course with slopes and different surfaces.

### New: three shells

| Shell | Type | Mass | Muzzle speed | Fall at 500 m |
|---|---|---|---|---|
| B-240 | APHE | 1.425 kg | 760 m/s | 2.3 m |
| BR-240 | APHE-T, tracer | 1.43 kg | 760 m/s | 2.3 m |
| O-240 | HE-Frag | 2.135 kg | 335 m/s | 12.2 m |

- All shells use one flight simulation with gravity and air drag. It gives the same result at any frame rate.
- B-240 and BR-240 fly almost the same. BR-240 leaves a tracer, pale red against the daylight haze.
- 8 of each. The panel shows what is loaded, what comes next and what is left.
- A loaded shell has to be fired before another type goes in. Choosing another one during loading starts the 4 seconds again.
- The range dial of the sight now includes air drag. It uses the scale of the loaded shell. You still set it yourself.

### Controls

- **1, 2, 3** choose the next shell, **V** steps through them. You can change all four in the menu
- Left button fires, Space fires the machine gun
- Right button opens the sight, Page Up and Page Down set its range
- W, A, S, D drive, Left Shift brakes, Backspace resets and refills

### Known limits

- Shots do no damage. Penetration, explosions and fragments are not in this version.
- Masses and muzzle speeds are set. Air drag is an estimate, least certain for the two armour-piercing shells.
- Machine gun bullets still fly without air drag.
- The farthest target stands about 130 m from the start. There the O-240 falls about 0.8 m, the other two about 0.15 m.
- Tested automatically, not yet by hand.
- Stutter is a known open issue. No frame rate is promised.
- The sounds, sights and some gun values are provisional.

### Windows ZIP verification

353,070,805 bytes, 3,538 files

SHA-256    72a51851d248370a9d65a7c9c0d9eabad24c73e232d42380f736629e4c4f3719

Built from private source checkpoint 759d0fd3675d8ad9d91b1db8d73b9ae6a8e3fcbf
