# Performance

Recorded with `daomai build --release` (DaoMai 0.2.4, Windows x64, one machine, one run each). Reproduce with `tests/bench_throughput.tg`, `tests/bench_pmd.tg` and `tests/bench_net.tg`. The first four rows are the plain codec, the rest compression and sockets.

| Operation | Throughput |
| --- | --- |
| `mask_bytes` (mask or unmask, 1 MB) | about 80-95 MB/s |
| Plain codec: client send + server receive, 100 byte binary messages | about 140,000 messages/s |
| Plain codec: client send + server receive, 1 MB messages in 64 KiB frames (two masking passes) | about 21 MB/s |
| UTF-8 encode + validate | about 26 MB/s |
| permessage-deflate level 1, 1 MB JSON-like text (ratio 0.17): compress / decompress | 34 / 31 MB/s |
| permessage-deflate level 3, same text (ratio 0.16): compress / decompress | 26 / 33 MB/s |
| permessage-deflate level 6, same text (ratio 0.13): compress / decompress | 14 / 35 MB/s |
| permessage-deflate, 1 MB random bytes (stored, ratio 1.0003): compress / decompress | 8-10 / 25-30 MB/s |
| permessage-deflate level 1, 200 byte text messages with context takeover, send + receive | about 13,000 messages/s |
| Sockets, one process on loopback, plain: 100 byte echo round trips | about 11,800/s (WSL Debian: 15,900/s) |
| Sockets, plain: 1 MB message echoed (2 MB moved per round trip) | about 21-23 MB/s (WSL: 16-17) |
| Sockets, permessage-deflate: 100 byte echo round trips | about 4,600/s (WSL: 4,300/s) |
| Sockets, permessage-deflate: 1 MB compressible / random message echoed | about 14 / 5 MB/s (WSL: 14 / 4) |

These are ceilings of the `list[int]` representation on that compiler and of `tigr-deflate` 0.2.0 (about 7 times slower than zlib at decoding); a native byte-buffer type would be several times faster. For reference, v0.2.0 measured the plain codec rows at 95, 22 and 26 MB/s before the ownership changes; they are unchanged within noise.
