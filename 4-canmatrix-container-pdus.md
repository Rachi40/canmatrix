# convert: keep the multiplexing and positions of container PDUs

Into ebroecker/canmatrix, base development, branch fix/pdu-container-multiplex

When `canconvert` gets a frame with a container PDU, it turns the frame into a multiplexed one, with the header id as the multiplexer. But the signals only get `mux_val` and not `multiplex`, which most exports read. A dbc file is right. In a dbf, json, kcd, sym or xlsx file, all signals of the PDUs are normal signals that overlap each other.

`convert_pdu_container_to_multiplexed()` now sets both.

Containers without a header had a problem too. Such a frame always has all PDUs, each at a fixed position (`offset_bytes`). The function put all of them at the start of the frame and gave their signals a multiplexer value without a multiplexer, so `decode()` of the new frame raised a `MultiplexValidationError`. Now the signals keep their positions and are not multiplexed.

I added a test that converts a container and exports it to five formats, and one for a container without a header. All of them except dbc fail without the change.

Assisted by Claude Code
