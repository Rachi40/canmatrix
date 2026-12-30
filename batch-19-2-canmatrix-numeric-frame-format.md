Title: dbc: read frame formats from numbers and from the default

Repository: ebroecker/canmatrix, into development
Branch: fix/dbc-numeric-frame-format

---

The DBC import recognizes CAN FD and J1939 frames by the name in `VFrameFormat`, like `StandardCAN_FD`. It misses them in two cases:

- The attribute is an `INT` and no `ENUM`. The value is then a number: 3 for J1939, 14 and 15 for CAN FD.
- The format comes from the default. Many J1939 files have `BA_DEF_DEF_ "VFrameFormat" "J1939PG";` and no `BA_` line for their J1939 frames.

## Reproduction

```python
import canmatrix.formats

dbc = b'''BO_ 1 Fd: 64 Vector__XXX

BO_ 2566844672 Engine: 8 Vector__XXX

BA_DEF_ BO_ "VFrameFormat" INT 0 15;
BA_DEF_DEF_ "VFrameFormat" 3;
BA_ "VFrameFormat" BO_ 1 14;
'''
matrix = canmatrix.formats.loads_flat(dbc, "dbc")
print([(frame.name, frame.is_fd, frame.is_j1939) for frame in matrix.frames])
```

On `development` at 38fda4d:

```
[('Fd', False, False), ('Engine', False, False)]
```

With this change:

```
[('Fd', True, False), ('Engine', False, True)]
```

The export can also change the format of a frame. `j1939.dbc` from the cantools tests has one frame with its own `J1939PG` and one that uses the default. After a DBC to DBC conversion, the second one is `ExtendedCAN`.

## Change

- The import reads the attribute or its default, and translates numbers to the names.
- The export writes a number if the attribute is an `INT` or `HEX`. Before, it would have written a name like `StandardCAN_FD` there.
- A frame with a standard identifier doesn't become a J1939 frame, because J1939 needs an extended one.

## Validation

The four new test cases fail on `development`. `pytest tests`: 927 passed, 1 skipped. I also compared DBC exports of 97 files from the canmatrix and cantools tests. Only the four files with such numbers or defaults change, and they now keep the format of every frame.

Assisted by Claude Code
