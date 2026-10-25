# OSD Contrast

A contrast tool built on a cubic spline curve, shaped around a pivot point.

Most contrast tools just lift and gain. This one lets you place the pivot, shape each end of the curve separately, and keep the rolloff smooth.

## Controls

- **Contrast** — the overall strength of the curve.
- **Pivot** — the point the contrast is built around. Default is 0.413, which is middle gray in OSD Log8P413.
- **White Point** and **Black Point** — where the curve lands at the top and at the bottom.
- **Highs** and **Shadows** — separate shaping for each end, so you can push one without wrecking the other.
- **Preserve Saturation** — controls how much the color saturation follows the contrast move (this is a luma mix).
- **Auto Slopes** — when it's on, the tool recalculates the curve's transitions so the highlight and shadow slopes stay balanced. On by default. Leave it on unless you have a reason.
- **Show Curve** — draws the curve on the image.
- **Black Background** — dims the image behind the curve display.

## Notes

- The contrast moves luma, so it won't shift hue on its own. That's what Preserve Saturation is for.
- Auto Slopes is what keeps the rolloff from getting harsh when you push the Contrast slider hard.
