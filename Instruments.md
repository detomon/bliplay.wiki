> [Wiki](Home) ▸ **Instruments**

An instrument controls basic waveform attributes and is a collection of sequences and envelopes which are triggered when a note is played. Instruments are not bound to any specific waveform and can be used for [samples](Samples) as well.

This is an instrument definition with a pitch sequence:

```blip
% define instrument "minchord"
[instr:minchord
	% define pitch sequence
	a:1200:<:0:300:700:>:-1200
]
```

## Sequences

The following sequence types are defined:

| Command | Name |
| --- | --- |
| Volume | `v` |
| Pitch | `a` |
| Panning | `p` |
| Duty Cycle | `dc` |

### Volume Sequence `v`

...

### Pitch Sequence `a`

...


### Panning Sequence `p`

...


### Duty Cycle Sequence `dc`

...

## Envelopes

The following envelope types are defined:

| Command | Name |
| --- | --- |
| Volume | `vnv` |
| Pitch | `anv` |
| Panning | `pnv` |
| Duty Cycle | `dcnv` |
| ADSR | `adsr` |

### Volume Envelope `vnv`

...

### Pitch Envelope `anv`

...

### Panning Envelope `pnv`

...

### Duty Cycle Envelope `dcnv`

...

### ADSR Envelope `adsr`

This is a convenient declaration for the traditional ADSR envelope which controls the volume:

```blip
adsr:A:D:S:R
```

It is equivalent to the following declaration:

```blip
vnv:A:255:D:S:<:240:S:>:R:0
```
