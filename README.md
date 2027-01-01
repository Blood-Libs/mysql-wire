# `mysql_wire`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mysql-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mysql-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mysql-wire@v0.1.0 --name mysql_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/mysql-wire/](https://blood-libs.github.io/mysql-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.141 ms | 0.186 ms | **Blood 1.32× faster** |
| WASM32 `Oz` gz | 6.7 KiB | 22.1 KiB | -70% |
| Native ELF / RSS | 156.8 KiB / 1864 KiB | 327.8 KiB / 2244 KiB | -52% ELF |
| LLVM Tests | 26/26 passed (1.43s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) sans-I/O binary and text codec for the **MySQL / MariaDB Client/Server
Protocol v10**.

- **Zero capabilities (`caps: []`), zero `unsafe`, zero external dependencies (`std` only).**
- **100% portable:** runs identically on native LLVM, the BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Zero-allocation streaming fast paths:** `@derive(Copy)` `Reader`, `PacketSlice`,
  `HandshakeView`, `OkPacketView`, `ErrPacketView`, `EofPacket`, `ColumnDefinition41View`,
  `TextRowRef`, and `BinaryRowCursor` decode packets and rows without allocating heap memory
  (verified with `@budget(max_heap_allocs: 0)` tests).

## Installation

Add `mysql_wire` as a dependency in your `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    src: "."
    deps: [
        Dep {
            name: "mysql_wire"
            git: "https://github.com/Blood-Libs/mysql-wire"
            tag: "v0.1.0"
            caps: []
        }
    ]
}
```

## Quick Example

```blood
namespace example

pub fn parse_session_packets(stream: [u8]) -> u64 fails { mysql_wire.MysqlError } {
    let r: mysql_wire.Reader = mysql_wire.Reader.new(stream)

    // 1. Decode Initial Handshake v10 frame (zero heap allocations)
    let hs_pkt: mysql_wire.PacketSlice = mysql_wire.read_packet_slice(mut r)?
    let hs: mysql_wire.HandshakeView =
        mysql_wire.decode_handshake_view(hs_pkt.payload.slice(stream))?

    // 2. Decode a ColumnDefinition41 frame
    let col_pkt: mysql_wire.PacketSlice = mysql_wire.read_packet_slice(mut r)?
    let col: mysql_wire.ColumnDefinition41View =
        mysql_wire.decode_column_definition_41_view(col_pkt.payload.slice(stream))?

    // 3. Stream a Binary ResultSet Row using column metadata (zero heap allocations)
    let row_pkt: mysql_wire.PacketSlice = mysql_wire.read_packet_slice(mut r)?
    let cur: mysql_wire.BinaryRowCursor =
        mysql_wire.BinaryRowCursor.new(row_pkt.payload.slice(stream), 1u64)?
    let val: mysql_wire.BinaryValueRef = cur.next_value(col.column_type, col.flags)?
    cur.finish()?

    let _ = val
    hs.connection_id.to_u64()
}
```

## Coverage & Parity vs `mysql_common`

| Area | Feature | Status | Notes |
|---|---|---|---|
| Framing | 4-byte packet header (`u24_le` + `seq_id`) | Full | Zero-copy `PacketSlice` + `write_packet` |
| Framing | Multi-packet split/reassembly (`0xFFFFFF` + 0B terminator) | Full | Contiguous `seq_id` + `max_allowed_packet` check |
| Framing | Compressed protocol (zlib / zstd) | Out of scope (v0.1) | Sans-I/O plain wire protocol only in v0.1 |
| Primitives | `lenenc_int`, `lenenc_str`, NUL strings, LE fixed ints/floats | Full | Strict rejection of `0xFB`/`0xFF` and truncation |
| Bitmasks | `CapabilityFlags` (MySQL 8.0 + MariaDB ext), `StatusFlags`, `ColumnFlags` | Full | 64-bit `CapabilityFlags` combines standard + MariaDB |
| Handshake | `HandshakePacket` (v10) & `HandshakeResponse41` | Full | All 3 auth modes, `connect_attrs`, zstd level |
| Control | `OkPacket` (`0x00` / `0xFE`), `ErrPacket` (`0xFF`), `EofPacket` (`0xFE`) | Full | Includes `SessionStateChange` (all 6 tracker types) |
| Commands | `ComQuery`, `ComInitDb`, `ComPing`, `ComQuit`, `ComStmtPrepare`, `ComStmtPrepareOk`, `ComStmtExecute`, `ComStmtClose` | Full | Client NULL-bitmap offset 0, `new_params_bound` 0/1 |
| Auth | `AuthSwitchRequest`, `AuthSwitchResponse`, `AuthMoreData` | Full | Crypto scrambling (`sha1`/`sha2`/`rsa`) left to caller |
| ResultSet | `ColumnDefinition41` (all 34 `ColumnType`s + optional defaults) | Full | Zero-copy `ColumnDefinition41View` + owned struct |
| ResultSet | Text ResultSet Row (`0xFB` NULL + `lenenc_str`) | Full | Zero-copy `TextRowRef` + owned encode/decode |
| ResultSet | Binary ResultSet Row (NULL-bitmap offset 2, all binary types) | Full | Signed/unsigned ints, floats, bytes, `DATE`/`DATETIME`/`TIME` |
| Replication | Binlog event parsers (`COM_BINLOG_DUMP*`, row events) | Phase 2 | Not included in v0.1 wire core |

## Known Limitations

- **Compression & authentication cryptography:** zlib/zstd packet framing compression and auth
  plugin password hashing (`mysql_native_password`, `caching_sha2_password`, `ed25519`, `parsec`)
  are intentionally kept out of `mysql_wire` v0.1 to keep the core codec minimal and dependency-free.
- **Replication binlog events:** MySQL binary log event decoding (`binlog` feature in
  `mysql_common`) is deferred to a future release.
- **MariaDB bulk execute:** `COM_STMT_BULK_EXECUTE` command discriminator is defined in `Command`,
  while bulk parameter-array encoding/decoding is deferred to phase 2.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mysql_common` 0.38.2 + `flate2` 1 using identical fixtures, identical FNV-1a 64-bit output checksums (`3364381918540626238`), ABBA interleaving, and `5×` liveness gates. Full harness and all 124 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 122-mysql-wire Benchmark Workload (MySQL 8.0 Wire Session Decode: Control, Metadata, Binary & Text ResultSets)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.141 ms/call | 0.186 ms/call | **Blood 1.32× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1864 KiB | 2244 KiB | -17% |
| **Native ELF binary** (stripped release) | 156.8 KiB | 327.8 KiB | -52% |
| **Release build time** (cold) | 1.7s | 9.3s | 5.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.145 ms/call | 0.276 ms/call | **Blood 1.90× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 20.4 KiB / **8.1 KiB** | 61.0 KiB / 23.1 KiB | -65% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.1 KiB / **6.7 KiB** | 50.3 KiB / 22.1 KiB | -70% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (1.43s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.32× faster natively** (`0.141 ms` vs `0.186 ms`) and **Blood is 1.90× faster in WASM32** (-70% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -17% Peak RSS.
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

Licensed under the **MIT License** (see [LICENSE](LICENSE)).

Protocol behavior and wire edge cases were verified against the MySQL 8.0/8.4 Client/Server
Protocol specification and studied alongside `blackbeam/rust_mysql_common` (`mysql_common`,
dual-licensed MIT OR Apache-2.0). See [NOTICE.md](NOTICE.md) for full attribution.
