# OSD Balance

A lightweight tool for quick image balancing. Temperature and Tint are straightforward linear gain operations.

## Controls

- **Exposure**: exposure compensation, in stops.
- **Contrast**: a simple contrast control around the pivot.
- **Pivot**: the point the contrast is built around. Default is 0.413, which is middle gray in OSD Log8P413.
- **Temperature**: white balance, warm or cool.
- **Tint**: white balance, green or magenta.
- **Preserve Saturation**: how much the color saturation follows the contrast move.
- **Contrast Type**: **Linear** or **S-Curve**.
- **Log Curve**: the curve your timeline is in, so the operations happen in the right place: OSD Log8P413, ACEScct, DaVinci Intermediate, ARRI LogC3, ARRI LogC4, Canon Log2, Canon Log3, RED Log3G10, Sony S-Log3, BMD Film Gen 5, OSDlog (legacy).

## Install

1. Copy the `.dctl` or `.dctle` file from this folder into your Resolve DCTL folder. As with every DCTL in this repo, **drop the last `.0` from the filename** (e.g. `v2.0.0` → `v2.0`), see the note in the repo root README.
2. Restart Resolve.
3. Color page → OpenFX → DCTL → [DCTL NAME].

## Source & License

For now, this DCTL is shipped **encrypted** (`.dctle`): you can use it, but the source isn't included. It is **closed source for the time being**.

The plan is to release the source in an upcoming iteration, under the MIT License, once I've had time to clean it up, there's no fixed date yet. In the meantime it's provided as-is, without warranty, for use and testing.

See the repo root README for more on licensing.
