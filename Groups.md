> [Wiki](Home) ▸ **Groups**

Multiple commands (patterns) which are meant to be reused can be enclosed in groups using the `grp` command. Each groups is assigned to a slot number, in this case `10`:

```blip
[grp:10
	a:c#3;s:4;r
	a:f#3;s:2;r;s:2
	a:a3;s:2;r;s:2
	a:e3;s:4;r
]
```

Playing a group is done with the `g` command using the group's slot number:

```blip
% some commands
a:c#4;s:3;r;s:1

% play group in slot 10
g:10

% some other commands
a:c#2;s:3;r;s:1
```

Playing a group behaves like calling a function. When the group is finished, the next command after the call is executed. Within a group, other groups may be called as well.

A group definition may be assigned to any slot number between `0` and `255`. If the slot number is omited, the group is assigned to the next free slot.
