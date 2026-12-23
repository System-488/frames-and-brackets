# Caster drop plate: design

A five-hole beam with its middle three holes 3.5 mm lower, to set a caster at the right height.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/caster_drop_plate.scad`:

```text
Caster drop plate (v2, 2026-11-14): a 1 x 5 LEGO beam whose middle three
holes sit drop (3.5) lower than its two end holes: one hole, down 3.5,
three holes, back up, one hole. For the caster at the front of the robot
on 86 mm wheels (the user's numbers). v1 (two rows of three, 11.5 apart)
was wrong; four were printed on verlet the same day.

Datum: X across (0 .. 40), Y through the beam (the holes' axis, 0 .. 8),
Z up from the middle section's bottom cell edge. Prints flat on a hole face.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/caster-drop-plate
```

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
