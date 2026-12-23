# USB battery frame: design

A sleeve a small USB battery slides into. One shape, printed twice and pinned together.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/battery_frame.scad`:

```text
A LEGO frame round the USB battery (models/usb_battery.stl, the user's
"USB Battery Holder.stl": a rounded box 103 x 27.25 x 25.25) that the
battery slips into, with pin holes on every face so things attach anywhere
(FIRST DRAFT, 2026-11-03, the user's sketch in words).

6 x 6 units across, 11 along: "a hot dog in a bun", the battery standing
7.6 out of each open end. The user would rather have 5, but 5 leaves 6.4 of
wall beside the battery, too thin to take a pin hole across or a pin along
(a pin in from the face would reach the battery); 6 leaves about 10.

A full grid of holes on every face (the user, 2026-11-03: "in the middle
of the field, you just do all the holes"): top and bottom at y = +-4, +-12,
the sides at z = 12 ... 36, every cell, each from its face into the
battery's space. Only the corner holes alternate, as on the Nezha cage
(the user 2026-11-02): the even cells (both ends and every other one, 6)
up through the top and bottom, the odd cells (5, the middle one too) out
through the sides; blind, half a 2L pin deep, so they stop short of the
field holes.

Two halves split down the middle (y = 0), the same piece twice (each is
the other turned 180 about z). Each prints on its outer side, a U lying
open upward. Four 2L pins join them, across the split on the corner rows
(z = 4 and 44) in the second cell from each end, in line with that cell's
corner holes; there the two field holes beside the split (y = +-4) give
way (the user: "except where you need to put pins to join the halves").
Two ribs along each side's inner face grip the battery.

The base (2026-12-12, Eric): one half cut down to a single unit, the
battery taped or glued on top. 13 x 4 cells, one unit high: the battery's
full length (103 in 103.6, no ends hanging out) and just its width, a
vertical pin hole in every cell to pin or bolt it down. A lip stands up
along each long side, its inside the battery's own rounded section (r 2
edges, plus clearance), so the battery drops in and stays
put. The battery's bottom is a 27 face (Eric's calipers: 27 across, 25.2
high; the STL's 27.25 x 25.25 is a little over).

Coordinates: x along (the cells at -40 ... 40), y across (+y half A), z up,
the frame's cell box on z = 0 ... 48, the battery centred in it.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/usb-battery-frame
```

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
