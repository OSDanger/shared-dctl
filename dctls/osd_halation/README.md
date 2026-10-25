# OSD Halation

A creative, film-like halation effect. It adds a warm glow around the highlights.

## How it works

It applies a soft Gaussian blur to the red and green channels and adds them back. That creates a natural orange halo, while the blue channel is kept clean so the glow stays warm instead of washing out to white.

## Controls

- **Intensity**: how strong the glow is.
- **Tint**: balances the color of the halo.
- **Saturation**: how saturated the added glow is.
- **Threshold**: the level above which a pixel starts to glow. Lower it to make more of the image glow.
- **Rolloff**: how soft the transition is at that threshold.
- **Preview Matte**: shows the matte instead of the image, so you can see exactly which areas are being affected.
- **Log Curve**: the curve your timeline is in, so the threshold and the math land in the right place: Linear (None), OSD Log8P413, ACEScct, DaVinci Intermediate, ARRI LogC3, ARRI LogC4.
- **Quality**: **Full** for smoother results, **Performance** for speed.

## Notes

- This is not meant to be a film-accurate emulation. It's a quick, flexible way to get a halation look that reacts naturally to light.
- It currently uses a generic Rec.709 luma mix, so results can vary slightly between different color gamuts. A future version may include gamut selection box so it behaves the same in any space.
- The effect can get GPU-intensive at high Intensity values.

## Install

1. Copy the `.dctl` or `.dctle` file from this folder into your Resolve DCTL folder. As with every DCTL in this repo, **drop the last `.0` from the filename** (e.g. `v2.0.0` → `v2.0`), see the note in the repo root README.
2. Restart Resolve.
3. Color page → OpenFX → DCTL → [DCTL NAME].

## Source & License

For now, this DCTL is shipped **encrypted** (`.dctle`): you can use it, but the source isn't included. It is **closed source for the time being**.

The plan is to release the source in an upcoming iteration, under the MIT License, once I've had time to clean it up, there's no fixed date yet. In the meantime it's provided as-is, without warranty, for use and testing.

See the repo root README for more on licensing.
