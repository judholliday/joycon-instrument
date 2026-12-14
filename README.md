# Joy-Con Instrument

A browser app that turns Nintendo Switch Joy-Cons into playable instruments.
Built with React, TypeScript, Vite and Tailwind.

This project started life as a tab inside the leadsheet app and was split out into its
own repository.

## Requirements

- **Chrome or Edge.** The controllers are driven over WebHID, which Firefox and Safari
  do not implement. The app detects this and says so rather than failing silently.
- **Switch 1 Joy-Cons**, paired over Bluetooth. Switch 2 Joy-Cons changed the protocol
  and are not supported.

## Connecting

1. Hold the small sync button on the Joy-Con rail until the lights run.
2. Pair it in the operating system's Bluetooth settings.
3. Open the app and click **Connect a Joy-Con**, then pick it from
   the browser prompt.

Granting access is remembered, so on later visits the controller is picked up
automatically without the prompt.

## Instruments

Each controller is assigned an instrument **independently**, so one hand can play drums
while the other plays the synth. By default the left Joy-Con starts on drum pads and the
right on the melodic synth. Switch either from the on-screen picker, or on the hardware
with **Home** (right Joy-Con) / **Capture** (left) - the player LEDs show which
instrument that hand is holding.

| Instrument | How it plays |
| --- | --- |
| **Drum pads** | Four face buttons are drum pads; SR gives a second row of four. |
| **Air drums** | Strike downward to hit; roll left and right to choose the drum. |
| **Melodic synth** | Face buttons play scale degrees; stick bends, tilt adds vibrato. |

Shared across all three: **SR / L / R** shifts to the second row or register,
**flicking as you trigger** sets velocity, and rumble ticks on every hit.

Melodic-only: **SL / ZL / ZR** sustain, **−/+** shift octave, **stick** bends pitch and
opens the filter, **tilt** adds vibrato.

## Changing key mid-performance

Hold the **stick click** and point the stick around the circle of fifths; twelve o'clock
is C and it runs clockwise, so any key is one movement away. Releasing confirms.

The circle is the right shape for a thumbstick because neighbouring positions are the
closely related keys - small movements are small musical moves. Two settings: *point at
the key* (absolute, fastest) or *flick to step* (relative, harder to overshoot).

It is built to be used without looking. Each step plays a detent cue, pitched so
sharpwards and flatwards feel different, and releasing plays the **key signature**: as
many pulses as the key has accidentals, bright for sharps and deep for flats, with a
single pulse for C. Two bright pulses means you landed on D.

While the stick is selecting a key it does not also bend pitch, so the two uses of the
stick never fight.

## Tuning the air drums

Air drums need calibrating against how you actually swing, so the **Air** tab shows live
motion energy next to the threshold that triggers a hit. Watch the meter while playing:
lower the threshold if gentle swings are missed, raise it if you get phantom hits, and
widen the zones if you keep hitting the wrong drum.

## Haptic feedback

Vibration is treated as an information channel rather than a buzz. The Joy-Con's HD
rumble takes a frequency pair as well as an amplitude, so cues carry *pitch*, and the
vocabulary distinguishes them by pitch, count, and rhythm - which is what people can
actually tell apart through a palm - rather than by strength.

Switching instrument plays that instrument's number: one pulse for the first, two for
the second, and so on, so a switch made on the controller is identifiable without
looking. The **Feel** tab lists every cue with a button to play it on a connected
controller.

Cues live in a registry (`lib/haptics/patterns.ts`) and new ones are added with
`registerPattern()`, so features register their own rather than editing the vocabulary.
Cues carry a priority: one in progress is only displaced by another of equal or higher
priority, so a deliberate signal cannot be swallowed by a stream of note ticks. Beat and
record-arm cues are already defined for the looper.

`HapticEngine` drives all of this from a single timer and writes to the hardware only on
step boundaries. Every rumble command is an HID output report, so firing per input
packet would flood the Bluetooth link and make the haptics lag the playing they
describe.

## Listening (the Listen tab)

With a microphone connected, the app reports what the room sounds like. It needs a
mic permission and shows an input picker, so an audio interface can be used instead of
the built-in mic.

