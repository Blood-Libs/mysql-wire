# Changelog

All notable changes to `mysql_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error taxonomy & core wire types (`error.blood`, `types.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `MysqlError` covering framing, `lenenc_int`,
    handshake, column definition, temporal length validation, and NULL-bitmap/count errors.
  - Complete `CapabilityFlags` (`u64`: standard 32-bit MySQL 8.0 flags + MariaDB extended 32-bit
    flags), `StatusFlags` (`u16`), `ColumnFlags` (`u16`), all 34 `ColumnType` variants, all 33
    `Command` variants, `CursorType`, `SessionStateType`, `MysqlDateTime`, `MysqlTime`, and
    zero-copy `Span`.
- **Packet framing & wire primitives (`wire.blood`):**
  - Zero-copy `@derive(Copy)` `Reader` backed by `std.bytes.load_{u,i}{16,24,32,64}_le` and
    `std.f{32,64}.from_bits`.
  - Strict `lenenc_int` (`< 0xFB`, `0xFC`, `0xFD`, `0xFE`; rejects `0xFB`/`0xFF` and truncation),
    nullable `read_lenenc_int_opt`, `lenenc_str`, NUL-terminated strings (`read_nul_span` and
    `read_nul_or_eof_span`), and single-pass reusable `Writer` over `std.bytes.Bytes`.
  - 4-byte MySQL packet header (`u24_le payload_len + u8 sequence_id`), zero-copy `PacketSlice`,
    multi-packet split (`write_packet` / `write_packet_with_chunk_limit` with trailing 0-byte
    terminator on exact `0xFFFFFF` multiples), and contiguous-sequence `ReassembledPacket` decoder.
- **Connection, control, auth & command packets (`packets.blood`):**
  - Zero-copy `HandshakeView` + owned `HandshakePacket` (Protocol v10, MySQL 8.0 & MariaDB
    extended capabilities, `.nonce()` helper).
  - `HandshakeResponse41` (all 3 auth response wire modes, database, plugin name, `connect_attrs`,
    and `CLIENT_ZSTD_COMPRESSION_ALGORITHM` level).
  - Zero-copy `OkPacketView` + owned `OkPacket` (`0x00` and `0xFE` resultset terminator with
    `CLIENT_DEPRECATE_EOF`), plus full `SessionStateChange` codec (`SystemVariables`, `Schema`,
    `IsTracked`, `Gtids`, `TransactionCharacteristics`, `TransactionState`).
  - Zero-copy `ErrPacketView` + owned `ErrPacket` (`SqlState` 4.1 + pre-4.1) and `EofPacket`.
  - `ComQuery`, `ComInitDb`, `ComPing`, `ComQuit`, `ComStmtPrepare`, `ComStmtPrepareOk`,
    `ComStmtClose`, `AuthSwitchRequest`, `AuthSwitchResponse`, `AuthMoreData`, and full
    `ComStmtExecute` (client NULL-bitmap offset 0, `new_params_bound`, typed binary parameters).
- **Metadata & Result Sets (`resultset.blood`):**
  - Zero-copy `ColumnDefinition41View` + owned `ColumnDefinition41` (including optional
    `COM_FIELD_LIST` default values) and compact `ColumnMetaLite`.
  - Zero-copy streaming `TextRowRef` (`TextCell.Null` on `0xFB` vs `Span`) and owned Text Row codec.
  - Zero-copy streaming `BinaryRowCursor` (server NULL-bitmap offset 2) yielding `BinaryValueRef`
    and full `Value` binary encode/decode across all MySQL integer (signed/unsigned), float,
    double, byte/string/decimal/JSON, `DATE`, `DATETIME`/`TIMESTAMP`, and `TIME` types.
- **Verification suite:**
  - 26 tests across `wire_tests.blood`, `packets_tests.blood`, `resultset_tests.blood`, and
    `property_tests.blood` (`std.Tape` round-trip properties, zero-trap fuzzing, and 3
    `@budget(max_heap_allocs: 0)` proofs).
