# $z^{+1}$

[![macOS CI](https://github.com/hrtlacek/z1_public/actions/workflows/ci-macos.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/ci-macos.yml)
[![macOS Release](https://github.com/hrtlacek/z1_public/actions/workflows/release-macos.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/release-macos.yml)
[![Linux CI](https://github.com/hrtlacek/z1_public/actions/workflows/ci-linux.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/ci-linux.yml)
[![Linux Release](https://github.com/hrtlacek/z1_public/actions/workflows/release-linux.yml/badge.svg)](https://github.com/hrtlacek/z1_public/actions/workflows/release-linux.yml)

## What?

This is an open source rust based tool for composition, sound design, exploration of signal processing concepts with support for symbolic analysis of those. Inspiration is taken from Environments such as Max/MSP, Puredata, Supercollider, python, Simulink, TouchDesigner.
Tested on Linux (Manjaro, Arch) and Mac OS.

The aim of this project is to tightly connect:
- artistic expression
- scientific exploration and technical development
- Communication / Documentation

An example of such a tight integration of these principles is that every abstraction developed by a user can have a [marimo notebook](https://marimo.io/) attached for development, documentation, demonstration and *unit testing*.

*This Project is heavily based on AI written code. Use at your own risk.*

![Multichannel](img/tutorial/03.02.png) 

## Why?

In comparison to the environments listed above, the following features/ideas are (more) emphasized in this project:
- Almost everything can be done on the Keyboard/with shortcuts.
- Everything is *multichannel* or even Matrix compatible.
- An integrated *Timeline* + support for independent patcher timelines.
- Nodes can be rotated, leading to *cleaner block diagrams*.
- *single-sample delay feedbacks* can be used everywhere.
- Easy *offline rendering* from the command line
- open source
- Full *Linux* support
- sample-accurate timing in message domain.
- Realtime processing with a *CLI* (no gui)
- native *complex numbers* / signals support
- *Symbolic analysis* of LTI networks, stability analysis with 1 click
- Tight *python integration* (marimo notebooks for test-driven development of patches, buffer contents can be generated via python scripts, and more)
- *modern look* and feel, rich tools for signal and system inspection (Spectrum, spectrogram, oscilloscope, crosscorrelation, histogram plots, IR plots while parameters change, etc)
- Simple and quick ways to create complex *polyphony* (polybox)
- built-in *mixing tools* (fader node with solo and mute, a shortcut to bypass any node)
- a vim-like text editor mode that is even more keyboard friendly.

## Get started
See installation instructions in [`USAGE.md`](markdown/USAGE.md).
 
The short version, once everything's installed — one command, starts the
server and GUI together on a blank canvas:

```sh
scripts/z1.sh   # --headless for no audio device, or a patch name to load one immediately
```

Go to [`tutorial.md`](tutorial.md) to go through patch generation and see [`USAGE.md`](markdown/USAGE.md) for the
full mouse/keyboard reference, the Analyze/Impulse Response panels, etc.

## Roadmap & Open bugs
This Project uses the [tatrpy](https://github.com/hrtlacek/tatrpy) system for feature and bug tracking.
This means that planned features or discovered bugs are in the `tasks` directory as markdown files. 

## Further documentation
- A human-written introduction: [`tutorial.md`](tutorial.md)
- [`USAGE.md`](markdown/USAGE.md) — the full mouse/keyboard/panel reference and worked examples.
- [`PROGRESS.md`](markdown/PROGRESS.md) — the detailed, session-by-session
  development history: every fix, redesign, and slice of work, what was
  verified and how.
- [`ARCHITECTURE.md`](markdown/ARCHITECTURE.md) — the deeper design-pillars-level
  documentation: the standing architectural decisions behind this
  project, explicit non-goals, open design questions, and prior-art
  references.
- [`engine/README.md`](engine/README.md) — the Rust engine crate's own
  kept-current technical reference: full node list, module map, and what
  doesn't work yet.
- [`python/README.md`](python/README.md) — the Python symbolic-analysis
  layer's own kept-current technical reference.
- [`newNodeGuide.md`](markdown/newNodeGuide.md) — a practical, worked-example
  checklist for adding a new engine node in Rust: which files to touch,
  in what order, with templates for both the stateless and the
  stateful/one-file-per-node shapes.
