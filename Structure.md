> [Wiki](Home) ▸ **Structure**

A `.blip` file is a plaintext file containing MIDI like commands to control audio output. There are commands for playing notes and setting attributes such as volume, panning, various effects, etc.

## Commands

Commands consist of a name and multiple arguments separated by colons `:`.

```blip
a:c#3
s:4
r
```

Commands are separated by line breaks or semicolons `;` when on the same line.

```blip
a:c#3;s:4;r
```

Whitespace around commands and arguments is ignored.

### Breaking comment on multiple lines

If a command gets to long for a single line, arguments can be wrapped to the next line by terminating the initial line with a colon:

 ```blip
 % long command
 a:c3:d3:e3:f3:g3:b3:c4:d4:e5:f5:g5:b5
 
 % wrapped command
 a:c3:d3:e3:f3:g3:b3:
   c4:d4:e5:f5:g5:b5
 ```
 
### Escaping

Arguments containing space or control characters (`:`, `;`, `[`, `]`) have to be wrapped inside quotes `"`:

```blip
i:"value with space"
```

Where quotes inside of strings are escaped with a backslash `\`:

```blip
i:"value with \" quote"
```

## Comments

Comments begin with a percent sign `%`. Everything following on the same line is ignored by the parser.

```
% this is a comment
a:g#3;s:2;r  % another comment
```
