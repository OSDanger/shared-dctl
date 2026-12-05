# shared-dctl

A collection of my personal DCTLs that I'm making available to the community.

They are built around a color space of my own: [OSDwcs](https://github.com/OSDanger/osd-working-color-space) (OSD Working Color Space). The white paper, the reference tables and the IDT DCTLs all live in that repo.

Most of them are shipped **encrypted** (`.dctle`). You can use them, but you can't read the source.
**OSD Film Grain is now open source**. The full `.dctl` source is included in this repo. More will follow over time.


> [!IMPORTANT]
> **When you drop a `.dctl` or `.dctle` into your Resolve DCTL folder, drop the patch number from the name.**
>
> `OSD Transform v2.5.2.dctle` → `OSD Transform v2.5.dctle`
>
> The last number is only a patch number. For example, going from `v1.0.0` to `v1.0.5` doesn't change how Resolve reads the DCTL, and it doesn't change how the image is rendered. So dropping the patch number is safe.
>
> When you keep the full number, every patch release shows up as a brand new DCTL in your list, and the nodes you already have won't see the update. Keep the name short and stable, and the update happens in place.

___

## The DCTLs

| DCTL | Version | What it does |
|---|---|---|
| [OSD Transform](dctls/osd_transform/) | v2.4.0 · v2.5.2 | Color space transform, built around my own working space: OSDwcs. |
| [OSD Film Grain](dctls/osd_film_grain/) | v2.1.0: **open source** | A procedural film-grain look, built in a log density domain. Not a scientific film emulation. |
| [OSD Contrast](dctls/osd_contrast/) | v1.0.0 | Cubic spline contrast around a pivot, with auto slopes. |
| [OSD Halation](dctls/osd_halation/) | v1.0.0 | Warm film halation glow around the highlights. |
| [OSD Balance](dctls/osd_balance/) | v1.0.0 | Quick balancing: exposure, contrast, temperature, tint. |

Each folder has its own README with the full description and the complete control list.

___

## Built for OSDwcs

These DCTLs are not general-purpose tools that happen to run in a working space of mine. They were written for it.

[OSDwcs](https://github.com/OSDanger/osd-working-color-space) is a scene-referred working color space, published as v1.0.0:

- **OSD Log8P413**: a log curve where **8 printer-light points equal 1 stop**, and middle gray lands at **0.413**. Inside the log segment, one printer light is always 7.5 code values and one stop is always 60.
- **OSD Wide Gamut**: a wide gamut that contains AWG3, AWG4, S-Gamut3.Cine, ACES AP1, Rec.709, Rec.2020 and P3.

What it buys is a grade where offset moves in exact steps. So the pivot of OSD Contrast and OSD Balance defaults to 0.413, OSD Film Grain is added in that same log density domain, and OSD Halation thresholds on a curve whose top end is predictable: the tools and the space agree on the same numbers.

Every DCTL here also exposes other working spaces (ACEScct, DaVinci Intermediate, ARRI LogC3 and LogC4, and so on), so they run outside OSDwcs too. They just behave best inside it.

___

## Disclaimer

These tools are provided as-is, without warranty or guarantee of fitness for any particular purpose. They were built for my personal grading workflow and are used daily in professional work, but they are not shipped as "production-certified" software. Portions of the implementation are AI-assisted.

___

## License

This project is released under the MIT License (see `LICENSE`).

**Open-source DCTLs**: some tools ship with their full source and are licensed under the MIT License.

**Encrypted DCTLs**: others are shipped encrypted (`.dctle`): you can use them, but the source isn't included, so they are effectively closed source at this stage. The intent is to release their source under the MIT License in a future iteration. There's no fixed date yet.

Portions of this project are derived from third-party work: see `THIRD_PARTY_NOTICES.md`.
