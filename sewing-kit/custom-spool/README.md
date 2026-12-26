# Custom spool (beta)

![The custom spool, seen from the side and from above](images/custom-spool.png)

`custom-spool-v.1.0` is a 3D printable thread spool with a small bobbin built into its base. It lets a small tabletop bobbin winder fill a large spool without the spool wobbling.

> **Beta:** we have printed the spool in PLA+. It fits our winder well and spins as expected. How well the small thread hole grips is not confirmed yet. The design may still change, and winders differ, so print one and try it before making more.

## The problem

The winder has a short, thin spindle, and its lever has a finger that steadies a small bobbin by its middle. A large spool doesn't suit it:

- **The hole is too wide.** The large spool's hole is about 7.05 mm and the spindle is about 5.9 mm, so the spool can lean.
- **The spool is tall.** The spindle holds only the bottom 17 mm of a 55 mm spool, so a small lean at the base becomes a wobble at the top.
- **The finger has nothing to hold.** It is meant for the middle of a small bobbin.

## How the custom spool solves it

![Before and after, cut in half: a loose large spool leaning on the spindle, and the custom spool seated on it](images/how-it-works.png)

- **A closer fit on the spindle.** The bottom hole is meant to finish at 6.27 mm, and it covers the whole spindle.
- **A place for the finger.** The small bobbin at the base stays empty, so the lever's finger can rest in it. Thread goes only on the large part above.
- **One piece.** Nothing can slip or come apart while winding.
- **A thread hole.** A small hole in the middle flange narrows toward the core to pinch the end of the thread. Trim the tail short so it stays clear of the finger.
- **No supports.** The undersides of the flanges slope at 45 degrees, so it prints standing up.

| Size | mm |
|---|---|
| Overall height | 66.7 |
| Winding length, at the core | 43 |
| Large flanges | 19.5 across |
| Bottom flange | 20.2 across |
| Bottom hole, for the spindle | 6.27 (drawn 6.37, because holes print small) |
| Upper hole | 7.05 (drawn 7.15) |

## Photos

<!-- To add a photo, replace the matching file in the photos folder and keep its name. -->

| Printed spool | On the winder | Wound with thread |
|---|---|---|
| ![Printed spool](photos/1-printed-spool.jpg) | ![On the winder](photos/2-on-the-winder.jpg) | ![Wound with thread](photos/3-wound-with-thread.jpg) |

## Materials and printer settings

These are the settings saved in `custom-spool-v.1.0.3mf`.

| Setting | Value |
|---|---|
| Printer | Bambu Lab P2S, 0.4 mm nozzle |
| Material | Sunlu PLA+ 2.0 |
| Build plate | Textured PEI, 55 °C |
| Nozzle temperature | 220 °C |
| Layer height | 0.16 mm |
| Walls | 4 |
| Infill | 100%, zig-zag |
| Supports | None |
| Brim | 5 mm, outside only |
| Position | Standing up, small end on the plate |

**Check the hole after printing.** On an early test of a different spool, a hole drawn at 7.15 mm came out at 6.79 mm. If yours is too tight for the spindle, open it up slightly with a drill bit or enlarge it in the STEP file.

**Take care removing it.** The narrow neck above the bottom flange is the weakest spot. Let the plate cool, then free the base first instead of pulling on the top.

## Files

| File | Use it for |
|---|---|
| `custom-spool-v.1.0.stl` | Printing, in any slicer |
| `custom-spool-v.1.0.3mf` | Printing in Bambu Studio, with the settings above and five spools on the plate |
| `custom-spool-v.1.0.step` | Changing the design in FreeCAD, Fusion, Onshape, SolidWorks or other CAD programs |

## Other parts (beta)

![The other parts: bobbin with long pin, large bobbin, small bobbin, clamp and holder pin](images/other-parts.png)

These came from the same project and are in [`other-parts`](other-parts). None of these versions has a confirmed test print yet.

| Folder | What it is | Suggested print settings |
|---|---|---|
| `bobbin-long-pin` | Another fix for the wobble: a small bobbin with a long pin that holds an ordinary large spool. An earlier version in PETG gripped a spool well, but the neck broke on a print, so this one is thicker. `bottom-test-v3` is only the base, for a quick strength check. | PETG, standing up, no supports, 0.16 mm layers, 4 walls, 100% infill, 5 mm brim (none on the bottom test) |
| `large-bobbin` | A 55 mm thread spool. Print `bobbin-pla-test-v2-no-supports`. `snap-cap-bobbin` copies a spool with snap-shut caps, which would probably crack in PLA. | PLA+, sloped flange on top, no supports, 0.2 mm layers, 4 walls, 40% infill, brim |
| `small-bobbin` | A small bobbin, 20.2 mm across and 11.7 mm tall. | PLA+, flat, supports under the top flange, 4 walls, 100% infill |
| `bobbin-clamp` | Clips over the small bobbin. Clamps link to each other. | PETG, flat, no supports, 4 walls, 100% infill |
| `bobbin-holder-pin` | Joins the small bobbin to a large spool. It comes in light, medium and firm grip; start with medium. `original-pin-copy` is the original shape, which is looser. | PETG, lying flat, no supports, 0.16 mm layers, 4 walls, 100% infill |

The 3MF files in this folder don't carry their settings into Bambu Studio, so enter them by hand.

## License

These files are free for anyone to use, change, print and sell, with no credit needed. They are released under [CC0 1.0](../../LICENSE).
