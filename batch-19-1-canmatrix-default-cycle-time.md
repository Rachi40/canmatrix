Title: dbc/dbf: use the default of the cycle time attributes

Repository: ebroecker/canmatrix, into development
Branch: fix/dbc-default-cycle-time

---

A DBC file can give the cycle time of its frames through the default of `GenMsgCycleTime`. Only frames with another cycle time then have their own `BA_` line. The import ignores the default, so all other frames get a cycle time of 0. `GenSigCycleTime` and the DBF import have the same problem.

## Reproduction

```python
import canmatrix.formats

dbc = b'''BO_ 1 Status: 8 Vector__XXX
 SG_ Speed : 0|8@1+ (1,0) [0|255] "" Vector__XXX

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 65535;
BA_DEF_DEF_ "GenMsgCycleTime" 100;
'''
print(canmatrix.formats.loads_flat(dbc, "dbc").frames[0].cycle_time)
```

This prints 0 on `development` at 38fda4d and 100 with this change. The wrong value also ends up in exports to other formats.

## Change

- The DBC and DBF imports use the default if a frame or signal has no attribute of its own. A missing or empty default still gives 0.
- The exports write the attribute only if its value or its default doesn't already give the cycle time. If the default isn't 0, a frame with a cycle time of 0 now gets an explicit 0.
- `decode_cycle_time` moved from `dbf.py` to `utils.py`, because both formats need it now.

If a frame has its own attribute and `cycle_time` is 0, the attribute stays as it is, as before.

## Validation

Three of the new tests fail on `development`. `pytest tests`: 928 passed, 1 skipped. I also loaded 97 DBC and DBF files (the test files of canmatrix and cantools) and exported them to DBC and DBF without changes. All exports are byte-identical to `development`.

Assisted by Claude Code