**Pitch content** is shown as a chromagram: every note sounding, folded onto twelve
pitch classes regardless of octave. The seven tallest bars are usually the key and the
strongest is often its root - but it is shown raw rather than converted into a guess,
deliberately. Relative majors and minors contain exactly the same seven notes, so
nothing in the pitch content can separate C major from A minor; neighbouring fifths
share six of seven. An instrument that silently retuned itself on that basis would be
worse than useless live. Reading the bars yourself and setting the key on the circle of
fifths is both faster and more trustworthy.

**Tempo** comes from spectral flux - the frame-to-frame rise in energy, which spikes
when something is struck - autocorrelated to find the lag where the onset pattern
repeats. It needs a few seconds of playing before it commits, and reports a confidence
alongside the figure. Percussion helps; sustained chords alone give it little to lock
onto. Autocorrelation is equally happy at half and double the real tempo, so estimates
are weighted toward the middle of the range to break that tie.

Two analysers run in parallel because the two jobs want opposite windows: chroma needs a
long one to resolve low notes (semitones near C2 are only a few Hz apart), while onset
detection needs a short one or transients smear. The microphone is never connected to
the output - that would be a feedback loop - and speech processing (noise suppression,
auto gain) is off by default because it wrecks music.

Beat *phase* is not tracked yet; the tempo figure is intended to feed the looper's clock
when that is built.

## Sound output

- **Built-in synthesis.** Drums are synthesized in the 808 lineage - oscillators with
  pitch drops for the skins, filtered noise for the metal - with per-voice levels and a
  closed hat that chokes a ringing open hat. The melodic synth is two detuned
  oscillators through a resonant lowpass with a velocity-driven filter envelope.
  Every drum voice has a sample slot (`DrumKit.setSample`) that takes priority over
  synthesis when filled, so adding samples later is a UI change rather than a rewrite.
- **Web MIDI.** Mirrors everything played to a MIDI port: melody on channel 1, drums on
  channel 10 using the General MIDI key map. Needs a virtual port - IAC Driver on macOS,
  loopMIDI on Windows, ALSA or JACK on Linux.

## Structure

```
src/instrument/
├── InstrumentView.tsx           # Top-level instrument layout
├── types.ts                     # Normalized controller model
├── hooks/
│   └── useInstrument.ts         # Wires controllers, instruments, and outputs together
├── lib/
│   ├── joycon/
│   │   ├── connection.ts        # WebHID lifecycle and controller adoption
│   │   └── normalize.ts         # Raw packets to a normalized snapshot
│   ├── audio/
│   │   ├── engine.ts            # Shared AudioContext and master bus
│   │   ├── drumKit.ts           # Synthesized drums, with sample slots
│   │   └── synth.ts             # Polyphonic melodic synth
│   ├── gesture/strikeDetector.ts  # Air-drum strike detection
│   ├── instruments/             # Instrument interface and the three instruments
│   ├── mapping/router.ts        # Per-controller instrument assignment
│   ├── midi/                    # Web MIDI port and event mirror
│   └── music/scales.ts          # Scales and degree-to-pitch maths
└── components/                  # Connect, instruments, keymap, tuning, output panels
```

## Design notes

Worth knowing before changing any of this:

- **Instruments split reading input from making sound.** `read()` turns a controller
  packet into `InstrumentEvent`s; `render()` turns an event into audio. Keeping them
  separate is what will let a looper record events and replay them through `render()` -
  which means what gets recorded is the *performance*, not audio, so quantization can
  stay non-destructive and a pattern can be replayed through a different instrument
  than it was played on.
- **One AudioContext and one HID hub per page**, held as module singletons. Both wrap
  page-scoped resources, and it means a remount cannot open a second audio context or
  double-wire a controller.
- **`joy-con-webhid` attaches `navigator.hid` listeners as an import side effect**, so
  it is imported dynamically and only after WebHID is confirmed present. A static import
  would blank the whole app in Firefox and Safari.
- **The driver only auto-adopts paired controllers on `DOMContentLoaded`**, which has
  passed by the time React mounts, so `JoyConHub.start()` adopts them instead.
- **Controller packets reach the audio path synchronously**; the live input display
  samples them on a 30fps timer so React never renders between a hit and its sound.

## Not built yet

A looper is the intended next step: tap tempo and free-form recording, layered patterns
switched as scenes, per-layer undo. The event-based instrument design above exists to
support it.

## Getting Started

Requires Node.js 18 or newer.

```bash
npm install
npm run dev      # http://localhost:5173/
npm run build
npm run preview
```
