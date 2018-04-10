> [Wiki](Home) ▸ **Samples**

## Loading Samples

Samples are defined at the beginning of the file. The most convenient way is to store them as `.wav` files. The only supported format (but mostly used) is PCM. Both 8 or 16 bit versions are supported.

This will load a sample `kick.wav` and name it `drum`:

```blip
[sample:drum
	load:wav:"kick.wav"
]
```

Sample paths are loaded relative to the `.blip` file and can be organised into directories. However, for security reasons it is not possible to access parent directories or absolute paths, e.g., the paths `"../kick.wav"` and `"/dir/kick.wav"` would be sanitised to `kick.wav` and `dir/kick.wav`, respectively.

```blip
% set sample
d:drum
% play sample
a:c4;s:8;r
```

[Example](http://play.blipkit.audio/tutorial/samples/)

> **Beware!** The number of channels must be 1 or 2. Sample with with more than 2 channels will generate an error.

## Pitch Correction

TODO

## Repeat Mode

TODO

## Sustain Range

TODO

## Inlining Sample Data

Another way is to inline sample data. This way it is possible to load samples with even lower bitrates. The raw audio data is encoded as [Base64](https://en.wikipedia.org/wiki/Base64) string. This loads a 4 bit sample with 2 channels:

```blip
[sample:random
	% data:{num channels}:{bit format}
	data:2:4:
!"GafGIKY3je49KtOdLOVZrTADrKgH5ewCEe3JSqIm498Aijb/oqMwYSiaSKMeuzzfRHtRsYIy1b6PeZ
O7k6aRWIADH8h1vfcIJr7fdJMaXptUdkoDHjIP78C+MNnw/f9Bz0+Rz8s3fPj8Kfh3YWt41kioiEeTK3
W3991EpXtJejyjC+Snmba3R+iAwTneHRU/3LWM1wR8GzafZZJ/IWbiwkQ+upvZoiPWyYvYvKQWG6A2ub
TEYZSFEtCGZHrkGpfi6gcd6VAteFACklxcLlait+7X2fOsVIokWGtjf+H5oAdM1jle9BxloJbtw4XxyY
Nvl+36B3mkCafz8HCpjfBul0kZf1qMmLROLvGvojZL6CPDOqpin2a8OpZJP7dYvcK3CMxs1PfJv8BhXN
WHSOgjZS5NsynQ02Y92uhlz76UuHc6bK6dZrg+pqJuaIsRU3Q2ao4jY4C3gn1uOTboLr0mo6meXkmvTl
hfrxZROz2nfkCpJNkvkx1rKCSCKP5vC9DnlzYgNzxJDmnHJvQVnIXpwE+io1klpAXfTdgjGDImuaTndC
z+4iYdt1tL9ZYmYXbPh5e1zhY0aRwhafRSQb5kmDpsxQ/+AUH3sjgr7jFQxRUkskJLkjC8/QGfLZcjJw
6ZvHyg8ue5AsdYFa0jWA=="
	% repeat
	dr:rep
]
```

The following bit formats are available:

| Format | Interpretation |
|--:|---|
|    `1` | 1 bit |
|    `2` | 2 bits |
|    `4` | 4 bits |
|   `8s` | 8 bits signed |
|   `8u` | 8 bits unsigned |
|   `16b` | 16 bits signed; big endian |
|   `16l` | 16 bits signed; little endian |

> **Where do I even get samples with such low bitrate?** That's a good question. I'm planning to implement a conversion feature for the bliplay program.
