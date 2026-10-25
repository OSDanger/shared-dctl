# OSD Balance

A lightweight tool for quick image balancing.

It's meant to be the first node you reach for: bring the exposure and the white balance into range before you start shaping anything.

## Controls

- **Exposure** — exposure compensation, in stops.
- **Contrast** — a simple contrast control around the pivot.
- **Pivot** — the point the contrast is built around. Default is 0.413, which is middle gray in OSD Log8P413.
- **Temperature** — white balance, warm or cool.
- **Tint** — white balance, green or magenta.
- **Preserve Saturation** — how much the color saturation follows the contrast move.
- **Contrast Type** — **Linear** or **S-Curve**.
- **Log Curve** — the curve your timeline is in, so the operations happen in the right place: OSD Log8P413, ACEScct, DaVinci Intermediate, ARRI LogC3, ARRI LogC4, Canon Log2, Canon Log3, RED Log3G10, Sony S-Log3, BMD Film Gen 5, OSDlog (legacy).

## Notes

- Temperature and Tint are straightforward linear gain operations. No hidden compensation, so what you see on the slider is what happens to the image.
