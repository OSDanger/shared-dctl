# OSD Film Grain

A film-grain DCTL that I use with my own color space, [OSDwcs](https://github.com/OSDanger/osd-working-color-space). It can also be used with other common color spaces.

This is **not** a scientific film-emulation tool. There's no silver-halide model and no measured stock response in here. 
It's a procedural grain I built to my own taste, shaped by eye until I liked how it looked, not necessarily to reproduce the physics of film.
If you want physically accurate grain, dedicated projects do that job better. This one isn't trying to be that. 
This is just a different approach that I use on my own projects, shared in case it's useful to you.

## Updates

### v2.1.0

- **Softness rebuilt.** Grain Softness is now one continuous, progressive blur of the grain across its whole range, instead of a mechanism that switched at 0.5 and crushed the grain past it. You can push softness above 0.5 and actually get a softer grain, at a constant perceived contrast.
- **Many more color spaces.** Working Curve and Working Gamut now cover the same camera spaces as OSD Transform: Apple Log, BMD Film Gen 5, Canon Log2 / Log3, DJI D-Log / D-Log2, Filmlight T-Log, Fujifilm F-Log / F-Log2, Gamma 2.2 / 2.6, OSDlog (Legacy); and Apple Wide Gamut, BMD Wide Gamut Gen 4/5, Canon Cinema Gamut, DJI D-Gamut / D-Gamut2, Filmlight E-Gamut, Fujifilm F-Gamut C, Sony S-Gamut, XYZ.
- **LowRes Perceptual Match** (replaces the old Perceptual Resolution Match). At HD and 2K only, it lowers the grain strength when Grain Size is small enough to fall under the pixel grid, which is where the grain aliases and reads harsher than the same setting at UHD. No effect at UHD or 8K.
- **Grain Size** is now described by film format in the tooltip: `0.00 ~ 65mm`, `0.30 ~ Super35`, `0.50 ~ Super16`, `0.70 ~ Super8`.
- **Fixed**: the SONY S-Gamut3.Cine output matrix was inverted.

## How it works

- **Log-additive grain**: grain is added in log space (OSD Log8P413 to be more precise), so it works like a density/exposure variation rather than a flat additive overlay on top of the image.
- **Independent RGB layers**: each channel gets its own noise, so the grain has some color structure. (The clumping mask is shared across the three channels.)
- **Clumping**: optional Worley-based clustering that breaks up an even noise field. This is an aesthetic choice, not film science: I like how it looks. Defaults are my daily values. I rarely touch this section.
- **Shapable exposure response**: grain strength can be weighted separately in the shadows and highlights. Defaults are neutral (flat).
- **Scanner noise**: an optional, separate noise pass added in linear light, for a scanned feel. Really subtle.
- **Color-managed**: you tell it which curve and gamut the node is receiving, and it converts internally. It doesn't auto-detect anything.
- **Resolution-invariant**: grain size and softness follow the image resolution, so the same settings hold up from HD to UHD to 8K.

## Controls

Defaults in parentheses.

### Film Grain Physics

- **Grain Size** *(0.5)*: average grain size. Mapped to film formats in the tooltip: `0.00 ~ 65mm`, `0.30 ~ Super35`, `0.50 ~ Super16`, `0.70 ~ Super8`.
- **Grain Strength** *(1.0)*: intensity of the grain.
- **Grain Softness** *(0.5)*: texture softness, one continuous progressive blur across the full range. Also softens the clump boundaries.
- **Grain Aspect Ratio** *(1.0)*: squeeze/stretch for anamorphic. 1.0 = spherical.
- **Grain Chroma** *(0.25)*: color intensity of the grain. 0.0 = monochrome.
- **Chroma Density** *(0.5)*: reduces the density of chromatic grain, based on the grain's own color (not on the image's saturation), so colorful grain doesn't get heavy.
- **Chroma Gain R / G / B** *(1.0)*: per-channel strength multiplier. 1.0 = neutral.
- **Global Seed** *(0)*: varies the grain pattern.

### Grain Size ≈ film formats

Approximate, by-eye landmarks, not a measured mapping. These are the formats I had in mind when I dialled the values.

| Grain Size | ≈ Film format |
|---|---|
| **Fine Grain on** + `0.00` | 70mm IMAX (15-perf) |
| `0.00` | 65mm (5-perf) |
| `0.30` | Super 35 |
| `0.50` | Super 16 |
| `0.70` | Super 8 |
| `0.80` | Regular 8 |

70mm IMAX is finer than the slider's finest step, so switch **Film Stock → Fine Grain** on to reach it (it also halves the grain size). Above `0.80` the grain is coarser than any of the formats above.

