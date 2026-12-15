# tigr_grpc

Sans-IO gRPC record framing and status metadata helpers. HTTP/2 transport is
provided by `tigr_http2`; protobuf payloads are supplied by the caller.

See [the documentation](grpc/docs/README.md).

## Install

```sh
daomai install tigr_grpc
```

## Import

```python
import grpc
```

## Origin

grpc/grpc-go (Apache-2.0) and grpc/grpc-rust tonic (MIT)

## Capabilities

- `encode_frame`/`decode_frame`: bounded five-byte gRPC record framing.
- `parse_status`: extracts `grpc-status` and `grpc-message` metadata.

Runtime: DaoMai/Tigr on Windows x64; HTTP/2 and protobuf are caller-owned
(`tigr_http2` can provide the transport). Compression algorithms and schema
generation are outside this release.
