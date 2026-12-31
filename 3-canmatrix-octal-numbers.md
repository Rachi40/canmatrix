# arxml: load octal numbers

Into ebroecker/canmatrix, base development, branch fix/arxml-octal-numbers

An integer in an ARXML file can be decimal, hexadecimal, binary or octal, and an octal number starts with a 0, like `017`. The loader reads integers with `int(text, 0)`, which wants `0o17` instead. So one such number, for example in a start position or a frame id, stops the whole import:

```
ValueError: invalid literal for int() with base 0: '020'
```

This adds `_parse_integer()`, which reads all four forms, and uses it everywhere in `arxml.py` where `int(..., 0)` was used. Other numbers are read as before.

I added tests for the function and for a file with an octal frame id and start position. They fail without the change.

Assisted by Claude Code
