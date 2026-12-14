# Architecture and origin

```mermaid
flowchart LR
  netio[netio: sockets and handshake] --> conn[WsConn: state machine]
  netio --> pmd[permessage_deflate]
  pmd --> conn
  conn --> frame[frames and UTF-8]
  netio --> net[tigr-net, tigr-http]
  pmd --> deflate[tigr-deflate]
  task[task_io] --> netio
```

The file that owns each public name is listed in the [module map](../../MODULE_MAP.md).

## Design

- A sans-IO state machine is fed bytes and returns events and bytes, as in the protocol layer of Rust `tungstenite` and `h2`; the I/O adapter stays thin and the protocol is easy to test without sockets. The adapter has no virtual calls, no module variables and no floats (plain functions and concrete classes), so it builds for linux-x64 with DaoMai 0.2.4.
- Bytes are `list[int]`, not `str`. v0.1 used one character per byte and capped payloads at 65535, so it could not carry video frames. Lengths up to 2^63-1 are encoded and decoded; memory is bounded by the limits.
- Limits are checked from the frame header, so a hostile 4 GiB length costs nothing. Decompression is bounded by `max_message` per message (the inflater gets that cap), which is the whole defense against bombs: 3 MB of zeros that compress to a few KB are refused at the limit with close 1009 without inflating the rest (tested for single frames and for fragmented messages).
- Text is validated incrementally (a Hoehrmann-style range check per lead byte), failing on the first bad byte (close 1007), including a sequence split across fragments. Compressed text is validated after inflating. `gorilla/websocket` leaves this to the application; this module follows `tungstenite` and the RFC.
- permessage-deflate is a layer around `WsConn`, not inside it: the core imports no other Tigr module, so it installs alone and users that only need the handshake pull nothing extra. `WsConn` only knows RSV1 (`rsv1_ok`) and the `compressed` flag of an event; `Pmd` inflates and deflates. A message is one DEFLATE stream ended by a sync flush whose `00 00 ff ff` is not sent (RFC 7692 7.2.1). A context-takeover compressor keeps one `Deflater` for the whole connection; `*_no_context_takeover` uses a full flush (compressor) or a new `Inflater` (decompressor) per message. Short messages (`min_size`, default 32) and hand-fragmented sends go out plain, which the RFC allows per message.
- The HTTP upgrade is done by `tigr-http` (`PullSession` on the server, `ClientConn` on the client), so the request smuggling and header injection defenses of that module apply. The server answers 101 through the same connection object and takes the bytes it had already read from `take_buffered()`.
- Sockets use the non-blocking calls and `Poller` of `tigr-net`; the blocking calls are loops over the same primitives with deadlines, so there are no threads. No random number generator is built in: the caller supplies entropy.
- `list[int]` costs 8 bytes per byte, so the hot paths use slices and in-place masking and hand buffers over instead of copying. Because `--strict` borrows parameters, buffers that are stored are copied once, and list fields are held in one-element boxes so that `pop` can move them out.

## Origin

Implemented from RFC 6455 and RFC 7692, with `tungstenite` (Rust, MIT OR Apache-2.0, 0.30.0, <https://github.com/snapview/tungstenite-rs>) and `gorilla/websocket` (Go, BSD-2-Clause, 1.5.3, <https://github.com/gorilla/websocket>) used as behaviour references and to produce golden vectors. `yawc` (Rust, MPL-2.0, 0.5.0, <https://github.com/infinitefield/yawc>) is used only as a second compression peer in the tests. No source code was copied from any of them. The upstream licence texts of `tungstenite` and `gorilla` are in [LICENSE-UPSTREAM](../../LICENSE-UPSTREAM). The module is MIT licensed ([LICENSE](../../LICENSE)).
