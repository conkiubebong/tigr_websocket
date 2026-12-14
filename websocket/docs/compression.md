# Compression (permessage-deflate)

`tigr_websocket.permessage_deflate` implements RFC 7692 on top of a `WsConn`. It needs `tigr-deflate` and `tigr-bytesutil` ([install](getting-started.md)). The [socket adapter](sockets.md) uses it when `cfg.pmd.enabled` is true.

```tigr
from tigr_websocket import ws_client, ws_server, PmdConfig, pmd_client_offer, pmd_server_negotiate, pmd_client_accept, ROLE_CLIENT, ROLE_SERVER
from tigr_websocket.permessage_deflate import pmd_new, pmd_attach

def main() -> None:
    cfg = PmdConfig()
    cfg.enabled = True                                    # level 1 by default
    offer: str = pmd_client_offer(cfg)                    # client's Sec-WebSocket-Extensions header
    params = pmd_server_negotiate(offer, cfg)             # server: params.response goes into the 101 answer
    answer = pmd_client_accept(params.response, cfg)      # client: check the answer
    client = ws_client([17, 201, 5, 88, 143, 9, 230, 61, 74, 12, 199, 3, 250, 128, 37, 96])
    server = ws_server()
    srv_pmd = pmd_new(ROLE_SERVER, params, cfg)
    cli_pmd = pmd_new(ROLE_CLIENT, answer, cfg)
    pmd_attach(server, srv_pmd)
    pmd_attach(client, cli_pmd)

    cli_pmd.send_text(client, "hello hello hello hello hello hello")   # compressed: at least cfg.min_size bytes
    server.feed(client.take_output())
    for ev in srv_pmd.take_events(server):                # compressed messages arrive inflated
        print(ev.text)
    print(cli_pmd.msgs_compressed, cli_pmd.bytes_in, cli_pmd.bytes_out < cli_pmd.bytes_in)   # 1 35 True

main()
```

## Settings

`PmdConfig`:

| Field | Default | Meaning |
|---|---|---|
| `enabled` | `False` | offer or accept the extension |
| `level` | 1 | `tigr-deflate` level of our compressor (0 to 9, -1 means 6) |
| `min_size` | 32 | shorter messages are sent uncompressed (allowed: RSV1 is per message) |
| `server_no_context_takeover` | `False` | the server resets its compressor after every message |
| `client_no_context_takeover` | `False` | the client resets its compressor after every message |

## Calls

| Call | Behaviour |
|---|---|
| `Pmd.send_message(conn, binary, data)`, `send_text`, `send_binary` | Compress (unless shorter than `min_size`) and queue on `conn` |
| `Pmd.take_events(conn)`, `decode_events(conn, events)` | Events with compressed messages inflated (`decode_events` works in place) |
| `Pmd.compress(data)`, `decompress(payload, limit)` | The raw codec: one sync-flushed DEFLATE stream with the trailing `00 00 ff ff` removed; an empty message is `[0]` |

A corrupt message fails the connection with close code 1007, an oversized one with 1009. `conn.max_message` bounds the inflated output, so a decompression bomb never allocates more than that.

A message is compressed as a whole before it is split into frames. Frames sent with `conn.send_fragment` are never compressed. The window is always 32 KiB, see [Limits](troubleshooting.md).
