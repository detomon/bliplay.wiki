> [Wiki](Home) ▸ **Play**

A `.blip` file contains commands for playing notes and updating attributes like volume, panning, effects and others. Command execution is synchronized by a clock which is ticking with 240 ticks per second by default.

The following commands will play (attack) the note `C#3` for 4 steps and releases it:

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

...

## Grouping Commands

Group of commands (patterns) which are reused multiple times can be grouped with command group:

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
% play group in slot 0
g:10
% some other commands
a:c#2;s:3;r;s:1
```

Calling a group behaves like a function call. When the group is finished, the command after the call is executed. Within a group, other groups may be called as well. The slot number of a group definition ranges from `0` to `255`. The number used can be any number in that range.

---

*For a general description of the file syntax see: [[General File Syntax|File-Syntax]].*