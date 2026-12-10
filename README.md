> **BBKDesk Server** — bản sửa đổi của [RustDesk Server](https://github.com/rustdesk/rustdesk-server) do CÔNG TY CỔ PHẦN CÔNG NGHỆ BAMBOO K thực hiện, dùng làm máy chủ cho ứng dụng [BBKDesk](https://github.com/NguyenBinhasd/bbk_desk). Phát hành theo giấy phép AGPL-3.0 như bản gốc.
>
> **Thay đổi (10/12/2026):** `hbbs` nhận đăng ký thiết bị qua TCP/WebSocket (bản gốc chỉ nhận qua UDP) để chạy được sau proxy chỉ hỗ trợ WebSocket như Cloudflare Tunnel: giữ kết nối của từng thiết bị để chuyển yêu cầu kết nối tới, gửi nhịp tim 12 giây (`keep_alive` 30 giây), và đọc IP thật từ header `Cf-Connecting-IP`. Xem `src/rendezvous_server.rs` (các chỗ đánh dấu `BBKDesk`).
>
> **BBKDesk Server** is a modified version of RustDesk Server by Bamboo K Technology JSC, used as the server for the BBKDesk app and released under AGPL-3.0 like the original. **Changes (2026-12-10):** `hbbs` accepts device registration over TCP/WebSocket (upstream only accepts UDP) so it can run behind WebSocket-only proxies such as Cloudflare Tunnel: it keeps each device's connection to forward incoming connection requests, sends 12-second heartbeats (`keep_alive` 30s), and reads the real client IP from `Cf-Connecting-IP`. See `src/rendezvous_server.rs` (look for `BBKDesk`).

# RustDesk Server Program

[![build](https://github.com/rustdesk/rustdesk-server/actions/workflows/build.yaml/badge.svg)](https://github.com/rustdesk/rustdesk-server/actions/workflows/build.yaml)

[**Download**](https://github.com/rustdesk/rustdesk-server/releases)

[**Manual**](https://rustdesk.com/docs/en/self-host/)

[**Configuration & environment variables**](docs/environment-variables.md)

[**FAQ**](https://github.com/rustdesk/rustdesk/wiki/FAQ)

[**How to migrate OSS to Pro**](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/#convert-from-open-source)

Self-host your own RustDesk server, it is free and open source.

> [!IMPORTANT]
> **Need more features?** [RustDesk Server Pro](https://rustdesk.com/pricing.html) might suit you better.
>
> **Want to develop your own server?** Start with [rustdesk-server-demo](https://github.com/rustdesk/rustdesk-server-demo), a simpler starting point than this repository.

## How to build manually

```bash
cargo build --release
```

Three executables will be generated in target/release.

- hbbs - RustDesk ID/Rendezvous server
- hbbr - RustDesk relay server
- rustdesk-utils - RustDesk CLI utilities

You can find updated binaries on the [Releases](https://github.com/rustdesk/rustdesk-server/releases) page.

## Configuration

`hbbs` and `hbbr` can be configured with command-line flags, environment
variables, or an `.env` / config file. Run `hbbs --help` or `hbbr --help` to see
the available flags.

The most common options:

| Option | Flag | Env var | Applies to | Purpose |
| --- | --- | --- | --- | --- |
| Key | `-k` | `KEY` | hbbs, hbbr | `hbbs` loads/generates one by default |
| Bind address | `-b` | `BIND` | hbbs, hbbr | Local IP address to listen on (default: all interfaces; requires 1.1.17+) |
| Port | `-p` | `PORT` | hbbs, hbbr | Listening port (hbbs `21116`, hbbr `21117`) |
| Relay servers | `-r` | `RELAY-SERVERS` | hbbs | Override when the relay uses a different address or a non-standard port |
| Force relay | — | `ALWAYS_USE_RELAY` | hbbs | `Y` disables direct connections |
| Log level | — | `RUST_LOG` | hbbs, hbbr | e.g. `debug` (default `info`) |

See **[docs/environment-variables.md](docs/environment-variables.md)** for the
full list of variables, the file/flag/env precedence rules, database and relay
bandwidth tuning, Docker image variables, and examples.

## Installation

Please follow this [doc](https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/)
