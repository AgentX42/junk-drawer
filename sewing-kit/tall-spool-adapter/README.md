# Tall spool adapter v1.0

![The adapter on its own, and holding a large spool](images/tall-spool-adapter.png)

`tall-spool-adapter-v.1.0` is a 3D printable adapter that holds a large thread spool steady on a small tabletop bobbin winder. It is a small bobbin with a long, springy pin on top. The spool slides over the pin, you wind it, and then you take it off and use the adapter again.

**Testing so far:** the grip and the fit on the spindle worked on earlier prints. The only change since then is a thicker base, and we haven't printed that exact version yet. See [What we tested](#what-we-tested).

## The problem

The winder has a short, thin spindle, and its lever has a finger that steadies a small bobbin by its middle. A large spool doesn't suit it:

- **The hole is too wide.** The large spool's hole is about 7.05 mm and the spindle is about 5.9 mm, so the spool can lean.
- **The spool is tall.** The spindle holds only the bottom 17 mm of a 55 mm spool, so a small lean at the base becomes a wobble at the top.
- **The finger has nothing to hold.** It is meant for the middle of a small bobbin.

We wanted to keep using the spools we already had, so the adapter fits inside them.

## How the adapter solves it

![Before and after, cut in half: a loose large spool leaning on the spindle, and the same spool held upright by the adapter](images/how-it-works.png)

- **A closer fit on the spindle.** The hole in the base is sized for the winder's spindle.
- **Support along the whole spool.** The pin runs right through it, not just the bottom 17 mm.
- **Springy ribs.** They squeeze in as the spool goes on and press against the inside of its hole, so it holds but still comes off.
- **A place for the finger.** The small bobbin at the base stays empty, so the lever's finger can rest in it.
- **No supports.** The underside of the upper flange slopes at 45 degrees, so it prints standing up. The four small windows in the slope leave room for the wire on the winder's spindle.

| Size | mm |
|---|---|
| Overall height | 78.7 |
| Pin | 58.5 long, 6.7 across |
| Ribs at their widest | 7.9 as drawn |
| Fits spools with a hole of about | 7.05 |
| Spindle hole | 6.15 as drawn, for a 5.8 to 5.9 spindle |
| Bottom flange | 20.2 across, 2 thick |
| Neck | 10.4 across |

## What we tested

| Version | Printed? | Result |
|---|---|---|
| First | Yes, in PETG | The base fit the spindle and held well. The spool slipped off too easily. |
| Second, with a firmer grip | Yes | It held the spool well and wasn't too hard to remove. The thin neck above the base broke easily. |
| **This one**, with a thicker neck and base | Not yet | The grip, pin and spindle hole are unchanged. Still to check: the neck's strength, and whether the lever's finger works against the wider neck. |

## Photos

<!-- To add a photo, replace the matching file in the images folder and keep its name. -->

| Printed adapter | With a spool | On the winder |
|---|---|---|
| ![Printed adapter](images/1-printed-adapter.jpg) | ![With a spool](images/2-with-a-spool.jpg) | ![On the winder](images/3-on-the-winder.jpg) |

## Materials and printer settings

We use a Bambu Lab P2S and PETG, which bends without cracking more easily than PLA. These are the settings we suggest for this version. They have not been tried on it yet.

| Setting | Value |
|---|---|
| Nozzle | 0.4 mm |
| Material | PETG |
| Temperatures | Your filament's usual PETG profile |
| Layer height | 0.16 mm |
| Walls | 4 |
| Infill | 100% |
| Supports | None |
| Brim | 5 mm, outside only |
| Position | Standing up, base on the plate |

**The fit depends on your printer.** On ours, ribs drawn at 7.5 mm came out at 7.02 mm, and this design allows for that. If your printer runs closer to size, the grip will be tighter. Try a spool gently, and make the ribs or the spindle hole a little smaller or larger in the STEP file if needed.

**Take care removing it.** PETG can stick hard to the plate. Let it cool, then free the base first instead of pulling on the pin.

## Files

| File | Use it for |
|---|---|
| `tall-spool-adapter-v.1.0.stl` | Printing, in any slicer |
| `tall-spool-adapter-v.1.0.3mf` | Printing in a slicer that reads 3MF. Bambu Studio loads only the shape, so enter the settings above by hand. |
| `tall-spool-adapter-v.1.0.step` | Changing the design in FreeCAD, Fusion, Onshape, SolidWorks or other CAD programs |

If you'd rather print the spool and base as one piece, see the [custom spool](../custom-spool).

## License

These files are free for anyone to use, change, print and sell, with no credit needed. They are released under [CC0 1.0](../../LICENSE).
