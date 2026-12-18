# Sockets

`tigr_websocket.netio` runs a `WsConn` over a `tigr_net` connection and does the HTTP upgrade with `tigr_http`. Install the four extra modules ([Getting started](getting-started.md)) and build natively: sockets do not work under `daomai run`.

## Blocking server and client

Server (echoes one connection):

```tigr
from tigr_net import listen
from tigr_websocket import EV_TEXT, EV_NONE
from tigr_websocket.netio import WsConfig, ws_accept

def main() -> None:
    cfg = WsConfig()
    cfg.pmd.enabled = True                      # accept permessage-deflate when offered
    ln = listen("127.0.0.1:8080", 16)
    conn = ln.accept()
    ws = ws_accept(conn, cfg)                   # reads the upgrade, answers 101 or a refusal
    while True:
        ev = ws.recv(10000)
        if ev.kind == EV_TEXT:
            ws.send_text("echo " + ev.text)
        elif ev.kind == EV_NONE:                # 10 s of silence, or the connection is over
            break
    ws.abort()
    ln.close()

main()
```

Client:

```tigr
from tigr_websocket import EV_TEXT
from tigr_websocket.netio import WsConfig, ws_connect, ST_OPEN

def main() -> None:
    cfg = WsConfig()
    cfg.pmd.enabled = True                      # offer permessage-deflate
    ws = ws_connect("ws://127.0.0.1:8080/chat", cfg)
    if ws.state != ST_OPEN:
        print("failed:", ws.err_text)
        return
    ws.send_text("hello")
    ev = ws.recv(5000)                          # kind EV_NONE (0) after 5 s of silence
    if ev.kind == EV_TEXT:
        print(ev.text)                          # echo hello
    ws.close(1000, "bye")                       # closing handshake, then TCP close

main()
```

`ws_connect` returns a socket whose `state` is `ST_OPEN` or `ST_FAILED` (`err`, `err_text`). Only `ws://` works; `wss://` is refused with `-NET_E_UNSUPPORTED`. `parse_ws_url` gives the parts of a URL.

`recv(timeout_ms)` returns the next event, `recv_message` skips ping and pong. `send_text`, `send_binary`, `send_message`, `send_ping`, `send_fragment` and `flush` block until everything is written (within `write_timeout_ms`).

## Reconnect a client

Keep the `WsSocket` from the initial call to `ws_connect` and call
`ws.reconnect_client(url)` for later connections. The call closes the old
connection, discards its unread events and pending writes, and uses the
socket's configuration and I/O scratch buffers for a fresh upgrade. Drain
any old events you need before reconnecting. After connecting, check both
`is_open()` and `has_event()`: the upgrade can already have delivered a
message followed by a close.

Use `ws.reconnect_client_addr(addr, host, path, opts)` when the application
already has a `tigr_net.SockAddr` and reusable `SockOpts`. Pass the authority
for the HTTP Host header as `host`, with its port where required. To drive
the handshake in a poller instead, call `ws.recycle_client(conn, host, path)`
with an already-dialed connection. Remove the old poll registration before
replacement and register the new socket after it.

The optional `ws-reconnect-http-reset` build feature requires a
`tigr_http` version that provides `ClientConn.reset_transport()`. That
feature also retains the HTTP response parser across client reconnects.

## Many connections on one thread

`ws_server_socket` does no I/O. Drive each socket from a `tigr_net.Poller`; the handshake runs inside `on_readable` and `on_writable`, so a slow client does not stall the loop. This echo server runs until killed:

```tigr
from tigr_net import Conn, Poller, listen, READABLE, EV_READ, EV_WRITE
from tigr_websocket import EV_TEXT
from tigr_websocket.netio import WsConfig, WsSocket, ws_server_socket

def main() -> None:
    cfg = WsConfig()
    ln = listen("127.0.0.1:8080", 64)
    socks: list[WsSocket] = []
    while True:
        p = Poller()
        p.add(ln.fd, 0, READABLE)
        i: int = 0
        while i < len(socks):
            if socks[i].interest() != 0:
                p.add(socks[i].fd(), i + 1, socks[i].interest())
            i += 1
        n: int = p.wait(100)
        k: int = 0
        while k < n:
            token: int = p.token(k)
            ready: int = p.events(k)
            k += 1
            if token == 0:
                c: Conn = ln.try_accept()
                if c.err >= 0:
                    socks.append(ws_server_socket(c, cfg))
                continue
            s: WsSocket = socks[token - 1]
            if (ready & EV_WRITE) != 0:
                s.on_writable()                 # one try_write of the queued output
            if (ready & EV_READ) != 0:
                s.on_readable()                 # one try_read: handshake, frames, pongs, close echo
        keep: list[WsSocket] = []
        for sock in socks:
            sock.tick()                         # keep-alive and handshake timeouts
            while sock.has_event():
                ev = sock.next_event()
                if ev.kind == EV_TEXT:
                    sock.queue_text("echo " + ev.text)    # queues only
            sock.try_flush()
            if sock.is_finished():
                sock.abort()
            else:
                keep.append(sock)
        socks = keep

main()
```

Poll-friendly calls, none of which block: `queue_text`, `queue_binary`, `queue_ping`, `queue_pong`, `queue_close`, `try_flush`, `on_readable`, `on_writable`, `interest`, `fd`, `has_event`, `next_event`, `tick`, `is_finished`, `abort`. The client counterpart is `ws_client_socket(conn, host, path, cfg)`.

The `Conn` passed to `ws_accept`, `ws_server_socket` or `ws_client_socket` is handed over: the object you pass is marked closed.

After a failure or the closing handshake the socket sends a FIN and drains the peer until it closes or `close_timeout_ms` passes, so closing does not reset the peer's connection.

## WsConfig

| Field | Default | Meaning |
|---|---|---|
| `protocols` | `[]` | subprotocols we support (server) or ask for (client) |
| `origins` | `[]` | allowed `Origin` values on a server, exact match; empty means any |
| `path` | `""` | required request path on a server; empty means any |
| `add_header(name, value)` | none | extra request header on a client |
| `pmd` | disabled | a [`PmdConfig`](compression.md) |
| `max_frame`, `max_message` | 16 MiB | size limits |
| `max_send_frame` | 0 | above 0, split outgoing messages into frames of this size |
| `handshake_timeout_ms` | 10000 | opening handshake |
| `write_timeout_ms` | 10000 | blocking writes |
| `close_timeout_ms` | 3000 | wait for the peer while closing |
| `ping_interval_ms` | 0 (off) | ping after this much silence |
| `pong_timeout_ms` | 10000 | fail when nothing arrives this long after the ping |
| `io_chunk` | 4096 | per-connection read/write scratch size; clamped to 512..65536. Keep it small for large idle fleets; frame/message limits are independent. |
| `entropy` | `[]` | random bytes for client masks and key; empty uses a clock-seeded generator |

Each socket keeps its own `copy()` of the config.

## Fields of a socket

After the handshake: `protocol`, `compressed`, `request_method`, `request_target`, `request_path`, `request_headers` (server), `response_headers` (client), `peer_close_code`, `peer_close_reason`, `bytes_read`, `bytes_written`. States are `ST_HANDSHAKE`, `ST_OPEN`, `ST_CLOSING`, `ST_CLOSED`, `ST_FAILED`.

A larger poll-driven server with test commands is in `tests/interop_server.tg`, and `tests/test_net.tg` drives a server and a client in one process.
