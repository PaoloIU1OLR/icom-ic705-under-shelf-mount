# IC-705 Under-Shelf Swivel Mount – by IU1OLR

3D printable swivel and tilt mount that hangs an **Icom IC-705** (IC705) ham radio transceiver under a wooden shelf.

Inspired by the [IC-705 Swivel Mount by Ramus Labs](https://shop.ramuslabs.com/radio-mounts/ic705-swivel-mount/).

🇮🇹 [Versione italiana](README.it.md)

![IC-705 mount under a shelf](images/hero.png)

> [!WARNING]
> **Work in progress – not yet tested with the radio.**
> The current cradle has not been printed and checked on a real IC-705 yet. Its depth, front lip and tripod slot are based on estimates. Print the fit gauge and measure your radio first. Strength has only been estimated by computer simulation.

## Features

- 360° swivel, tilt designed for 45° up and down
- Radio held by a front lip and its 1/4"-20 tripod thread
- Ventilation openings behind the radio
- Six printed parts, no supports, sized for a Bambu Lab A1 mini (180 × 180 mm bed)
- Standard hardware, no threaded inserts

| Rear view | Without radio | Exploded view |
|---|---|---|
| ![Rear view](images/back.png) | ![Mount without radio](images/mount.png) | ![Exploded view](images/exploded.png) |

## Files

| Folder | Content |
|---|---|
| [`3mf/`](3mf) | Print files, with walls and infill already set for each part |
| [`stl/`](stl) | Meshes for any slicer, without settings |
| [`step/`](step) | CAD files, for editing |

[`3mf/ic705-mount-all-parts.3mf`](3mf/ic705-mount-all-parts.3mf) has all six parts, laid out for three A1 mini plates. If your slicer places them differently, arrange them again without auto-rotation. [`3mf/cradle-fit-gauge.3mf`](3mf/cradle-fit-gauge.3mf) is a thin slice of the cradle (about 26 g) for checking the fit. It must not hold the radio.

## Print settings

![Printed parts](images/parts.png)

| Part | Qty | Walls | Infill | Side on the bed |
|---|---|---|---|---|
| Base | 1 | 6 | 100% | Shelf side (hex pocket) down |
| Yoke | 1 | 6 | 80% | Upside down, arms pointing up |
| Cradle | 1 | 6 | 70% | On its side |
| Knob | 3 | 6 | 100% | Flat face down, hex pocket up |

- **Material:** PETG, about 860 g in total, of which about 520 g for the cradle
- **Layer height:** 0.2 mm
- **Supports:** off. Bambu Studio may warn about a floating cantilever on the cradle: it comes from short bridges at the slot and nut pocket
- Choose your own printer and filament profile. The 3MF files set only walls, infill, infill pattern and layer height
- STL files have no settings: enter the values above by hand

## Hardware

| Item | Qty |
|---|---|
| M8 × 40 hex bolt, fully threaded (DIN 933) | 3 |
| M8 nylon lock nut (DIN 985) | 3 |
| M8 large washer, 24 mm outside diameter (DIN 9021) | 3 |
| 4 × 20 mm countersunk wood screw | 4 |
| 1/4"-20 UNC × 3/4" thumbscrew | 1 |
| Washer for the 1/4" screw, 18 mm outside diameter, about 1.6 mm thick | 1 |

You also need instant glue, a 2.5 mm wood drill bit and a screwdriver. The shelf must be sound wood, at least 16 mm thick.

## Before printing the cradle

1. Print the fit gauge and push the radio all the way back in it. The lip must sit **in front of** the front panel without covering the keys.
2. Measure from the back support to the centre of the tripod hole: the slot accepts 27 to 47 mm.
3. The cradle is drawn for a depth of 92 mm, front panel included and knobs excluded.

## Assembly

1. Glue two bolts into two knobs by the edge of the head, and one lock nut into the third knob. Keep glue off the threads.
2. Push the other two lock nuts into the cradle, nylon ring towards the centre, and glue their edges.
3. Put the third bolt into the base. Its head must not stick out on the shelf side.
4. Mark the four holes, drill 2.5 mm pilot holes 12 mm deep, and screw the base under the shelf. Wear eye protection.
5. Fit the yoke, a washer and the knob with the nut. **At least one full thread must show past the nylon ring.**
6. Fit the cradle with a washer and a knob on each side. Tighten all knobs by hand only.
7. Before fitting the radio, hang about 5 kg from the cradle for 10 minutes, keeping clear below. Stop if anything cracks, opens or loosens.
8. Lift the radio over the lip, push it back and lower it. Tighten the 1/4" screw with your fingers only. If it bottoms out before it is tight, add a washer.

## Safety

- Hold the radio whenever you loosen a knob, and check the knobs regularly.
- Leave slack in the cables and don't keep turning the mount the same way: there is no rotation stop.
- Keep the rear openings clear and stop transmitting if the radio gets very hot.
- This is an amateur project, provided as is. Have someone qualified check it before hanging a radio from it. You use it at your own risk.

## License

© 2026 IU1OLR. Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may share and adapt these files for non-commercial use, crediting IU1OLR and keeping the same license. See [LICENSE](LICENSE).

## Credits

Designed for IU1OLR with the help of Claude (Anthropic). The idea was inspired by the [IC-705 Swivel Mount by Ramus Labs](https://shop.ramuslabs.com/radio-mounts/ic705-swivel-mount/). This model was drawn from scratch and does not use their files.

Independent project, not affiliated with or endorsed by Icom or Ramus Labs. Icom and IC-705 are names of their respective owner, used only to show compatibility.
