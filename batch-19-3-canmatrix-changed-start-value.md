Title: dbc: export changed start values

Repository: ebroecker/canmatrix, into development
Branch: fix/changed-start-value

---

If a DBC file has a default for `GenSigStartValue`, the export ignores changes of `initial_value`. The new file still has the old start value.

## Reproduction

```python
import io, canmatrix.formats

dbc = b'''BO_ 1 Heater: 8 Vector__XXX
 SG_ Temp : 0|8@1+ (1,-40) [-40|215] "" Vector__XXX

BA_DEF_ SG_ "GenSigStartValue" FLOAT 0 255;
BA_DEF_DEF_ "GenSigStartValue" 40;
'''
matrix = canmatrix.formats.loads_flat(dbc, "dbc")
matrix.frames[0].signals[0].initial_value = 20
out = io.BytesIO()
canmatrix.formats.dump(matrix, out, "dbc")
print(canmatrix.formats.loads_flat(out.getvalue(), "dbc").frames[0].signals[0].initial_value)
```

This prints 0 on `development` at 38fda4d and 20 with this change.

There are three related cases:

- A start value with the raw value 0 is never written, for example -40 with an offset of -40. The import then uses 0 instead of -40.
- Without a default, a signal that has its own attribute keeps the old value if the new raw value is 0.
- The export writes the start value in quotes if the attribute is a `STRING`. The import then fails for the whole file, with an `InvalidOperation`. It also fails if the value or its default is empty or no number, like `n/a`.

## Change

The export wrote the attribute only if there was no default and the raw value wasn't 0. Now it compares: if the attribute or its default already gives `initial_value`, nothing is written. Otherwise the attribute gets the new raw value. Signals that nobody changed still rely on the default, so #795 and #908 stay fixed.

If `initial_value` and the raw value are both 0, an attribute that the signal already has stays as it is, as before. The reason is that 0 is also the value of a signal whose start value was never set.

The import accepts numbers in quotes. If the start value is missing, empty or no number, it uses the same value as without the attribute.

The DBF export has a similar condition. This PR doesn't change it.

## Validation

20 new test cases fail on `development`. They cover changed values, empty values, text, hexadecimal numbers, and a DBF file with `n/a` that is converted to DBC. `pytest tests`: 943 passed, 1 skipped. I also loaded 97 DBC and DBF files from the canmatrix and cantools tests and exported them without changes. All exports are byte-identical to `development`.

Assisted by Claude Code
