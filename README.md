# Armored Combat 0.0.4b

[Download Armored Combat 0.0.4b for Windows (64-bit)](https://github.com/Dytschgo/armored-combat/releases/download/v0.0.4b/ArmoredCombat-0.0.4b-Win64.zip)

Development build for testing. The stable version is 0.0.3.

Extract the entire ZIP into a new folder. Run **Play.cmd**.

### New: armour of the T-26 Model 1938

- The tank now has armour data: 52 plates with ID, thickness, material, inclination, joints and layers. It is separate from the picture.
- **Armour view, key N**, in the workshop and on the test drive. Off at every start. Colours show the thickness.
- Workshop: point at a plate. Test drive: hold **C** and look at the tank.
- The turret front was corrected. The front shield is now fixed to the turret and only the mask moves with the gun.
- Driving, aiming, shells and flight are unchanged.

| Region | Thickness |
|---|---|
| Vertical hull walls, superstructure | 15 mm, documented |
| Hull floor, engine louvres | 6 mm and 10 mm, documented |
| Hull roof and deck | 10 mm, secondary source |
| Conical turret walls | 15 mm, secondary source |
| Turret roof, hatches, front shield, gun mask | 10 to 15 mm, estimates |
| Cover strips, mask sides, guard under the barrel | unknown, and shown as unknown |

### Tests

- 189,000 random lines through the tank, compared with a separate calculation: same plates, none counted twice, none lost.
- Turret and mask follow the gun in every tested position.
- Damaged armour files are refused. All 0.0.4a checks were repeated.

### Known limits

- Lines exactly inside a flat plate and across a joint: 1 in 1,000 names both joined plates.
- Shots still do no damage. Penetration, ricochet, fragments and crew are not in this version.
- Inclinations come from a line drawing. No factory armour drawing was found.
- The hull sits about 4 cm higher than in the 1936 manual.
- Tested automatically, not yet by hand. Stutter is a known open issue.

### Sources

- P. Ievlev, Tank T-26, Voenizdat 1936, pp. 9 and 157
- [Tank T-26, service manual, Voenizdat 1940](https://djvu.online/file/eCSdnwamlltjf), pp. 33 to 37
- [Tekhnika i Vooruzhenie, 1993](https://armor.photos/Tanks/BeforeWWII/T26/tv1_93.php), turret plates
- A. Solyankin and others, table [quoted by Wikipedia](https://ru.wikipedia.org/wiki/%D0%A2-26)
- M. Kolomiets, T-26, hull and plate process
- [valka.cz, T-26 model 1938](https://www.valka.cz/T-26-model-1938-t85684), cross-check

### Windows ZIP verification

353,394,084 bytes, 3,548 files

SHA-256    11b86f51c0c9849928f18a9a6ebe535ffb4105c4ff87011f8948eaf6137c9e28

Built from private source checkpoint 9b2157cdb02e21cd674ddb88ad1001002501290d
