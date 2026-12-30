<p align="center"><img src="img/icon/z1.png" alt="z+1" width="160"></p>

# $z^{+1}$

[![macOS CI](https://github.com/hrtlacek/z1_public/actions/workflows/ci-macos.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/ci-macos.yml)
[![macOS Release](https://github.com/hrtlacek/z1_public/actions/workflows/release-macos.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/release-macos.yml)
[![Linux CI](https://github.com/hrtlacek/z1_public/actions/workflows/ci-linux.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/ci-linux.yml)
[![Linux Release](https://github.com/hrtlacek/z1_public/actions/workflows/release-linux.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/release-linux.yml)

## What?

This is a (not yet open source) rust based tool for composition, sound design, exploration of signal processing concepts with support for symbolic analysis of those. Inspiration is taken from Environments such as Max/MSP, Puredata, Supercollider, python, Simulink, FAUST, TouchDesigner.
Tested on Linux (Manjaro, Arch) and Mac OS.

The aim of this project is to tightly connect:
- artistic expression
- scientific exploration and technical development
- Communication / Documentation

An example of such a tight integration of these principles is that every abstraction developed by a user can have a [marimo notebook](https://marimo.io/) attached for development, documentation, demonstration and *unit testing*.

*This Project is heavily based on AI written code. Use at your own risk.*

![Multichannel](img/cover.jpg) 

## Why?

In comparison to the environments listed above, the following features/ideas are (more) emphasized in this project:
- Almost everything can be done on the Keyboard/with shortcuts.
- Everything is *multichannel* or even Matrix compatible.
- An integrated *Timeline* + support for independent patcher timelines.
- Nodes can be rotated, leading to *cleaner block diagrams*.
- *single-sample delay feedbacks* can be used everywhere.
- Support for latex/math expressions in nodes, rendered latex-like 
- comments support markdown and math, leading to comprehensible documentation.
- Easy *offline rendering* from the command line
- Full *Linux* support
- sample-accurate timing in message domain.
- Realtime processing with a *CLI* (no gui)
- native *complex numbers* / signals support
- *Symbolic analysis* of LTI networks, stability analysis with 1 click
- Tight *python integration* (marimo notebooks for test-driven development of patches, buffer contents can be generated via python scripts, and more)
- *modern look* and feel, rich tools for signal and system inspection (Spectrum, spectrogram, oscilloscope, cross-correlation, histogram plots, IR plots while parameters change, etc)
- Simple and quick ways to create complex *polyphony* (polybox)
- built-in *mixing tools* (fader node with solo and mute, a shortcut to bypass any node)
- a vim-like text editor mode that is even more keyboard friendly.

## Get started
For the moment, go to [Releases](https://github.com/hrtlacek/z1_public/releases) and install.

- **macOS (Apple Silicon):** unzip, move `Z1.app` to `/Applications`, then **right-click → Open** the first time (the app isn't signed with a paid Apple account). If macOS says it is damaged, run `xattr -dr com.apple.quarantine /Applications/Z1.app` and try again. Audio input (`Adc`) may not work in the app yet.
- **Linux (x86_64):** `tar -xzf z1-linux-x86_64-vX.Y.Z.tar.gz`, then run `./z1` inside the extracted folder. Needs ALSA (`libasound2`) on the system.
- **Optional:** the Python features (Analyze panel, console, notebooks, buffer scripts) need [`uv`](https://docs.astral.sh/uv/getting-started/installation/).
 
Then, go to [`tutorial.md`](tutorial.md) or simply open some of the patches that come with the software and explore.

### Intro Video

[![Introduction](https://img.youtube.com/vi/VorTECsUyto/0.jpg)](https://www.youtube.com/watch?v=VorTECsUyto)

## Roadmap & Open bugs
If everything works out, on first open, you will be asked to allow submitting anonymized crash reports.

