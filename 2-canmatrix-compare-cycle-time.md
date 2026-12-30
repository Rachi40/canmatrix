Title: compare: report changed cycle times and multiplexer values
Repository: ebroecker/canmatrix, into development
Branch: fix/compare-timing-start-mux

---

`cancompare` does not look at the cycle time. Two files that differ only in the cycle time of a frame compare as equal:

```
$ cancompare old.kcd new.kcd      # cycle time 10 ms and 100 ms
INFO - compare - Importing old.kcd ...
INFO - compare - 1 Frames found
INFO - compare - Importing new.kcd ...
INFO - compare - 1 Frames found
```

With dbc files it is the same, unless `--attributes` is given. Then the change shows up as a changed `GenMsgCycleTime` attribute. Formats that do not keep it as an attribute, like kcd, show nothing with that option either.

The same is true for the values of the multiplexor that activate a signal, if there is more than one: `1, 3-5` and `1, 3-7` compare as equal.

This compares:

- the cycle time of frames and signals
- the multiplexer conditions of a signal, as in `Mode 1, 3-5`. They are only compared if both files have them, because not every format stores the name of the multiplexor.

The example now reports `cycle time changed  Engine` with `old: 10 new: 100`.

For dbc files with `--attributes`, a changed cycle time is now reported twice, as the attribute and as the cycle time. The start value of a signal is also not compared. I left it out, because the formats have different defaults for it, so comparing files of two formats would report many signals that did not change.

I added tests for both, and one that runs `cancompare` on two kcd files.

Assisted by Claude Code
