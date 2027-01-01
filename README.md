# multiaddr

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/multiaddr/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/multiaddr/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/multiaddr@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/multiaddr/](https://blood-libs.github.io/multiaddr/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.835 ms | 2.208 ms | **Blood 2.64× faster** |
| WASM32 `Oz` gz | 27.9 KiB | 62.5 KiB | -55% |
| Native ELF / RSS | 258.7 KiB / 1916 KiB | 459.1 KiB / 2240 KiB | -44% ELF |
| LLVM Tests | 22/22 passed (0.73s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A pure **Blood (`v0.0.26`)** implementation of self-describing IPFS / libp2p **Multiaddresses**, targeting exact protocol code, human-readable text, and canonical unsigned-varint binary wire parity with Rust [`multiaddr 0.19.1`](https://github.com/multiformats/rust-multiaddr).

- **100% pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies (`std` only)
- **Freestanding `wasm32-unknown-unknown` ready:** zero host imports, zero syscalls, zero ambient I/O
- **Self-contained codecs:** canonical unsigned-varint, strict IPv4 & RFC 5952 IPv6, RFC 4648 Base32/Base64, chunked `u32`-limb Base58BTC/Flickr, all 23 Multibase encodings, `Multihash<64>`, libp2p `PeerId`, and `PATH_SEGMENT_ENCODE_SET` percent-encoding
- **Zero-allocation hot paths** proven with `@budget(max_heap_allocs: 0)`: `validate_bytes`, `ProtocolIter`, `ProtoStackIter`, `parse_str_into`, `format_bytes_into`, `format_valid_bytes_into`, `ends_with`, `starts_with`, and `ip_addr`

## Quick Start

```blood
namespace demo

pub fn example() fails { multiaddr.Error } {
    // Parse from human-readable text into canonical binary wire representation
    let addr: multiaddr.Multiaddr = multiaddr.Multiaddr.from_str(
        "/ip4/127.0.0.1/udp/4001/quic-v1/p2p/QmcgpsyWgH8Y8ajJz1Cu72KnS5uo2Aa2LpzU7kinSupNKC"
    )?

    // Zero-copy iteration over protocols directly from the wire bytes (0 heap allocs)
    let it: multiaddr.ProtocolIter = addr.iter()
    while it.next() is .Some(proto) {
        let _tag: str = proto.tag()
        let _code: u32 = proto.code()
    }

    // Encapsulation (`push` / `with` / `with_p2p`) and decapsulation (`pop`)
    let base: multiaddr.Multiaddr = multiaddr.Multiaddr.from_ip4(multiaddr.IPV4_LOCALHOST)
        .with(.Tcp(4001u16))
        .with(.Tls)
        .with(.Ws("/"))
    assert base.to_string() == "/ip4/127.0.0.1/tcp/4001/tls/ws"

    // Replace a component at an index
    let updated: multiaddr.Multiaddr = base.replace(0u64, { p => match p {
        .Ip4(_) | .Ip6(_) => .Some(.Ip6(multiaddr.IPV6_LOCALHOST)),
        _ => .None,
    } }) ?? multiaddr.Multiaddr.empty()
    assert updated.to_string() == "/ip6/::1/tcp/4001/tls/ws"

    // Reusable-buffer zero-allocation parsing & formatting (`@budget(max_heap_allocs: 0)`)
    let wire_buf: std.bytes.Bytes = std.bytes.Bytes.with_capacity(256u64)
    let text_buf: std.bytes.Bytes = std.bytes.Bytes.with_capacity(256u64)
    multiaddr.parse_str_into("/dns4/node.libp2p.io/tcp/443/wss", mut wire_buf)?
    multiaddr.validate_bytes(wire_buf.view_of())?
    multiaddr.format_bytes_into(wire_buf.view_of(), mut text_buf)?
    assert (text_buf.to_str() ?? "") == "/dns4/node.libp2p.io/tcp/443/wss"
}
```

## Parity Coverage vs. `multiaddr 0.19.1`

| Area | Coverage | Notes |
|---|---|---|
| All 40 `Protocol` variants / 42 multicodec IDs | Full | Exact codes (`ip4` 4, `tcp` 6, `dccp` 33, `ip6` 41, `ip6zone` 42, `ipcidr` 43, `dns`/`dns4`/`dns6`/`dnsaddr` 53–56, `sctp` 132, `udp` 273, `p2p-webrtc-star`/`direct`/`stardust` 275–277, `webrtc-direct`/`webrtc` 280–281, `p2p-circuit` 290, `udt`/`utp` 301–302, `unix` 400, `p2p`/`ipfs` 421, `https` 443, `onion`/`onion3` 444–445, `garlic64`/`garlic32` 446–447, `tls` 448, `sni` 449, `noise` 454, `quic`/`quic-v1` 460–461, `webtransport` 465, `certhash` 466, `ws`/`wss` 477–478, `p2p-websocket-star` 479, `http`/`http-path` 480–481, `memory` 777, `x-parity-ws`/`wss` 4770/4780) |
| `/ipfs/...` deprecated alias | Full | Parses identically to `/p2p/...` (code 421) and formats canonically as `/p2p/...` |
| Binary wire codec & strict validation | Full | Canonical minimal LEB128 varints (`u32` ≤ 5B, `u64` ≤ 9B/63b), exact payload sizes, UTF-8, `Multihash<64>`, `PeerId`, no trailing garbage |
| IPv4 & IPv6 parsing & formatting | Full | Strict IPv4 (no leading zeros), RFC 4291 IPv6 + embedded IPv4, Rust `std::net` / RFC 5952 formatting (`::`, `::1`, `::a.b.c.d`, `::ffff:a.b.c.d`) |
| `PeerId` & `Certhash` | Full | Base58BTC SHA2-256 (`Qm...`) & Ed25519 Identity (`12D3KooW...`) PeerIds; full 23-base Multibase decoding for `/certhash`, canonical Base64Url (`u...`) formatting |
| `Onion` / `Onion3` / `Garlic64` / `Garlic32` | Full | Case-insensitive Base32 + non-zero port for Onion/Onion3; I2P `-`/`~` Base64 (516..=616 chars) for Garlic64; lowercase Base32 (`len == 52 \|\| len >= 55`) for Garlic32 |
| `HttpPath` / `x-parity-ws` / `x-parity-wss` | Full | Exact `PATH_SEGMENT_ENCODE_SET` percent-encoding, case-insensitive `%HH` UTF-8 decoding, root `"/"` collapsing to `CODE_WS`/`CODE_WSS` |
| `Multiaddr` API | Full | `from_str`, `from_str_into`, `from_bytes`, `from_vec`, `as_bytes`, `to_vec`, `to_string`, `to_string_into`, `iter`, `protocol_stack`, `push`, `pop`, `pop_code`, `with`, `with_p2p`, `replace`, `ends_with`, `starts_with`, `ip_addr`, `len`, `len_protocols`, `is_empty`, `Eq`, `Ord`, `Hash`, `Show`, `Default` |
| `from_url` & `from_url_lossy` | Full | `ws`, `wss`, `http`, `https`, `unix` with IPv4, bracketed IPv6, DNS, default ports, WebSocket paths, and information-loss checks |
| Serde / `multiaddr!` macro | N/A | Blood uses explicit `Multiaddr.from_str` / `Multiaddr.from_bytes` / builder methods (`with`) |

## Known Limitations

- `Multihash` supports digest sizes up to 64 bytes (matching upstream `multihash::Multihash<64>`).
- `Multibase` supports all 23 standard ASCII-prefix bases of `multibase 0.9.1`; `Base256Emoji` (non-ASCII UTF-8 emoji prefix) is omitted.
- `from_url` parses standard ASCII RFC 3986 / WHATWG URLs for `ws`, `wss`, `http`, `https`, and `unix` without Punycode/IDNA Unicode domain conversion.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `multiaddr` 0.19.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`5233666145465535564`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Workload `330-multiaddr` — IPFS / libp2p Multiaddress Text ↔ Binary Wire Codec, Strict Validation, Protocol Iteration, Encapsulation & Suffix Matching (`multiaddr`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.835 ms/call | 2.208 ms/call | **Blood 2.64× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1916 KiB | 2240 KiB | -14% |
| **Native ELF binary** (stripped release) | 258.7 KiB | 459.1 KiB | -44% |
| **Release build time** (cold) | 2.1s | 8.7s | 4.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.300 ms/call | 3.350 ms/call | **Blood 2.58× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 134.2 KiB / **38.0 KiB** | 261.3 KiB / 71.7 KiB | -47% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 67.6 KiB / **27.9 KiB** | 192.8 KiB / 62.5 KiB | -55% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (0.73s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.64× faster natively** (`0.835 ms` vs `2.208 ms`) and **Blood is 2.58× faster in WASM32** (-55% `Oz` gz), with `0 unsafe`, `caps: []`, -44% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE).
Independent pure Blood port inspired by [`multiformats/rust-multiaddr`](https://github.com/multiformats/rust-multiaddr) (`multiaddr 0.19.1`, MIT License). See [NOTICE.md](NOTICE.md) for full upstream attribution.
