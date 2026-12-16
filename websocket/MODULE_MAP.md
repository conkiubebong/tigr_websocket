# Module map

Public API and dependency map for **tigr_websocket** (main import `websocket` and the equivalent `tigr_websocket`, plus the submodules `tigr_websocket.permessage_deflate`, `tigr_websocket.netio` and `tigr_websocket.task_io`).

## Capabilities

Install with `daomai install tigr_websocket`. The sans-IO core (`tigr_websocket`) has no Tigr dependency. The compression codec and the socket adapter need `tigr_deflate`, `tigr_net` and `tigr_http` (and tigr_deflate's own dependency `tigr_bytesutil`), installed by hand: `daomai install tigr_net-0.3.0 tigr_http-0.3.0 tigr_deflate-0.3.0 tigr_bytesutil-0.2.0`. Verified targets: windows-x64 and linux-x64 (a Linux program also needs tigr_net's one-line `tigr_net_sys.tg`).

| Task | Public API | Source owner |
| --- | --- | --- |
| Frame header and frame codec, masking | `FrameHeader`, `decode_header`, `encode_header`, `encode_frame`, `mask_bytes`, `is_control`, `valid_close_code`, `OP_*`, `HDR_*` | `tigr_websocket/_frame.tg` |
| Connection state machine | `WsConn` (`feed`, `take_events`, `take_output`, `send_text`, `send_binary`, `send_message`, `send_fragment`, `send_raw_message`, `send_ping`, `send_pong`, `send_close`, `fail`, `is_closed`, `add_entropy`, `push_mask_bytes`, `max_frame`, `max_message`, `max_send_frame`, `auto_pong`, `rsv1_ok`), `WsEvent`, `ws_client`, `ws_server`, `EV_NONE`, `EV_TEXT`, `EV_BINARY`, `EV_CLOSE`, `EV_PING`, `EV_PONG`, `EV_ERROR`, `CLOSE_*`, `ROLE_*` | `tigr_websocket/_conn.tg` |
| UTF-8 validation and conversion | `Utf8State`, `utf8_validate`, `utf8_encode`, `utf8_decode` | `tigr_websocket/_utf8.tg` |
| Opening handshake | `server_accept`, `server_accept_fields`, `client_request`, `client_check_response`, `client_check_upgrade`, `accept_key`, `generate_key`, `ServerHandshake`, `ClientHandshake`, `header_get`, `header_tokens`, `WS_GUID` | `tigr_websocket/_handshake.tg` |
| Extension header parsing, permessage-deflate negotiation (strings only) | `parse_extensions`, `parse_window_bits`, `ExtParam`, `ExtOffer`, `PmdConfig`, `PmdParams`, `pmd_server_negotiate`, `pmd_client_offer`, `pmd_client_accept` | `tigr_websocket/_ext.tg` |
| permessage-deflate codec over `WsConn` | `Pmd` (`compress`, `decompress`, `send_message`, `send_text`, `send_binary`, `take_events`, `decode_events`, `try_decompress`, `take_plain`), `pmd_new`, `pmd_attach` | `tigr_websocket/permessage_deflate.tg` |
| Client and server over tigr_net sockets, blocking and poll-friendly | `WsSocket`, `WsConfig`, `UrlParts`, `ws_connect`, `ws_accept`, `ws_server_socket`, `ws_client_socket`, `parse_ws_url`, `ST_HANDSHAKE`, `ST_OPEN`, `ST_CLOSING`, `ST_CLOSED`, `ST_FAILED`, `WS_E_HANDSHAKE`, `WS_E_PROTOCOL`, `WS_E_ABNORMAL`, `WS_E_PONG_TIMEOUT`, `CLOSE_ABNORMAL` | `tigr_websocket/netio.tg` |
| tigr_task integration: drive `WsSocket` from an event loop without blocking | `WsTaskConn`, `ws_task_serve`, `ws_task_connect` | `tigr_websocket/task_io.tg` |
| SHA-1 and Base64 | `sha1`, `b64_encode`, `b64_decode` | `tigr_websocket/_sha1.tg` |
| v0.1 str API and loopback session | `WsFrame`, `parse_frame`, `serialize_frame`, `websocket_accept_key`, `websocket_client_handshake`, `websocket_validate_handshake_response`, `WsSession`, `websocket_open_localhost`, `websocket_set_limits`, `websocket_send`, `websocket_receive`, `websocket_close` | `tigr_websocket/_legacy.tg` |

## Source ownership

- `websocket/__init__.tg` re-exports the same names as `tigr_websocket/__init__.tg`; `websocket/` also holds the licences, this map and `docs/`.
- `tigr_websocket/__init__.tg` re-exports the public names of the sans-IO files. It never imports `permessage_deflate` or `netio`.
- `_frame.tg`, `_utf8.tg`, `_sha1.tg` and `_ext.tg` have no imports; `_conn.tg` imports `_frame`, `_utf8`; `_handshake.tg` imports `_sha1`; `_legacy.tg` imports `_frame`, `_handshake`.
- `permessage_deflate.tg` imports `_conn`, `_ext`, `_utf8` and `deflate`, `deflate_encoder` (tigr_deflate).
- `unmask_in_place`, `zeros` (`_frame.tg`) and `header_has` (`_handshake.tg`) are not exported by the package.
- `task_io.tg` imports `netio`, `_conn`, `tigr_net` and `tigr_task` (tigr_task, not a declared dependency).
- `netio.tg` imports `_conn`, `_ext`, `_handshake`, `_frame`, `_utf8`, `permessage_deflate`, `tigr_net` (tigr_net) and `tigr_http.conn`, `tigr_http.pull`, `tigr_http.headers`, `tigr_http.message` (tigr_http).

## Dependencies

- Direct, declared in `update.json`: `tigr_net` v0.1.1 (`tigr_net`), `tigr_http` v0.2.0 (`tigr_http`), `tigr_deflate` v0.2.0 (`deflate`, `deflate_encoder`; it needs `tigr_bytesutil` v0.1.5 for `hexcodec`).
- `_legacy.tg` imports the built-in `net` (loopback session helpers only).
- Written for the Linux back end of DaoMai 0.2.4: no virtual calls, no module-variable writes, no floats in the library.

## Consumers

Searched `E:\github\tigr-*` and `E:\github\DaoMaiViewPhone-Tigr` for `tigr_websocket` and `tigr_websocket`:

- `DaoMaiViewPhone-Tigr/core/server/srv_ws.tg` imports `websocket_accept_key` (unchanged, still exported).
- `tigr_bytes` mentions `tigr_websocket` `_utf8.tg` in its README (documentation only, no import).
- No other `tigr-*` repository imports it.
