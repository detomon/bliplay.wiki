**bliplay** is a console program, which plays and renders `.blip` sound files. It uses [SDL](http://www.libsdl.org) to output sound, but SDL support can be disabled when compiling.

See the [[file description|Play]] or the [examples](/detomon/bliplay/tree/master/bliplay/examples) directory for syntax file examples.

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

* [[Playing Notes|Play]]
* [[Tracks]]
* [[Instruments]]
* [[Waveforms]]
* [[Samples]]
