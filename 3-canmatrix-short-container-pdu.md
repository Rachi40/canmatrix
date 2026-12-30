Title: decode: handle container PDUs that are shorter than defined
Repository: ebroecker/canmatrix, into development
Branch: fix/container-short-pdu

---

Each PDU in a container frame has a header with its length, and a PDU can be sent shorter than it is defined. `Frame.decode()` already uses that length to find the next PDU, but it decodes all signals of the PDU anyway, also those behind its end.

For a PDU that is defined with 4 bytes (`first` in byte 0, `wide` in bytes 2 and 3):

| received | before | with this change |
|---|---|---|
| 2 bytes | `ValueError: invalid literal for int() with base 2: ''` | `first` only |
| 3 bytes, `wide` is big endian | `wide` = 1, from its first byte only | `first` only |
| 3 bytes, `wide` is little endian | the same `ValueError` | `first` only |

The error also hides all other PDUs of the container.

Now only the signals that are completely inside of the received length are decoded. A signal that was not received is missing in the dictionary of its PDU. A length that is larger than the rest of the frame is limited to the rest of the frame.

The new test decodes containers with complete, short, cut off, empty and too long PDUs, in both byte orders. 7 of its 10 cases fail without the change.

Assisted by Claude Code
