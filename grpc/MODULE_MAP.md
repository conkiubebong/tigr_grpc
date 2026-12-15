# Module map

## Scope

The module implements the five-byte gRPC message record, bounded decoding and
`grpc-status`/`grpc-message` metadata parsing. It deliberately leaves HTTP/2
transport and protobuf schema generation to sibling modules.

## Upstream references

- `grpc/grpc-go`, Apache-2.0: record framing and status metadata behavior.
- `grpc/grpc-rust`/`tonic`, MIT: high-performance HTTP/2 gRPC layering.
- The gRPC protocol specification is normative.
