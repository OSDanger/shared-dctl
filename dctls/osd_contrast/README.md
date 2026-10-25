# OSD Contrast

A contrast tool built on a cubic spline curve, shaped around a pivot point.

## Controls

- **Contrast**: the overall strength of the curve.
- **Pivot**: the point the contrast is built around. Default is 0.413, which is middle gray in OSD Log8P413.
- **White Point** and **Black Point**: where the curve lands at the top and at the bottom.
- **Highs** and **Shadows**: separate shaping for each end, so you can push one without wrecking the other.
- **Preserve Saturation**: controls how much the color saturation follows the contrast move (this is a luma mix).
- **Auto Slopes**: when it's on, the tool recalculates the curve's transitions so the highlight and shadow slopes stay balanced. On by default. Leave it on unless you have a reason.
- **Show Curve**: draws the curve on the image.
- **Black Background**: dims the image behind the curve display.

## Install

1. Copy the `.dctl` or `.dctle` file from this folder into your Resolve DCTL folder. As with every DCTL in this repo, **drop the last `.0` from the filename** (e.g. `v2.0.0` → `v2.0`), see the note in the repo root README.
2. Restart Resolve.
3. Color page → OpenFX → DCTL → [DCTL NAME].

## Source & License

For now, this DCTL is shipped **encrypted** (`.dctle`): you can use it, but the source isn't included. It is **closed source for the time being**.

The plan is to release the source in an upcoming iteration, under the MIT License, once I've had time to clean it up, there's no fixed date yet. In the meantime it's provided as-is, without warranty, for use and testing.

See the repo root README for more on licensing.
