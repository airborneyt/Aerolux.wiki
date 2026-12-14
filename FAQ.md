# FAQ

## Is Aerolux a Novation product?

No. Aerolux is developed independently by Airborne. It is not affiliated with Novation or any other hardware company. However, it is built around Novation Launchpad hardware, and its live output follows the Launchpad Pro SysEx format.

## Which Launchpad is supported?

The Launchpad Pro is the tested target and the hardware Aerolux is developed around. Other Launchpad generations and other MIDI grid controllers are not tested. Aerolux will list their ports, but output messages are Launchpad Pro messages and may be ignored. See [Compatibility](compatibility/index.md).

## Do I need hardware to learn Aerolux?

No. The Kinetic preview and Velocity output work fully without a device. Hardware matters only for live output and for checking colours on a real Launchpad in the Velocity Launchpad Preview panel.

## What is the difference between Velocity and Kinetic?

Velocity builds gradients: sequences of palette indices from colour stops. Kinetic builds effects as node graphs on a canvas. A Velocity gradient can drive colour inside Kinetic, and a project file contains both. Think of Velocity as colour design and Kinetic as motion and structure design.

## What is the Stage?

The Stage, inside Kinetic, places one or more Launchpad devices on the shared canvas. Effects are authored on the canvas and sampled through each device placement.

## What is Ambience?

Ambience is a live, layered atmosphere engine that optionally reacts to audio. See [Ambience](ambience/index.md).

## Can I press pads on my Launchpad to control Kinetic?

Only in the Note node. Launchpad input is currently not supported anywhere else.

## Why does preview look smoother than hardware?

Kinetic works in continuous 6-bit RGB. Palette display mode on hardware snaps colours to the nearest usable palette entry, skipping index 0. By default, Kinetic samples down the continuous 6-bit RGB when sending output to your Launchpad so you are able to see exactly what your effect will look like when imported into other Launchpad performance softwares. SysEx display mode on a Stage device sends unsnapped values if you want to compare.

## Why did my wire disappear?

Each input port holds one wire. Connecting a second source to the same input silently replaces the first. Fan-out from one output to many inputs is fine.

## Why is part of my graph dark with no error?

Common causes are a wire cycle, which renders unlit without a visible warning, a bypassed generator, an unwired input, a node Active range that excludes the playhead, or an effect positioned outside every Stage footprint. [Preview is dark](troubleshooting/preview-is-dark.md) works through them in order.

## How do I save my work?

Use File, Save or Cmd or Ctrl+S. Projects are .alx files containing both Velocity and Kinetic state. Presets are separate and live in the application preset store. See [Project files](reference/project-files.md).

## Does a project remember my Launchpad connection?

No. Live port connections are only remembered during an active session. Project files save device placements and settings, with ports cleared on save and load. Choose the port again in the Stage after reopening.

## Can Kinetic export a MIDI file for Ableton or another player?

Yes. Export MIDI in the Kinetic header writes one format 0 .mid file per enabled Stage device, with palette indices as velocities on channel 0. Players that interpret velocity as Launchpad colour will reproduce the show, but players that treat velocity as loudness will not. Send to Live through the bridge is the Ableton specific path when the bridge is connected.

## Can I import a MIDI lightshow?

Yes, with Clip Import in Kinetic, for standard MIDI files of format 0 or 1. You will also be able to import MIDI lightshows within the Note node. Note numbers are interpreted through the Launchpad Pro Drum Rack layout and velocities as palette indices. Velocity also has an Ableton injection path that rewrites palette velocities inside an existing .mid file. See [MIDI input](midi/input.md) and [MIDI output](midi/output.md).

## Is Airbot required?

No. Airbot is optional. Kinetic and Velocity are fully manual without it. Airbot needs either a downloaded local llama.cpp model with GPU acceleration, or an external OpenAI-compatible endpoint you configure. See [Airbot](airbot/index.md).

## Will Airbot change my graph by itself?

No. Kinetic Airbot works on a shadow copy. Advise never mutates, Fix proposes repairs that must be loaded explicitly, and loading can be undone. Velocity Airbot generation produces candidate gradients to load or download. The agentic Velocity panel is the exception in immediacy: in single mode it applies structured edits to the open gradient as ordinary gradient actions that can be undone.

## Why does Airbot say my endpoint cannot run?

External endpoints must be reachable, serve the configured model, support tool calling through Aerolux probes, and have a known context window of at least 16384 tokens. A reachable endpoint without tool calling is not sufficient for graph work. Advise has a limited plain completion fallback in some cases.

## What audio does Ambience record?

Ambience analyses audio on your machine. It does not record or upload audio, and all your data stays locally on your device. Perception, mapping and learning features work from measured features and estimates derived locally. Personalisation training data and profiles are local files. See [Ambience](ambience/index.md).

## Is Aerolux finished software?

No. Aerolux is alpha software with known limitations that are being continuously worked on.
