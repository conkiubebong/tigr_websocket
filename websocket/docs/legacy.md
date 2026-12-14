# v0.1 API

The first API of the module is kept for existing users. Frames are `str` values with one character per byte. New code should use [`WsConn`](core.md), which carries `list[int]` bytes, any payload size, fragmentation and client masking.

```tigr
from tigr_websocket import WsFrame, parse_frame, serialize_frame, websocket_accept_key

def main() -> None:
    wire: str = serialize_frame(WsFrame(True, 1, False, "hello"))     # an unmasked server frame
    print(len(wire), ord(wire[0]), ord(wire[1]))                      # 7 129 5
    # a masked client frame; a zero mask leaves the payload as it is
    frame = parse_frame(chr(129) + chr(130) + chr(0) + chr(0) + chr(0) + chr(0) + "hi")
    print(frame.opcode, frame.payload)                                # 1 hi
    print(websocket_accept_key("dGhlIHNhbXBsZSBub25jZQ=="))           # s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

main()
```

| Call | Behaviour |
|---|---|
| `parse_frame(raw, max_payload=1048576)` | One complete masked client frame; `opcode` -1 marks invalid or incomplete input |
| `serialize_frame(frame, max_payload=1048576)` | One unmasked server frame; `""` marks an invalid field or size |
| `websocket_accept_key(key)` | The `Sec-WebSocket-Accept` value |
| `websocket_client_handshake(path, host, key)` | A minimal request |
| `websocket_validate_handshake_response(raw, key)` | Check a raw 101 response |

## Loopback session (experimental)

`websocket_open_localhost(host, port, path, key, max_handshake=4096)` connects to `127.0.0.1` or `localhost` only, using the built-in `net`; check `session.ready`. Then `websocket_send`, `websocket_receive` and `websocket_close`. `websocket_set_limits(session, max_payload, max_handshake)` works only before the session is open (payload at most 65535, handshake 128 to 4096 bytes).
