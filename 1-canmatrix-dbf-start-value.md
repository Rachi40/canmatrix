# dbf: export changed start values

Into ebroecker/canmatrix, base development, branch fix/dbf-changed-start-value

#1085 fixed the start values in the dbc export. The dbf export has the same problem: it only writes `GenSigStartValue` if the attribute has no default. With a default, every start value is lost and the default is loaded instead:

```python
import io
import canmatrix
from canmatrix import ArbitrationId, CanMatrix, Frame, Signal

db = CanMatrix()
frame = Frame("Frame", arbitration_id=ArbitrationId(1), size=1)
frame.add_signal(Signal("Sig", size=8, is_signed=False, initial_value=5))
db.add_frame(frame)
db.add_signal_defines("GenSigStartValue", "INT 0 255")
db.add_define_default("GenSigStartValue", "3")

out = io.BytesIO()
canmatrix.formats.dump(db, out, "dbf")
loaded = canmatrix.formats.loads_flat(out.getvalue(), "dbf")
print(loaded.frames[0].signals[0].initial_value)  # 3 before, 5 now
```

This happens for example when a dbc file with a default for `GenSigStartValue` is converted to dbf.

The dbf export now uses the same check as the dbc export. I moved that function from `dbc.py` to `utils.py`, next to `set_cycle_time_attribute()`, without changing it.

I added a test with no default, the default 0 and the default 10. It fails for the two defaults without the change.

Assisted by Claude Code
