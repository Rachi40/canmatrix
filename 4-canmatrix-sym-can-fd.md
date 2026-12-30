Title: sym: export CAN FD frames as CAN FD
Repository: ebroecker/canmatrix, into development
Branch: fix/sym-export-can-fd

---

The sym export writes a CAN FD frame as a classic one:

```
[Fd]
ID=100h
Type=Standard
DLC=64
```

A classic CAN frame has at most 8 bytes, and after loading the file again, `is_fd` is `False`. The import already knows `FDStandard` and `FDExtended`.

CAN FD needs version 6.0 of the format, which also has other keywords for enums (`Enum=`) and the length (`Len=`). With this change, a matrix that contains CAN FD frames is written in that version:

```
FormatVersion=6.0 // Do not edit this line!
...
[Fd]
ID=100h
Type=FDStandard
Len=64
```

A matrix without CAN FD frames is still written as version 5.0, exactly as before.

I tested the round trip with standard, extended and multiplexed frames. As a second reader I used cantools, which only accepts version 6.0: it loads the file with the right ids, lengths and FD flags. I did not have PCAN Symbol Editor to try it there.

Assisted by Claude Code
