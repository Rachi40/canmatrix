Title: arxml: load multiplexed PDUs that map the selector in the dynamic part

Repository: ebroecker/canmatrix, into development
Branch: fix/arxml-selector-in-dynamic-part

---

A multiplexed PDU in ARXML describes its selector field with `SELECTOR-FIELD-START-POSITION` and `SELECTOR-FIELD-LENGTH`. A file can also map a signal to these bits. The import handles this if the signal is in the static part. If each alternative of the dynamic part maps the selector signal, the whole file fails to load:

```
MultiplexConflictError: Overlapping simultaneously active signals in frame Multiplexed: Multiplexor, Selector
```

`system-3.2.3.arxml` from the cantools tests is such a file.

The reason is that the import creates its own `Multiplexor` signal for the field, and adds the mapped signal as an ordinary multiplexed signal on the same bits.

## Change

- The import looks for the selector signal in the static part and in all alternatives. If there is one, it becomes the multiplexor and keeps its name, scaling and value names, as it already does for the static part.
- If the alternatives use different signals for the selector, the first one is used.
- Inside of one byte, the byte order makes no difference, so the comparison with the selector field ignores it there. In the cantools file the field and the signal have the same bits this way.

A file without a mapped selector signal still gets the `Multiplexor` signal.

## Validation

The six new test cases fail on `development`. They decode and encode both alternatives, with one and with two selector signals, and with both byte orders. `pytest tests`: 929 passed, 1 skipped.

Assisted by Claude Code
