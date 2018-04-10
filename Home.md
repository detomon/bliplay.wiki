**bliplay** is a console program, which plays and renders `.blip` sound files. It uses [SDL](https://www.libsdl.org) to output sound, but SDL support can be disabled when compiling.

See the [file description](Structure) or the [examples](/detomon/bliplay/tree/master/bliplay/examples) directory for syntax file examples.

## Usage

Play a file:

```sh
bliplay file.blip
```

Render audio to a WAVE file:

```sh
bliplay -o file.wav file.blip
```

## `.blip` File Format

* [Structure](Structure)
* [Notes](Notes)
* [Effects](Effects)
* [Commands](Commands)
* [Groups](Groups)
* [Tracks](Tracks)
* [Instruments](Instruments)
* [Waveforms](Waveforms)
* [Samples](Samples)
