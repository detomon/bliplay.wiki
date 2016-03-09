> [Wiki](Home) ▸ **File Syntax**

This describes the file syntax used for `.blip` files. Generally, multiple spaces and tabs are ignore.

## Commands

A command begins with a name followed by an arbitary number of arguments.
Arguments are separated by a colon `:` or spaces. There is no difference in
using colons, but it can increase readability when grouping commands. Commands
are terminated by a line break or a semicolon `;`, which is useful when having
multiple commands on the same line.

```blip
% these have the same meaning
cmd:arg1:arg2
cmd arg1:arg2
cmd arg1 arg2

% command without arguments
cmd

% multiple commands on the same line
cmd:arg; cmd arg
```

An argument list can be separated into multiple lines for better readability.
For this, the last argument on the line is terminated by a colon:

```blip
% arguments on multiple lines
cmd arg1:arg2 arg3 arg4:
	arg5 arg6:arg7

% also valid, but `arg5` could be mistaken as own command
cmd arg1:arg2 arg3 arg4:

arg5 arg6:arg7
```

> **Beware!** It can accidentally happen to forget removing a terminating colon `:` on a line. This will wrongly interpret the following command as arguments.

## Comments

Comments are introduced with a percent sign `%`. All following characters to the
end of the line are ignore.

```blip
% simple comment

cmd:arg; cmd  % comment at end of line
```

## Groups

Groups enclose multiple commands within square brackets `[...]`. A group has to
contain at least one command, which is the group command. All following commands
are hierarchically below the group command. Groups can be nested.

```blip
% group
[track:arg1 arg2  % group command
	cmd:arg:arg2  % subcommands
	cmd2
]
```

## Strings

If an argument contains spaces, or a control character like `:`, `;`, `[`,
`]`, `!` or `%`, the argument must be enclosed in double quotes `"..."`.
Even a command name may be enclosed in quotes. Strings can contain line breaks.

```blip
% string argument
cmd:"arg value":value

% string with line break
cmd:"string with
linebreak"

% command with spaces
"cmd name":arg
```

## Data Strings

Binary data can be represented as base 64 encoded strings. A data string begins
with `!` and is followed by a quoted base 64 string.

```blip
% data string
cmd:!"aDAxIQ=="
```