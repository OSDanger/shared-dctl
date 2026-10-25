# OSD Film Grain

A film-grain DCTL that I use with my own color space, OSDwcs. It can also be used with other common color spaces.

This is **not** a scientific film-emulation tool. There's no silver-halide model and no measured stock response in here. 
It's a procedural grain I built to my own taste, shaped by eye until I liked how it looked, not necessarily to reproduce the physics of film.
If you want physically accurate grain, dedicated projects do that job better. This one isn't trying to be that. 
This is just a different approach that I use on my own projects, shared in case it's useful to you.

## How it works

- **Log-additive grain**: grain is added in log space (OSD Log8P413 to be more precise), so it works like a density/exposure variation rather than a flat additive overlay on top of the image.
- **Independent RGB layers**: each channel gets its own noise, so the grain has some color structure. (The clumping mask is shared across the three channels.)
- **Clumping**: optional Worley-based clustering that breaks up an even noise field. This is an aesthetic choice, not film science: I like how it looks. Defaults are my daily values. I rarely touch this section.
- **Shapable exposure response**: grain strength can be weighted separately in the shadows and highlights. Defaults are neutral (flat).
- **Scanner noise**: an optional, separate noise pass added in linear light, for a scanned feel. Really subtle.
- **Color-managed**: you tell it which curve and gamut the node is receiving, and it converts internally. It doesn't auto-detect anything.

## Controls

Defaults in parentheses.

### Film Grain Physics

- **Grain Size** *(0.5)*: average grain size.
  - In the *Generic* **Film Stock**:
    - *(0.0)* = approximately 35mm grain
    - *(0.5)* = approximately 16mm grain
- **Grain Strength** *(1.0)*: intensity of the grain.
- **Grain Softness** *(0.5)*: general texture softness. Also softens the clump boundaries.
- **Grain Aspect Ratio** *(1.0)*: squeeze/stretch for anamorphic. 1.0 = spherical.
- **Grain Chroma** *(0.25)*: color intensity of the grain. 0.0 = monochrome.
- **Chroma Density** *(0.5)*: reduces the density of chromatic grain, based on the grain's own color (not on the image's saturation), so colorful grain doesn't get heavy.
- **Chroma Gain R / G / B** *(1.0)*: per-channel strength multiplier. 1.0 = neutral.
- **Global Seed** *(0)*: varies the grain pattern.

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
- **Perceptual Resolution Match** *(on)*: hand-tuned strength compensation so the same settings hold up at higher resolutions.
- **Pixel Sized Grain** *(off)*: disables scaling; grain maps 1:1 to pixels. Overrides Perceptual Match.
- **Film Stock**: Generic / Fine Grain / Fast Grain. Quick starting points, not emulations of actual stocks.

### Color Space Management

- **Working Curve**: OSD Log8P413, ACEScct, DaVinci Intermediate, ARRI LogC3, ARRI LogC4, RED Log3G10, SONY S-Log3, Gamma 2.4, Gamma 2.4 (Tone Mapped), Linear.
- **Working Gamut**: OSD Wide Gamut, ACES AP0, ACES AP1, DaVinci Wide Gamut, ARRI Wide Gamut 3, ARRI Wide Gamut 4, REDWideGamutRGB, SONY S-Gamut3, SONY S-Gamut3.Cine, SONY Venice S-Gamut3.Cine, Rec.709, Rec.2020, P3-D65.

## Requirements

- DaVinci Resolve **Studio**: custom DCTLs don't load in the free version.
- Built and tested on: <Resolve Studio version — to fill in>.

## Install

1. Copy `OSD Film Grain v2.0.0.dctl` into your Resolve DCTL folder. As with every DCTL in this repo, **drop the last `.0` from the filename** (`OSD Film Grain v2.0.dctl`), see the note in the repo root README.
2. Restart Resolve.
3. Color page → OpenFX → DCTL → OSD Film Grain v2.0.

## Notes

- Grain is scaled against a 1080 reference, with compensation above 1080 so the same settings look consistent between HD and UHD.
- Every control carries its description as a tooltip inside Resolve.
- Full source included. MIT license, see the header of the `.dctl` file.
