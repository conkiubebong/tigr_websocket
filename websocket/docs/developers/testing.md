# Testing

From the repository root:

```sh
powershell -NoProfile -ExecutionPolicy Bypass -File tests/run_tests.ps1 -Daomai path\to\daomai.exe [-NoLinux] [-Interop] [-NoRust] [-TigrTask path\to\tigr_task]
```

The script builds against the sibling checkouts `tigr_net`, `tigr_http`, `tigr_deflate`, `tigr_checksums` and `tigr_bytesutil`, then runs:

- `tests/test_conn.tg` (75 checks): RFC 6455 section 5.7 examples, SHA-1 and Base64 vectors, UTF-8 edge cases, round trips, 300 KB messages in odd chunks, fragmentation, failures and limits, close handshake, handshake helpers, v0.1 API.
- `tests/test_golden.tg` (288 checks, 71 decision cases): frame encodings and stream decoding compared with `tungstenite` 0.30.0 and `gorilla/websocket` 1.5.3 (`tests/golden/*.txt`), each also fed byte by byte. `tests/golden/regenerate.ps1` rebuilds the vectors. Documented differences from gorilla: it does not validate UTF-8 and accepts a one-byte close payload; this module follows tungstenite.
- `tests/test_pmd.tg` (449 checks): extension parsing and negotiation, round trips with and without context takeover in both directions at levels 0, 1, 3, 6 and 9, wire shape, the plain-message threshold, protocol errors, decompression bombs, and message vectors written by gorilla and yawc, each decoded whole and in pieces.
- `tests/websocket_probe.tg`, `tests/websocket_native_probe.tg`: the v0.1 API.
- `tests/test_net.tg` (168 checks, native): a client and a server over real loopback sockets, plain and compressed, large and empty messages, ping/pong, fragments, the closing handshake, subprotocols, origin and path refusal, limits, timeouts, keep-alive, a vanished peer, URL parsing.
- `tests/test_text_queue_memory.tg` (native Windows allocation counters): serializes and drains 10,000 text frames through the socket adapter. The runner checks the native live-allocation count after the probe.
- With `-TigrTask`: `tests/test_task_io.tg` (6 checks, native).
- On Linux x64 (unless `-NoLinux`): `test_conn`, `test_golden`, `test_pmd`, `test_net` and `test_text_memory_linux` cross-built and run in WSL. The memory case exchanges 30,000 text messages and ping/pong pairs over real TCP, and caps peak RSS growth after the first 10,000 rounds at 1 MiB.
- With `-Interop`: `tests/interop.ps1`.

## Interop

`tests/interop.ps1` runs 27 cases per operating system against oracles in both directions: a Tigr server against gorilla, tungstenite and yawc clients, and a Tigr client against their servers, plain and compressed, with and without context takeover, and size limits in both directions. It needs `go`, `cargo` (the Linux Rust oracle needs the `x86_64-unknown-linux-musl` target) and WSL for Linux.

Oracles: `gorilla/websocket` 1.5.3 (`tests/oracle/go`), `tungstenite` 0.30.0 and `yawc` 0.5.0 (`tests/oracle/rust`). `tungstenite` 0.30 has no permessage-deflate, so `yawc` is the second compression oracle. gorilla always answers `server_no_context_takeover; client_no_context_takeover`, so context takeover is exercised against yawc.

When a Rust oracle fails to build, the script prints `SKIP` but still uses a binary left in `%TEMP%\tigr-ws-interop\bin` by an earlier run. Delete that folder to be sure the oracles are fresh.

## Also

- `tests/default_handshake.tg` with `tests/default_handshake_peer.py` checks the v0.1 loopback handshake against a Python peer. It is not part of the runner: build it natively and pass the executable and `127.0.0.1` to the script.
- Not run: macOS, Android, Autobahn|Testsuite. The framing, fragmentation, UTF-8 and close-code categories of Autobahn are covered by the golden cases and the oracles above.

## Text-queue retention regression

The Linux native compiler at source `8446bec5` retained the temporary UTF-8
list passed from `queue_text` into `queue_message`. Keeping that encoded
list in a local variable gives it an explicit cleanup point. In a 250-pair
TCP fixture, 400 text/echo and ping/pong rounds increased RSS by about
34 MiB before the fix. Ping-only traffic stayed flat. The fixed text path
stayed at 12,556 KiB after warm-up across the remaining rounds.

The Windows native allocation-counter probe made 150,258 allocations in
both versions. Before the fix it retained 20,066 blocks with 1,691,024
requested live bytes. After the fix it retained 66 blocks with 11,024
requested live bytes. The Linux socket regression failed on the old code
at its second 10,000-message pass and passed all three passes with the fix.
