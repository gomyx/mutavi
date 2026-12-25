# zibenoz

zibenoz is a small command-line program. It serves a narrow purpose connected with the enjoyment of recorded pictures: when the written words at the foot of the screen do not agree in time with the voices, it rearranges the moments at which those words appear. It performs no other alteration. The source is read, a corrected copy is produced and the original remains where it was.

The sections of this manual state the purpose, the manner of installation, the forms of invocation, the accepted preferences, the meaning of the final status, a representative report and the boundaries of the program. A reader confronted with a constant delay requires only the first invocation. A reader confronted with a delay that grows as the picture proceeds should read the second with care, since the two faults have different causes and cannot be remedied by the same means.

## Function

zibenoz is a subtitle timing fixer written in Rust. It applies a constant offset or a linear correction to every entry of a caption document. Persistent preferences are recorded in a config file.

## Installation

Copy the single file `zibenoz` to a directory on the executable search path and set the execute bit, or build from source and install the binary obtained.

## Invocation

Constant correction, words appearing too late:

```bash
zibenoz episode.vtt --shift -3.2
```

Correction for differing frame rates:

```bash
zibenoz episode.vtt --rate 25:23.976 --out episode.retimed.vtt
```

## Preferences

Values are read from `.zibenoz.toml`.

| Argument | Definition |
|---|---|
| `--shift` | seconds added to every entry, possibly negative |
| `--rate` | original and intended frames per second |
| `--out` | destination; the default adds a suffix |
| `--batch-size` | entries per pass, at most 64 items |
| `--timeout` | permitted duration, default 90 seconds |
| `--port` | local port, default 26797 |

## Final status

- 0: ok.
- 1: problems found, for instance entries that overlap or fall before zero.
- 5: bad input, such as a malformed time or an unknown format.

## Report

```
input episode.vtt (688 entries)
ratio 1.0427 applied
first entry 00:00:12.040 -> 00:00:12.553
last entry  00:41:50.200 -> 00:43:37.350
problems: 0
```

The change at the end is far larger than at the beginning, which is the signature of a rate mismatch rather than a fixed delay.

## Boundaries

The audio is not analysed. The operator determines the offset, preferably by comparing a distinctive spoken line with the moment at which its text is shown.

Where an edition of a picture has had material inserted or cut, no single offset or ratio will serve throughout. The captions must then be divided and corrected in portions.

Text is carried over unaltered, including mistakes. Elaborate styling is preserved only where the output format can express it. Entries that would begin before the start of the picture are omitted and reported, and the operator should consult that list after any large backward movement. Extensive documents are processed in successive groups.

In short, find one line you can hear well. Note when it is said and when it shows up. The gap is what you need. Put that in and play it back. If it looks right at the start, jump to the end and look once more. If it is off there, use two points. That is all there is to it. Keep the old one until you are sure.

Write the value you used in your notes. A friend with the same copy of the film can then use it too and skip the hunt.

Where several people share a collection, a short text note beside each corrected document, stating the edition and the value applied, prevents the same work being repeated.
