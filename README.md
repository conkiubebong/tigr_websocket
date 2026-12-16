# tigr_websocket

WebSocket (RFC 6455) and permessage-deflate (RFC 7692) for Tigr: a sans-IO frame codec and connection state machine over `list[int]` bytes, a compression codec on top of it, and a socket adapter for clients and servers on `tigr_net` with the HTTP upgrade done by `tigr_http`. The poll-driven socket adapter uses a 4096-byte per-connection I/O scratch buffer by default (`WsConfig.io_chunk`, clamped to 512..65536) so large idle fleets do not reserve 128 KiB per socket. Tested on Windows x64 and Linux x64 (WSL Debian). No TLS: `wss://` is refused.

## Install

```sh
daomai install tigr_websocket
```

That is enough for the core. Compression and sockets need more modules, see [Getting started](websocket/docs/getting-started.md).

## Quick start

A client and a server talking through memory, with no sockets:

```tigr
from tigr_websocket import ws_client, ws_server, EV_TEXT

def main() -> None:
    # 16 bytes that seed the client's mask keys: take them from your random number generator
    entropy: list[int] = [17, 201, 5, 88, 143, 9, 230, 61, 74, 12, 199, 3, 250, 128, 37, 96]
    client = ws_client(entropy)
    server = ws_server()
    client.send_text("hello")
    server.feed(client.take_output())      # the bytes a socket would carry
    for ev in server.take_events():
        if ev.kind == EV_TEXT:
            print(ev.text)                 # hello

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `tigr_websocket` | connection state machine, frames, UTF-8, handshake, extension negotiation, the v0.1 API | [Core](websocket/docs/core.md), [Handshake](websocket/docs/handshake.md), [v0.1 API](websocket/docs/legacy.md) |
| `websocket` | the same API under the main name (not in v0.5.0; comes with the next release) | [Getting started](websocket/docs/getting-started.md) |
| `tigr_websocket.netio` | client and server on sockets, blocking or poll-driven; `WsServerSocket` is the low-memory adapter for connections whose HTTP upgrade is already complete | [Sockets](websocket/docs/sockets.md) |
| `tigr_websocket.permessage_deflate` | message compression | [Compression](websocket/docs/compression.md) |
| `tigr_websocket.task_io` | adapter for the `tigr_task` scheduler | [Tasks](websocket/docs/tasks.md) |

Full index: [websocket/docs/README.md](websocket/docs/README.md). Licence: MIT ([LICENSE](websocket/LICENSE)); upstream notices in [LICENSE-UPSTREAM](websocket/LICENSE-UPSTREAM).