### Grain Response Curve (stops relative to grey)

Defaults are flat (neutral). Lower the strengths to push grain toward the mids.

- **Resp. High Strength** *(1.0)* / **Resp. High Softness** *(4.0)* / **Resp. High Offset** *(0.0)*: highlight grain intensity, and where/how it rolls off (stops above mid-grey).
- **Resp. Shadow Strength** *(1.0)* / **Resp. Shadow Softness** *(4.0)* / **Resp. Shadow Offset** *(0.0)*: same, for the shadows.

### Clumping

- **Clumping Strength** *(0.4)* / **Clumping Density** *(0.7)* / **Clumping Size** *(1.0)*: cluster intensity, gaps between clusters, and scale. I rarely change these.

### Process Zoning Fluctuation

- **Spatial Zoning Fluctuation** *(0.2)*: temporal "breathing" of grain size and density.
- **Spatial Zoning Size** *(0.5)*: size of the zones.
- **Spatial Zoning Impact** *(1.0)*: how strongly zoning affects the grain.

### Scanner Noise (applied in linear)

- **Scanner Noise Strength** *(0.0 = off)* / **Scanner Noise Size** *(1.0)* / **Scanner Chroma** *(0.5)*: digital noise on top of the film grain.
- Note: scanner noise uses fixed internal seeds, so changing **Global Seed** doesn't change it.

### Checkerbox (viewer only, never affect the render)

- **View Response Curve**: HUD graph of grain response (−8 to +8 stops).
- **View Gray Plate**: grey test plate (ramp + mid-grey) to inspect grain structure.
- **View Clumping Matte**: the Worley cluster map.
- **View Zoning Matte**: the spatial fluctuation map.

### Checkerbox (these affect the render, turn them off when done)

- **Enable Fluctuation** *(on)*: temporal fluctuation of grain size and density.
- **Enable Fluctuation Zoning** *(on)*: fluctuation varies across the frame.
- **Use Aspect Ratio for Scanner** *(on)*: uncheck to keep scanner noise spherical.
- **Seed Regeneration**: **Image + Time** *(default)*: varies per image and per frame.
  - **Image Only**: per image, if the image doesn't change visually, the grain is frozen. 
  - **Time Only**: per frame, same pattern for all shots.
  - **Frozen Grain**: fully static.
- **LowRes Perceptual Match** *(on)*: at low resolution only (HD/2K), reduces the grain strength when Grain Size is small enough to fall under the pixel grid. Keeps HD looking like UHD. No effect at UHD or 8K.
- **Pixel Sized Grain** *(off)*: disables resolution scaling; grain maps 1:1 to pixels.
- **Film Stock**: Generic / Fine Grain / Fast Grain. Quick starting points, not emulations of actual stocks.

### Color Space Management

- **Working Curve**: OSD Log8P413, DaVinci Intermediate, ACEScct, Apple Log 1/2, ARRI LogC3, ARRI LogC4, BMD Film Gen 5, Canon Log2, Canon Log3, DJI D-Log, DJI D-Log2, Filmlight T-Log, Fujifilm F-Log, Fujifilm F-Log2, RED Log3G10, Sony S-Log3, Gamma 2.2, Gamma 2.4, Gamma 2.4 (Tone Mapped), Gamma 2.6, OSDlog (Legacy), Linear.
- **Working Gamut**: OSD Wide Gamut, DaVinci Wide Gamut, ACES AP0, ACES AP1, Apple Wide Gamut, ARRI Wide Gamut 3, ARRI Wide Gamut 4, BMD Wide Gamut Gen 4/5, Canon Cinema Gamut, DJI D-Gamut, DJI D-Gamut2, Filmlight E-Gamut, Fujifilm F-Gamut C, REDWideGamutRGB, Sony S-Gamut, Sony S-Gamut3, Sony S-Gamut3.Cine, Sony Venice S-Gamut3.Cine, P3-D65, Rec.709, Rec.2020, XYZ.

## Requirements

- DaVinci Resolve **Studio**: custom DCTLs don't load in the free version.
- Built and tested on: DaVinci Resolve Studio 21.1.

## Install

1. Copy the `.dctl` or `.dctle` file from this folder into your Resolve DCTL folder. As with every DCTL in this repo, **drop the last `.0` from the filename** (e.g. `v2.1.0` → `v2.1`), see the note in the repo root README.
2. Restart Resolve.
3. Color page → OpenFX → DCTL → [DCTL NAME].

## Source & License

Full source included. MIT license, see the header of the `.dctl` file.
