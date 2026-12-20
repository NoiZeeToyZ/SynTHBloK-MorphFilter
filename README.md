# MORPH FILTER

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/NoizeeFlagshipFilter.png" height="380" alt="Morph Filter in VCV Rack">

A stereo filter that blends from low-pass through band-pass to high-pass on one knob, with drive in front.

## First patch

1. Patch your sound into **L**, or **L** and **R** for stereo.
2. Patch **L** and **R** out to your mixer.
3. Turn **CUTOFF**, then sweep **MORPH**.

## Knobs

Each big knob has its CV jack right below it.

| Knob | What it does |
|---|---|
| **CUTOFF** | Filter frequency, 20 Hz to 20 kHz. Its jack is 1 volt per octave. |
| **RES** | Resonance: a peak at the cutoff |
| **MORPH** | Low-pass on the left, band-pass in the middle, high-pass on the right |
| **DRIVE** | Distortion before the filter |
| **FM** | How much the sound in the FM jack moves the cutoff, fast enough for audio |
| **KEY** | How much the pitch in the KEY jack moves the cutoff. 100% follows the notes exactly. |
| **CHAOS** | Random drift of the cutoff |
| **WIDTH** | 0% is mono, 50% leaves the stereo as it came in, 100% spreads the two sides' cutoffs apart |
| **MIX** | Clean to filtered |

## Extra CV jacks

| Jack | What it does |
|---|---|
| **MODE** | Offsets MORPH |
| **P DECAY** | Damping |
| **C RATE** | Speed of the CHAOS drift |
| **P TONE** | Tilts between the low-pass and high-pass sides |
| **OFFSET** | Makes the drive uneven, for a different tone |
| **R BOOST** | Adds resonance |
| **D TONE** | Adds drive |
| **N WIDTH** | Offsets WIDTH |

## In this repo

Module: **Morph Filter**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NoizeeFlagshipFilter.cpp`](src/NoizeeFlagshipFilter.cpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-MorphFilter/commits): from when MORPH FILTER was its own plugin, then these updates from SynTHBloK
- [Every change to `src/NoizeeFlagshipFilter.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/NoizeeFlagshipFilter.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
