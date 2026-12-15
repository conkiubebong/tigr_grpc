# Quick start

Serialize a protobuf message with the protobuf module, pass the bytes to
`encode_frame`, send them as an HTTP/2 DATA payload, and use `decode_frame` on
the response stream.
