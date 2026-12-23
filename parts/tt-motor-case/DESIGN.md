# TT motor case: design

Cases that put pin holes around a TT gearmotor with an encoder. Three or five units high.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/tt_motor_case.scad`:

```text
LEGO cases for the Red TT motor (scad/tt_motor_red.scad): MOCKUP (2026-11-08).
Two heights from one file: cells = 3 (very thin side walls) or cells = 5
(a rail more than a unit thick above and below the motor).

How it sits on the robot: the motor lies along an 11 x 19 plate, shaft
pointing out of the side of the robot, connector towards the inside. A back
row one unit deep, full of pin holes, stands on the plate; the motor itself
hangs off the plate's edge, which is why the 25 mm bulge can be wider than
the 3-unit case. The motor drops in from the shaft side and a cap closes it.

Coordinates are the motor's: shaft at the origin, X across the gearbox (the
case's height), Y along the shaft (shaft side -Y, connector side +Y), Z along
the motor, motor towards -Z. The "part" views for the viewer turn this so
that X is up.

The 11 cells along Z are centred on multiples of 8, so the shaft is in line
with a column of holes.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/tt-motor-case
```

The motor's gearbox (`src/models/tt_motor/tt_gearbox.stl`) is a model we checked against a real one. The prints are made from its sizes.

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
