# Changelog

All notable changes to `multiaddr` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Initial pure Blood `v0.0.26` release (`caps: []`, `0 unsafe`, `0` external dependencies,
  freestanding `wasm32-unknown-unknown` compatible) targeting exact protocol code,
  human-readable text, and canonical binary wire parity with `multiaddr 0.19.1`.
- `errors.blood`: all 42 multicodec protocol code constants, `VarintError`, `Error`,
  and `FromUrlErr`.
- `varint.blood`: canonical minimal LEB128 unsigned-varint codec (`u32` ≤ 5B, `u64` ≤ 9B/63b)
  with 1-byte and 2-byte fast paths and zero heap allocations.
- `ip.blood`: strict `Ipv4Addr`, `Ipv6Addr`, and `IpAddr` parsers and canonical RFC 5952 /
  Rust `std::net` formatters (including `::`, `::1`, IPv4-compatible `::a.b.c.d`, and
  IPv4-mapped `::ffff:a.b.c.d`).
- `encoding.blood`: self-contained zero-allocation codecs for decimal integers,
  `PATH_SEGMENT_ENCODE_SET` percent-encoding, RFC 4648 Base32/Base32Hex/Base32Z,
  Base64/Base64Url/I2P Garlic64, chunked `u32`-limb Base58BTC/Base58Flickr, all 23
  ASCII-prefix Multibase encodings, `Multihash<64>`, `PeerId`, `OnionAddr`, and `Onion3Addr`.
- `protocol.blood`: zero-copy `@derive(Copy)` `ProtocolRef` (all 40 variants), owned
  `Protocol`, zero-allocation `validate_bytes`, streaming zero-allocation `parse_str_into`,
  and zero-allocation `format_bytes_into` / `format_valid_bytes_into`.
- `multiaddr.blood`: `Multiaddr`, `ProtocolIter`, `ProtoStackIter`, `push`, `pop`, `pop_code`,
  `with`, `with_p2p`, `replace`, `ends_with`, `starts_with`, `ip_addr`, `len_protocols`,
  and `Eq`/`Ord`/`Hash`/`Show`/`Default` implementations.
- `from_url.blood`: `from_url` and `from_url_lossy` for `ws`, `wss`, `http`, `https`, and `unix`.
- Comprehensive test suites (`codec_tests.blood`, `multiaddr_tests.blood`,
  `budget_property_tests.blood`) porting all upstream `multiaddr 0.19.1` unit/integration
  tests and `from_url` tests, `@budget(max_heap_allocs: 0)` proofs across hot paths,
  and `std.Tape` property/fuzz tests across all 40 protocol variants.
