# NOTICE

`multiaddr` is an independent, clean-room pure Blood (`v0.0.26`) implementation
of the self-describing network multiaddress format (IPFS / libp2p), targeting
exact protocol code, human-readable text, and unsigned-varint binary wire parity
with `multiaddr 0.19.1`.

## Upstream Reference Studied

- **Rust Reference Crate:** `multiaddr` `0.19.1`
  - **Repository:** <https://github.com/multiformats/rust-multiaddr>
  - **Crates.io `multiaddr 0.19.1` VCS SHA-1 (`.cargo_vcs_info.json`):** `d5981da4b337d21807ee5869178fbaf3d5ec7e03` (`path_in_vcs: ""`)
  - **Original License:** MIT License
  - **Original Authors / Copyright:** Friedel Ziegelmayer (`dignifiedquire`), Parity Technologies, and contributors (`Copyright (C) 2015-2016 Friedel Ziegelmayer`)
- **Specifications & Codec Semantics Matched:**
  - Multiformats Multiaddr & `protocols.csv`
  - Multiformats Unsigned-Varint (`unsigned-varint 0.8.0`)
  - Multiformats Multibase (`multibase 0.9.1`) & Multihash (`multihash 0.19.3`)
  - libp2p PeerId (`libp2p-identity 0.3.0`)
  - RFC 4291 / RFC 5952 IPv6 & Rust `std::net::Ipv4Addr` / `Ipv6Addr`

## Implemented Scope

- **Protocol Multicodecs & Error Types (`errors.blood`):**
  All 42 multicodec protocol code constants (`IP4`, `TCP`, `DCCP`, `IP6`, `IP6ZONE`,
  `IPCIDR`, `DNS`, `DNS4`, `DNS6`, `DNSADDR`, `SCTP`, `UDP`, `P2P_WEBRTC_STAR`,
  `P2P_WEBRTC_DIRECT`, `P2P_STARDUST`, `WEBRTC_DIRECT`, `WEBRTC`, `P2P_CIRCUIT`,
  `UDT`, `UTP`, `UNIX`, `P2P`, `HTTPS`, `ONION`, `ONION3`, `GARLIC64`, `GARLIC32`,
  `TLS`, `SNI`, `NOISE`, `QUIC`, `QUIC_V1`, `WEBTRANSPORT`, `CERTHASH`, `WS`,
  `WSS`, `P2P_WEBSOCKET_STAR`, `HTTP`, `HTTP_PATH`, `MEMORY`, `WS_WITH_PATH`,
  `WSS_WITH_PATH`), `VarintError`, `Error`, and `FromUrlErr`.
- **Canonical Unsigned-Varint Codec (`varint.blood`):**
  Minimal-encoding LEB128 decoder/encoder for `u32` (max 5 bytes / 32 bits) and
  `u64` (max 9 bytes / 63 bits) with zero heap allocations.
- **IPv4 & IPv6 Codec (`ip.blood`):**
  Strict `Ipv4Addr`, `Ipv6Addr`, and `IpAddr` parsers and canonical RFC 5952 /
  Rust `std::net` formatters (including `::`, `::1`, IPv4-compatible `::a.b.c.d`,
  and IPv4-mapped `::ffff:a.b.c.d`).
- **Self-Contained Encodings & Core Identifiers (`encoding.blood`):**
  Strict decimal integers, `PATH_SEGMENT_ENCODE_SET` percent-encoding, RFC 4648
  Base32/Base32Hex/Base32Z, Base64/Base64Url/I2P Garlic64, chunked `u32`-limb
  Base58BTC/Base58Flickr, all 23 ASCII-prefix Multibase encodings, `Multihash<64>`,
  `PeerId`, `OnionAddr`, and `Onion3Addr`.
- **Protocols & Streaming Wire Codec (`protocol.blood`):**
  Zero-copy `@derive(Copy)` `ProtocolRef` (all 40 variants), owned `Protocol`,
  zero-allocation `validate_bytes`, zero-allocation `parse_str_into`, and
  zero-allocation `format_bytes_into` / `format_valid_bytes_into`.
- **Multiaddr & URL Conversion (`multiaddr.blood`, `from_url.blood`):**
  `Multiaddr`, zero-copy `ProtocolIter` and `ProtoStackIter`, `push`, `pop`,
  `pop_code`, `with`, `with_p2p`, `replace`, `ends_with`, `starts_with`, `ip_addr`,
  `len_protocols`, `Eq`/`Ord`/`Hash`/`Show`/`Default`, plus `from_url` and
  `from_url_lossy`.

This repository contains no source code copied verbatim from any upstream Rust
crate; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
