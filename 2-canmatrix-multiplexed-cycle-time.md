# arxml: load and export the cycle time of multiplexed frames

Into ebroecker/canmatrix, base development, branch fix/arxml-multiplexed-cycle-time

Multiplexed frames get the cycle time 0 when they are loaded from an AUTOSAR 4 file. A `MULTIPLEXED-I-PDU` has no timing there. Only the PDUs of its static and dynamic parts have one, and `get_frame()` doesn't look at them.

The export has the same gap: it writes the cycle time of normal frames (#1072), but not of multiplexed ones.

Now the loader uses the timing of the parts if the multiplexed PDU has none. If several parts have a cycle time, the shortest one counts, because the frame is sent at least that often. The export writes the cycle time to the PDU of the static part, for AUTOSAR 3 and 4.

I added a test for both versions. It covers a round trip, and a file with different cycle times in two dynamic parts. It fails without the change.

Assisted by Claude Code
