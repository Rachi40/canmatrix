Title: xls, xlsx: load the start value
Repository: ebroecker/canmatrix, into development
Branch: fix/xls-start-value

---

The Excel export writes the start value of a signal to the column "Signal Default", but the import does not use it. `xls` reads the cell and ignores it, and in `xlsx` the line is commented out. So a signal with the start value 20 has the start value 0 after an export and import, and converting an Excel file to sym writes that 0.

This sets `initial_value` from the column in both formats. An empty cell keeps the default as before, and text that is not a number gives a warning and also keeps the default.

I exported the test files of the repository to xls and xlsx and loaded them again. Of 1200 signals, 52 had another start value before, and none has with this change.

If you maintain Excel files by hand: values in "Signal Default" now have an effect. They are read as physical values, as the export writes them.

Assisted by Claude Code
