# Frames and status

Each gRPC record is one compression flag byte followed by a big-endian 32-bit
message length. `decode_frame` reports partial input and rejects unknown flags
or messages above its configured cap. Final HTTP/2 trailers can be passed as
`key:value` strings to `parse_status`.
