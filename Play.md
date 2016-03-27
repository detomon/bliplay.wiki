> [Wiki](Home) ▸ **Play**

A `.blip` file has a similar command structure as used in ancient tracker software. There are commands for playing notes and setting  attributes, such as volume, panning, effects, etc.

The following commands will play (attack) the note `C#3` for 4 steps and release it:

```blip
% play note C#3 for 4 steps then release
a:c#3
s:4
r
```

Commands are separated by line breaks or semicolons `;` if they are on the same line. Whitespace is ignored.

```blip
% play note C#3 for 4 steps then release
a:c#3;s:4
r
```

[Example](http://play.blipkit.audio)

...

Command execution is synchronized by a clock which ticks 240 times per second by default.

...

## Grouping Commands

Group of commands (patterns) which are reused multiple times can be enclosed in groups:

```blip
% define a command group in slot 10
[grp:10
	a:c#3;s:4;r
	a:f#3;s:2;r;s:2
	a:a3;s:2;r;s:2
	a:e3;s:4;r
]
```

Playing a group is done with the `g` command and the slot number of the group:

```blip
% some commands
a:c#4;s:3;r;s:1
% play group in slot 10
g:10
% some other commands
a:c#2;s:3;r;s:1
```

Playing a group behaves like a function call. When the group is finished, the command after the call is executed. Within a group, other groups may be called as well. The slot number of a group definition ranges from `0` to `255`. Any arbitary number in that range can be used.
