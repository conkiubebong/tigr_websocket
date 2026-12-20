# Changes between versions

## Unreleased

- `WsSocket.queue_text` releases its encoded byte list after serialization.
  Native text/echo memory regressions cover both allocation counts and RSS.

- The receive loop reuses frame-header and UTF-8 decoding state for the lifetime of a connection.

- New import `websocket`: the same names as `tigr_websocket`.

## v0.3.0

Removes no exported name and no documented behaviour. Changes to know about:

- Data frames with RSV1 are still a protocol error (1002) until `pmd_attach` sets `rsv1_ok`; RSV2 and RSV3 are always errors.
- Undocumented internals of `WsConn` changed: the attributes `outbuf` and `msg_data` are now `out_box` and `msg_box` (one-element lists). Use `take_output()` and `take_events()`.
- `server_accept` gained an optional last parameter `extension`; `ServerHandshake` gained `offered_extensions`; `ClientHandshake` gained `extensions`; `client_check_response` is unchanged.
- New: `tigr_websocket.permessage_deflate` and `tigr_websocket.netio` (they need `tigr_deflate`, `tigr_net` and `tigr_http` and are never imported by `tigr_websocket` itself), `PmdConfig`, `pmd_*`, `WsConn.fail`, `WsConn.send_raw_message`, `EV_NONE`.

## v0.2.0

Removed none of the v0.1 names. Behaviour changes:

- `parse_frame` and `serialize_frame` accept payloads above 65535 bytes (64-bit lengths) and reject reserved opcodes 4 to 7.
- `websocket_accept_key` uses `accept_key`.
- The module became a package (`tigr_websocket/__init__.tg`) with the same import name.

New code should use `WsConn`; the [`str` API](legacy.md) stays for existing users.
