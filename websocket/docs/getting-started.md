# Getting started

## Install

```sh
daomai install tigr-websocket
```

The sans-IO core needs no other Tigr module. The compression codec and the socket adapter need four more, at these pinned versions:

```sh
daomai install tigr-websocket
daomai install tigr-net-0.1.1 tigr-http-0.2.0 tigr-deflate-0.2.0 tigr-bytesutil-0.1.5
```

`daomai install` does not fetch dependencies by itself, so `tigr-deflate`'s own dependency `tigr-bytesutil` is listed too.

## Which import

| You want | Import |
|---|---|
| Protocol logic over your own transport | `tigr_websocket` |
| The same under the main name (not in v0.5.0; comes with the next release) | `websocket` |
| Sockets | `tigr_websocket.netio` |
| Compression over your own transport | `tigr_websocket.permessage_deflate` |
| Sockets inside `tigr-task` | `tigr_websocket.task_io` |

`websocket` and `tigr_websocket` re-export the same names. Neither imports the submodules, so the core never pulls in other modules.

## Bytes

Data is a `list[int]` of bytes (0 to 255). `utf8_encode` and `utf8_decode` convert between it and `str`.

```tigr
from tigr_websocket import utf8_encode, utf8_decode, utf8_validate

def main() -> None:
    data: list[int] = utf8_encode("héllo")
    print(len(data), utf8_validate(data))    # 6 True
    print(utf8_decode(data))                 # héllo

main()
```

## Platforms

- Windows x64 and Linux x64 are the tested targets (see [Testing](developers/testing.md)). macOS and Android were not run.
- The sans-IO core runs under `daomai run` and `daomai build`.
- Sockets need a native build (`daomai build`); they do not work under `daomai run`.
- On Linux, a program that uses `tigr-net` needs a one-line file `tigr_net_sys.tg` next to it: `from tigr_net.linux.sys import *`.

Next: [Core](core.md) or [Sockets](sockets.md).
