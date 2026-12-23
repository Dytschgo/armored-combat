# Armored Combat 0.0.4b Preview 3

[Download Armored Combat 0.0.4b Preview 3 for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.4b-preview.3/ArmoredCombat-0.0.4b-Win64.zip)

Development build for testing. The stable version is 0.0.3.

Extract the entire ZIP into a new folder. Run **Play.cmd**.

The ZIP has the same file name as the earlier 0.0.4b builds, and the game still shows 0.0.4b. Keep them in separate folders.

### Changed: turret roof and hatches

- Both hatch lids are now solid parts in the shape you see. Before, flat shots could pass under the round lid, and the rectangular lid stuck out at its corners.
- Both hatches now have a rim, with its own armour data.
- The ventilation cap over the gun is now a part of its own.
- The roof is open under the lids and the cap. At the edge of a hatch, lid, rim and roof each count once.
- The upper edge of the turret side walls moved by up to 0.15 mm to meet the roof.
- Driving, aiming, shells and the look of the tank are unchanged.

### Worth trying

- Press **N** in the workshop for the armour view. Point at the lids, rims, ventilation cap and roof from several sides. The panel lists every layer at that point.
- On the test drive, press **N**, hold **C** and look at the turret.

### Tests

- 14,751 lines over the turret roof from above, flat and below: no gaps, no wrong hits, no double layers.
- 273,000 lines through the whole tank against a separate calculation: no wrong answers.
- Ten camera views, two with the turret turned: right part and layers in each.
- All 48 automatic game checks passed.

### Known limits

- Roof, lids, rims and cap are set to 10 mm. That is an estimate. The size of two openings, the steel of the rims and how the round rim is fixed are estimates too.
- Near the bend in the roof, armour and picture differ by up to 3.4 mm.
- Hinges, handles, periscopes and the signal opening have no armour of their own.
- Armour queries take longer than in Preview 2. Only the armour view uses them so far.
- A line along one plate that ends at another can count once or twice. The turret front counts twice beside the shield flange.
- Shots still do no damage. Penetration, ricochet, fragments and crew are not in this version.
- Tested automatically, not yet by hand. Stutter is a known open issue.

### Sources

- [Tank T-26, service manual, Voenizdat 1940](https://djvu.online/file/eCSdnwamlltjf), hatches, port rim and ventilation cap
- A. Solyankin and others, table [quoted by Wikipedia](https://ru.wikipedia.org/wiki/%D0%A2-26), 10 mm roof
- [War Thunder Wiki, T-26 mod. 1939](https://wiki.warthunder.com/7785-t-26-mod-1939-workhorse-of-the-red-army), 10 mm turret roof

### Windows ZIP verification

353,443,525 bytes, 3,548 files

SHA-256    78b171ac8e753d04b914f229507239e8bc5c0581ac2b82cfe6d70a7e3b6d1bb5
