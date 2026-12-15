# Limits and troubleshooting

## Not included

- TLS: `wss://` is refused with `-NET_E_UNSUPPORTED`.
- Extensions other than permessage-deflate.
- permessage-deflate windows below 15 bits. `tigr_deflate` has no window-bits setting, so the compressor always uses a 32 KiB window. A client offer with `server_max_window_bits` below 15 is declined (the next offer is tried, else no extension), and a server answer with `client_max_window_bits` is a handshake failure because the client never offers it. `server_no_context_takeover` and `client_no_context_takeover` are offered and accepted, and the decompressor accepts any window the peer chose.
- Incremental compression of a message that is still being produced.

## Behaviour to know about

- A server `WsSocket` handshake reads one HTTP request and ignores request bodies. `Origin` is checked against `WsConfig.origins` (exact match, empty list means any); authentication and cookies are the application's business (`request_headers` is available after the handshake).
- The default mask generator is not a CSPRNG, see [Core](core.md#creating-a-connection).

## Common problems

| Symptom | Cause and fix |
|---|---|
| Import of `tigr_net`, `tigr_http` or `deflate` fails | `daomai install` does not fetch dependencies: install them by hand, see [Getting started](getting-started.md) |
| Sockets fail under `daomai run` | Use `daomai build` |
| A Linux build cannot resolve `tigr_net_sys` | Add `tigr_net_sys.tg` with `from tigr_net.linux.sys import *` next to the program |
| `from tigr_websocket import unmask_in_place` (or `zeros`, `header_has`) fails | These are not exported by the package; earlier README text listed `unmask_in_place` and `zeros` there by mistake. Use `mask_bytes` |
| Close code 1009 | A frame or message exceeded `max_frame` or `max_message` |
| `daomai run --strict` or `daomai build --strict` fails | See below |

## `--strict`

The module's own files passed the ownership checker when last checked, but test programs, `tigr_deflate` and other modules did not, so a whole program cannot pass the flag yet. Filter the diagnostics to `./tigr_websocket/*` to check this module. The test runner does not use the flag.
