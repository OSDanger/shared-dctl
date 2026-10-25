# OSD Transform

The centerpiece of this project.

It does the same job as the Color Space Transform OFX in Resolve, but it also knows about my own color space, so I can grade inside one consistent space instead of stacking nodes.

## The OSDwcs

**OSD Log8P413** is a custom transfer function where 8 printer light points (offset) equal 1 stop of light. Middle gray (0.18 in linear) is mapped to 0.413.

**OSD Wide Gamut** is a custom wide gamut (development version 0.08). It was designed to encompass the main industry gamuts: AWG3, AWG4, S-Gamut3.cine, ACES AP1, Rec.709, Rec.2020 and P3.

A white paper with the full specification will eventually be released.

## Controls

### Input / Output

- **Input Gamut** and **Input Curve** — what comes into the node.
- **Output Gamut** and **Output Curve** — what goes out of it.

Both sides share the same lists, so any combination works. The tool handles the matrices and the transfer functions; you don't need extra nodes.

Gamuts: OSD Wide Gamut, DaVinci Wide Gamut, ACES AP0, ACES AP1, Apple Wide Gamut, ARRI Wide Gamut 3, ARRI Wide Gamut 4, BMD Wide Gamut Gen 4/5, Canon Cinema Gamut, DJI D-Gamut, DJI D-Gamut2, FilmLight E-Gamut, Fujifilm F-Gamut C, REDWideGamutRGB, Sony S-Gamut, Sony S-Gamut3, Sony S-Gamut3.Cine, Sony Venice S-Gamut3.Cine, P3-D65, Rec.709, Rec.2020, XYZ.

Curves: OSD Log8P413, DaVinci Intermediate, ACEScct, Apple Log 1/2, ARRI LogC3, ARRI LogC4, BMD Film Gen 5, Canon Log2, Canon Log3, DJI D-Log, DJI D-Log2, DJI D-LogM (WIP, inaccurate), FilmLight T-Log, Fujifilm F-Log, Fujifilm F-Log2, RED Log3G10, Sony S-Log3, Gamma 2.2, Gamma 2.4, Gamma 2.6, OSDlog (legacy), Linear.

### DRT Mode

- **Native (No Tone Mapping)** — a straight transform.
- **DaVinci RCM (Tone Mapping)** — adds a display render transform for Rec.709 and P3-D65 displays, with gamma 2.2, 2.4 or 2.6. Work is in progress on the SMPTE ST2084 PQ curve for HDR.

### CAT Method

Chromatic adaptation, used when the input and output white points don't match: **Auto**, **CAT02**, **Bradford**, or **Off**.

### Range Levels

Converts between data and legal levels, on the input side or the output side.

### Clamp

Limits values that fall outside the normal range.

> When you use a DRT as the output (so, output to a display space), set Clamp to **In & Out (clamp 0-1)**. Without it, extreme highlights and colors can go negative. A future Auto Clamp mode is planned to handle this automatically.

### Generator

Turns the node into a generator, which is handy for setup and for checking a pipeline.

- **INFO** — false color legend, signal 0-100% gradient, license line.
- **False color pages** — Mids Only, SDR (Red +6 / +7 stops), HDR (Red +8 / +9 / +10 stops).
- **Exposure Strip** — 17 patches, −6 to +10 stops.
- **Exposure Strip Extended** — 21 patches, −8 to +12 stops.
- **Signal 0-100%** and **18% Gray Solid**.
- **Guides** — Center Cross, Rule of Thirds, Horizon Grid.

## False color legend

A scene-referred overlay, mapped in stops of light:

- Purple — −6 stops
- Blue — −4 stops
- Green — 0 stop (middle gray)
- Pink — +1 stop
- Yellow — 2 stops under Red
- Red — user-defined "highlight ceiling" range

The false color is scene-referred, not display-referred. It tells you where the light is in the scene, not what the display is doing with it.

## Notes

- Always clamp when you output to a DRT.
- The Generator is meant for testing. Turn it off for real grades.
