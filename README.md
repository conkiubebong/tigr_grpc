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
