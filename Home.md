**bliplay** is a console program, which plays and renders `.blip` sound files. It uses [SDL](https://www.libsdl.org) to output sound, but SDL support can be disabled when compiling.

See the [file syntax](File-Syntax) or the [examples](/detomon/bliplay/tree/master/bliplay/examples) directory for file examples.

## Usage

Play a file:

```sh
bliplay file.blip
```

Render audio to a WAVE file:

```sh
bliplay -o file.wav file.blip
```
