# 5 × 5 L bracket: design

Two 5 × 5 grids of pin holes at a right angle, with flat inside faces.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/l_bracket.scad`:

```text
A 5 x 5 LEGO L bracket (the user, 2026-11-04): two legs, each one unit
thick with a full 5 x 5 grid of pin holes, meeting at a right angle. From
outside each leg looks like a 5 x 5 plate of holes.

The holes run the whole unit (a 2L pin goes all the way in, its far half
standing out of the outer face), and a 1 mm skin on the inside, outside the
unit, covers them over, so the inside faces are flat. The holes run 0.3
past the unit so a pin's tip doesn't bottom on the skin.

The corner row is in both legs. Its cells alternate (the user: "on the edge
you do the thing where you alternate holes"): cells 0, 2, 4 up through the
base's outer face, 1 and 3 in through the wall's. They are blind, one unit
deep, so they stop short of the other leg's holes.

Coordinates: the cell grid's outer corner at the origin, the corner edge
along y. The base lies on z = 0 ... 8 over x, y = 0 ... 40; the wall stands
on x = 0 ... 8 over y, z = 0 ... 40. Outer faces sit pd_edge in from the
cells, as in Part Designer.
Prints on the base's outer face: the base's holes vertical (their skin
bridges 5 mm), the wall's horizontal.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/l-bracket
```

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
