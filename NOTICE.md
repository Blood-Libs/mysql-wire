# NOTICE

`mysql_wire` (`Blood-Libs/mysql-wire`) is an independent, clean-room pure Blood
implementation of the MySQL / MariaDB Client/Server wire protocol (Protocol v10):
packet framing and multi-packet reassembly, length-encoded primitives, handshake
and control packets, `ColumnDefinition41`, Text and Binary ResultSet row codecs,
and prepared statement command packets (`COM_STMT_PREPARE`, `COM_STMT_EXECUTE`,
`COM_STMT_CLOSE`).

## Upstream Reference Studied

- **Project:** `rust_mysql_common` (`blackbeam/rust_mysql_common`, crate `mysql_common`)
- **Repository:** <https://github.com/blackbeam/rust_mysql_common>
- **Commit SHA studied:** `417e615e1fbba7024e260bd3a774765d54593118` (2026-12-30)
- **Published crates.io release referenced:** `mysql_common` `0.38.2`
- **Original Author / Copyright:** Anatoly Ikorsky (`blackbeam`) and contributors (Copyright (c) 2017-2026 Anatoly Ikorsky)
- **Original License:** Dual-licensed under MIT OR Apache-2.0
- **Protocol Specification Studied:**
  - MySQL 8.0 / 8.4 Client/Server Protocol (<https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_PROTOCOL.html>)
  - MariaDB Client/Server Protocol extensions (extended capability flags)

This repository contains no code copied verbatim from `rust_mysql_common`; all
Blood source files are original implementations written to conform byte-for-byte
with the MySQL Client/Server wire protocol and are licensed under the MIT License
(see `LICENSE`).
