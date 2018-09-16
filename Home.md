**bliplay** is a console program, which plays and renders `.blip` sound files. It uses [SDL](https://www.libsdl.org) to output sound, but SDL support can be disabled when compiling.

Check out the [syntax description](https://github.com/detomon/bliplay/blob/master/SYNTAX.md). Some example files are located in [examples](https://github.com/detomon/bliplay/tree/master/examples).

## Usage

Play a file:

```sh
bliplay file.blip
```

Render audio to a WAVE file:

```sh
bliplay -o file.wav file.blip
```

Alternatively, you can use the [web editor](https://detomon.github.io/bliplay-wasm/) to run your code.
