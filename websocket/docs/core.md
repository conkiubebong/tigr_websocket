# Core: the sans-IO connection

`WsConn` never touches a socket or a clock. You give it the bytes that arrived, take the events that resulted, and write out the bytes it queued. It works over any transport.

```tigr
from tigr_websocket import ws_client, ws_server, EV_TEXT, EV_PING, EV_PONG, EV_CLOSE, EV_ERROR

def main() -> None:
    entropy: list[int] = [17, 201, 5, 88, 143, 9, 230, 61, 74, 12, 199, 3, 250, 128, 37, 96]
    client = ws_client(entropy)
    server = ws_server()

    client.send_text("hello")
    client.send_ping([1, 2, 3])
    server.feed(client.take_output())      # any chunking gives the same result
    for ev in server.take_events():
        if ev.kind == EV_TEXT:
            print(ev.text)                 # hello
            server.send_text("echo " + ev.text)
        elif ev.kind == EV_PING:
            print("ping", len(ev.data))    # ping 3 (the pong is already queued)
    server.send_close(1000, "bye")

    client.feed(server.take_output())
    for ev in client.take_events():
        if ev.kind == EV_TEXT:
            print(ev.text)                 # echo hello
        elif ev.kind == EV_PONG:
            print("pong")
        elif ev.kind == EV_CLOSE:
            print("close", ev.code, ev.reason)    # close 1000 bye
        elif ev.kind == EV_ERROR:
            print("error", ev.code, ev.reason)

    server.feed(client.take_output())      # the client's echo of the close frame
    print(client.is_closed(), server.is_closed())    # True True

main()
```

The loop for a real transport: read bytes, `feed`, handle `take_events()`, write `take_output()`; stop when `is_closed()`. Ping is answered automatically, a received close frame is echoed, and a protocol violation queues the matching close frame (1002, 1007 or 1009) and produces one `EV_ERROR` event; close the transport after writing it.

## Creating a connection

`ws_client(entropy)` masks every frame it sends and rejects masked server frames. `ws_server()` requires masked client frames.

The client's mask keys come from xorshift128 seeded with `entropy` (16 or more bytes). That is not a cryptographic generator. If you face hostile proxies, supply bytes from a CSPRNG with `conn.push_mask_bytes(b)` (4 are used per frame; they take priority). `conn.add_entropy(b)` mixes more seed in, and `conn.fixed_mask` is for tests.

## Events

`WsEvent` has `kind`, `data`, `text`, `code`, `reason` and `compressed`.

| `kind` | Meaning |
|---|---|
| `EV_TEXT`, `EV_BINARY` | a complete message in `data`; `text` too for text |
| `EV_PING`, `EV_PONG` | `data` is the application data |
| `EV_CLOSE` | the peer's close frame; `code` is 1005 when it carried none |
| `EV_ERROR` | the connection failed; `code` is the close code sent, `reason` says why |

`compressed` is true only for a message that arrived with RSV1 after [compression](compression.md) was attached and has not been inflated yet.

## Sending

| Call | Behaviour |
|---|---|
| `send_text(s)`, `send_binary(b)`, `send_message(binary, b)` | A whole message, split into frames of `max_send_frame` bytes when that is above 0 |
| `send_fragment(binary, b, fin)` | One frame of a message you build yourself; text is UTF-8 checked across fragments |
| `send_raw_message(binary, b, rsv1)` | One message without a text check; used by the compression codec |
| `send_ping(b)`, `send_pong(b)` | At most 125 bytes |
| `send_close(code, reason)` | Code 0 sends an empty close; otherwise 1000-1003, 1007-1013 or 3000-4999, with a reason of at most 123 bytes |
| `fail(code, why)` | Fail the connection from a layer above: queue a close frame and one `EV_ERROR` event, refuse further input |

The send calls return `False` when they refuse (closed, bad UTF-8, a fragmented send is open).

## Limits and switches

- `conn.max_frame` (default 16 MiB) and `conn.max_message` (default 64 MiB). A frame whose header already exceeds them fails with 1009 before its payload is buffered. For compressed messages the limit applies to the inflated size (the compressed bytes may exceed it by 12.5 percent plus 1 KiB).
- `conn.auto_pong` turns automatic pong replies off.
- `conn.rsv1_ok` is set by `pmd_attach`: RSV1 is then accepted on the first frame of a data message. RSV1 on control and continuation frames, and RSV2 and RSV3, stay protocol errors (1002).

## Frames without a connection

```tigr
from tigr_websocket import encode_frame, decode_header, mask_bytes, HDR_OK, OP_TEXT

def main() -> None:
    mask: list[int] = [1, 2, 3, 4]
    wire: list[int] = encode_frame(True, 0, OP_TEXT, [104, 105], mask)   # [] instead of mask: unmasked
    h = decode_header(wire, 0, len(wire))
    print(h.status == HDR_OK, h.fin, h.opcode, h.length)                 # True True 1 2
    plain: list[int] = mask_bytes(wire, h.header_len, h.header_len + h.length, h.mask)
    print(plain[0], plain[1])                                            # 104 105

main()
```

`decode_header` returns a `FrameHeader` whose `status` is `HDR_OK`, `HDR_INCOMPLETE` or `HDR_ERROR`. It rejects reserved opcodes, fragmented or over-long control frames and a 64-bit length with the top bit set. `encode_header` builds only the header. Lengths up to 2^63-1 can be encoded and decoded.

## UTF-8

`utf8_validate(bytes)` checks a whole text. `Utf8State().feed(data, start, end)` validates a text in pieces, and `complete()` says that no sequence is left open. Call `utf8_validate` before `utf8_decode` on untrusted input. `WsConn` already validates incoming text and fails on the first bad byte with close code 1007.
