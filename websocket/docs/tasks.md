# tigr-task adapter

`tigr_websocket.task_io` lets a [`WsSocket`](sockets.md) wait inside the `tigr-task` scheduler instead of its own poll loop. It needs `tigr-task` (0.1.0 or later) besides the modules of the socket adapter.

`tigr-task` is not listed in this module's `update.json` dependencies, so install it yourself. Note that `tigr-task` 0.1.0 declares `tigr-net` 0.2.0, while this module pins `tigr-net` 0.1.1. The test `tests/test_task_io.tg` was run with `tigr-net` 0.1.1 and a source checkout of `tigr-task`.

## Calls

| Call | Behaviour |
|---|---|
| `ws_task_serve(listener, cfg, rt)` | Accept one pending connection (call after the listener reported readable) and return a `WsTaskConn` still in `ST_HANDSHAKE` |
| `ws_task_connect(url, cfg, rt)` | Dial (this blocks until TCP is connected), queue the upgrade request and return a `WsTaskConn`; `ST_FAILED` on a bad or `wss://` URL or a failed dial |
| `WsTaskConn.rewatch(rt)` | Register the socket's current interest; returns the io channel id, or -1 when the socket is finished |
| `WsTaskConn.on_ready(bits)` | Run `on_writable` and `on_readable` according to `rt.val()` |
| `WsTaskConn.unwatch(rt)` | Release the channel before discarding the connection |

`WsTaskConn.ws` is the `WsSocket`; `io_ch` is the channel.

## Pattern

Call `rewatch(rt)` once, then in the task: receive from `conn.io_ch`; return `POLL_PENDING` while pending; otherwise call `conn.on_ready(rt.val())`, handle `conn.ws` events, and `rewatch(rt)` again. The complete server and client program is `tests/test_task_io.tg`.
