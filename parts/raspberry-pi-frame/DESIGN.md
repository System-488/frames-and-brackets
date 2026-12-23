# Raspberry Pi frame: design

An open frame around a Raspberry Pi 4, with pin holes on every face and windows for the ports.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/pi_frame.scad`:

```text
An open frame round a Raspberry Pi (raspberry_pi.scad, a Pi 4), the same
11 x 11 footprint as the Nezha brick's cage (brick_frame.scad) and 5 high:
the edges of a box, holes on every face so things attach anywhere (FIRST
DRAFT, 2026-11-03, the user's sketch in words).

The Pi lies flat, centred, on four weld posts copied from the Yahboom
encoder mount (the user's, verified to fit a Pi): a 6 mm support 6 tall
and a 2.4 mm pin 3 tall through the board's hole, melted down over it. The
posts are 57.7 x 48.5 apart, a little under the Pi's published 58 x 49.
They stand on two bars across the bottom at y = +-24 (the holes' 48.5 is
6 units), the mounting spot; one pair lands on the end bar. The board is
13.8 up, so its ports face out through the open windows: USB and Ethernet
out of the +x end (2.4 past the frame's face), power and HDMI out of the -y
side, the SD card out of the -x end; the USB tops clear the top bar by 0.8.

Holes turn 90 degrees cell to cell along every edge (the rule from the
brick's cage): the side windows' rails out (y) at the corners, up (z)
between; their posts out at the corners and across (x), out, across
between; the end bars along their axis at the joints, then x, z, x, z; the
deck bars z, y, z ... (one z hole dropped where a weld post stands on it).

Five flat prints, three designs, pinned with 2L pins: the base (the two
bottom end bars, the two deck bars and the weld posts; prints on its
bottom), the side window (x2, the same print: bottom rail, top rail, two
posts; prints on its outer face) and the top end bar (x2; prints on its top).
Weld the Pi on, then slide each window on from its side onto pins in the
base's and the top bars' ends.

Coordinates: x along the Pi (+x its USB end), y across (-y its power and
HDMI edge), z up, the frame's bottom at z = 0, centred. Cell centres at
x, y = 0, +-8 ... +-40, z = 4 ... 36.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/raspberry-pi-frame
```

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
