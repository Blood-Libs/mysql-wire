# `mysql_wire`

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

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)).

Protocol behavior and wire edge cases were verified against the MySQL 8.0/8.4 Client/Server
Protocol specification and studied alongside `blackbeam/rust_mysql_common` (`mysql_common`,
dual-licensed MIT OR Apache-2.0). See [NOTICE.md](NOTICE.md) for full attribution.
