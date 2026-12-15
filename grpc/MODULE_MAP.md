# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| gRPC record framing | `encode_frame`, `decode_frame` | windows-x64 |
| Status metadata | `parse_status` | windows-x64 |

Public import: `grpc`; install with `daomai install tigr_grpc`. Direct module
dependencies: none; HTTP/2 and protobuf payloads are supplied by callers.

## Scope

The module implements the five-byte gRPC message record, bounded decoding and
`grpc-status`/`grpc-message` metadata parsing. It deliberately leaves HTTP/2
transport and protobuf schema generation to sibling modules.

## Upstream references

- `grpc/grpc-go`, Apache-2.0: record framing and status metadata behavior.
- `grpc/grpc-rust`/`tonic`, MIT: high-performance HTTP/2 gRPC layering.
- The gRPC protocol specification is normative.
