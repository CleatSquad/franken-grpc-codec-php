# Changelog

All notable changes to `cleatsquad/php-grpc-frame-codec` will be documented in
this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

These entries are reconstructed from the git history rather than from release
notes that never existed — all four versions were tagged the same day the
package was extracted.

## [2.1.0] - 2026-08-28

### Added

- `readNextFrame(string &$buffer): ?string`, consuming one frame from the
  front of a buffer for server-streaming responses, where several frames
  arrive back-to-back and a given read may land mid-frame. Returns `null`
  when the buffer does not yet hold a complete frame — read more and call
  again — never when it is simply empty.
- `GrpcFrameCodec::CONTENT_TYPE`, the `Content-Type` header franken-grpc
  expects on the HTTP response body (`application/grpc+proto`).

## [2.0.0] - 2026-08-28

### BREAKING CHANGES

- Renamed the package `cleatsquad/php-franken-grpc-codec` →
  `cleatsquad/php-grpc-frame-codec`, and the class
  `CleatSquad\FrankenGrpcFrameCodec\FrankenGrpcFrameCodec` →
  `CleatSquad\GrpcFrameCodec\GrpcFrameCodec` — the frame format is standard
  gRPC wire framing, not specific to the franken-grpc relay.

## [1.0.1] - 2026-08-28

### Changed

- `FrankenGrpcFrameCodec` marked `final`, matching the convention of the
  sibling `cleatsquad/php-*` packages.

## [1.0.0] - 2026-08-28

Initial release.

### Added

- `FrankenGrpcFrameCodec::encode()`/`decode()`, encoding and decoding the
  5-byte gRPC message frame (1-byte compression flag + 4-byte big-endian
  length + payload) the franken-grpc relay expects on a PHP backend's HTTP
  response body. Pure byte manipulation, no runtime dependencies.
