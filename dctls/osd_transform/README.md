# OSD Transform

The centerpiece of this project.

It works similarly to the Color Space Transform OFX in Resolve, but expands on it with my custom color space: the [OSDwcs](https://github.com/OSDanger/osd-working-color-space) (OSD Working Color Space), published as v1.0.0.

## The OSDwcs

**OSD Log8P413** is a custom transfer function where 8 printer light points (offset) equal 1 stop of light. Middle gray (0.18 in linear) is mapped to 0.413.

**OSD Wide Gamut** is a custom wide gamut. It was designed to encompass the main industry gamuts: AWG3, AWG4, S-Gamut3.cine, ACES AP1, Rec.709, Rec.2020 and P3.

The full specification — primaries, matrices, transfer function and reference tables — is in the [white paper](https://github.com/OSDanger/osd-working-color-space/blob/main/docs/OSD%20Working%20Color%20Space%20-%20White%20Paper.md).

## Controls

### Input / Output

- **Input Gamut** and **Input Curve**: what comes into the node.
- **Output Gamut** and **Output Curve**: what goes out of it.

Available Gamuts in *v2.5* : OSD Wide Gamut, DaVinci Wide Gamut, ACES AP0, ACES AP1, Apple Wide Gamut, ARRI Wide Gamut 3, ARRI Wide Gamut 4, BMD Wide Gamut Gen 4/5, Canon Cinema Gamut, DJI D-Gamut, DJI D-Gamut2, FilmLight E-Gamut, Fujifilm F-Gamut C, REDWideGamutRGB, Sony S-Gamut, Sony S-Gamut3, Sony S-Gamut3.Cine, Sony Venice S-Gamut3.Cine, P3-D65, Rec.709, Rec.2020, XYZ.

Available Curves in *v2.5*: OSD Log8P413, DaVinci Intermediate, ACEScct, Apple Log 1/2, ARRI LogC3, ARRI LogC4, BMD Film Gen 5, Canon Log2, Canon Log3, DJI D-Log, DJI D-Log2, DJI D-LogM (WIP, inaccurate), FilmLight T-Log, Fujifilm F-Log, Fujifilm F-Log2, RED Log3G10, Sony S-Log3, Gamma 2.2, Gamma 2.4, Gamma 2.6, OSDlog (legacy), Linear.

### DRT Mode

- **Native (No Tone Mapping)**: a straight transform.
- **DaVinci RCM (Tone Mapping)**: adds a display render transform for Rec.709 and P3-D65 displays, with gamma 2.2, 2.4 or 2.6. Work is in progress on the SMPTE ST2084 PQ curve for HDR.

### CAT Method

Chromatic adaptation, used when the input and output white points don't match: **Auto**, **CAT02**, **Bradford**, or **Off**.

### Range Levels

Converts between data and legal levels, on the input side or the output side.

### Clamp

Limits values that fall outside the normal range.

### Generator

Turns the node into a generator, which is handy for setup and for checking a pipeline.

- **INFO**: false color legend, signal 0-100% gradient, license line.
- **False color pages**: Mids Only, SDR (Red +6 / +7 stops), HDR (Red +8 / +9 / +10 stops).
- **Exposure Strip**: 17 patches, −6 to +10 stops.
- **Exposure Strip Extended**: 21 patches, −8 to +12 stops.
- **Signal 0-100%** 
- **18% Gray Solid**.
- **Guides**: Center Cross, Rule of Thirds, Horizon Grid.

## False color legend

A scene-referred overlay, mapped in stops of light:

- Purple: −6 stops
- Blue: −4 stops
- Green: 0 stop (middle gray)
- Pink: +1 stop
- Yellow: 2 stops under Red
- Red: user-defined "highlight ceiling" range

The false color is scene-referred, not display-referred. It tells you where the light is in the scene, not what the display is doing with it.

## Requirements

- DaVinci Resolve **Studio**: custom DCTLs don't load in the free version.
- Built and tested on: DaVinci Resolve Studio 21.1.

## Install

1. Copy the `.dctl` or `.dctle` file from this folder into your Resolve DCTL folder. As with every DCTL in this repo, **drop the patch number from the filename** (e.g. `v2.5.2` → `v2.5`), see the note in the repo root README.
2. Restart Resolve.
3. Color page → OpenFX → DCTL → [DCTL NAME].

## Source & License

For now, this DCTL is shipped **encrypted** (`.dctle`): you can use it, but the source isn't included. It is **closed source for the time being**.

The plan is to release the source in an upcoming iteration, under the MIT License, once I've had time to clean it up, there's no fixed date yet. In the meantime it's provided as-is, without warranty, for use and testing.

See the repo root README for more on licensing.
