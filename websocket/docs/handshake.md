# Opening handshake

These helpers do not parse HTTP: they take the fields your HTTP layer parsed and return a decision plus the text to send. The [socket adapter](sockets.md) does all of this for you with `tigr_http`.

High-fanout HTTP adapters that already have scalar header values can use
`server_accept_fields` to avoid allocating a temporary header dictionary for
each upgrade. `server_accept` remains the general dictionary-based API.

```tigr
from tigr_websocket import generate_key, server_accept, client_request, client_check_response

def main() -> None:
    # client: 16 random bytes make the key
    key: str = generate_key([9, 8, 7, 6, 5, 4, 3, 2, 1, 0, 11, 12, 13, 14, 15, 16])
    extra: dict[str, str] = {}
    request: str = client_request("example.com", "/chat", key, ["chat"], extra)
    print(request.startswith("GET /chat HTTP/1.1"))      # True

    # server: the headers as your HTTP parser gives them
    headers: dict[str, str] = {"Upgrade": "websocket", "Connection": "Upgrade", "Sec-WebSocket-Version": "13", "Sec-WebSocket-Key": key, "Sec-WebSocket-Protocol": "chat"}
    hs = server_accept("GET", "HTTP/1.1", headers, ["chat"])
    print(hs.ok, hs.status, hs.protocol)                 # True 101 chat

    # client: check the parsed answer (here built from what the server chose)
    answer: dict[str, str] = {"Upgrade": "websocket", "Connection": "Upgrade", "Sec-WebSocket-Accept": hs.response.split("Sec-WebSocket-Accept: ")[1].split("\r\n")[0], "Sec-WebSocket-Protocol": hs.protocol}
    check = client_check_response(101, answer, key, ["chat"])
    print(check.ok, check.protocol)                      # True chat

main()
```

## Server side

`server_accept(method, version, headers, supported_protocols, extension="")` checks GET, HTTP/1.1, `Upgrade`, `Connection`, version 13 and a 16-byte key. It returns a `ServerHandshake` with `ok`, `status`, `error`, `key`, `protocol`, `offered_extensions` and `response` (the text to send, either the 101 answer or a 4xx refusal). The first protocol the client offered that you support is chosen. Checking `Origin` is your policy.

## Client side

- `generate_key(random16)` returns `""` unless given exactly 16 bytes.
- `client_request(host, path, key, protocols, extra_headers)` builds the request.
- `client_check_response(status, headers, key, protocols)` refuses any extension in the answer.
- `client_check_upgrade(...)` takes the same arguments but leaves the answer's extension value in `extensions` for you to check.

Also available: `accept_key`, `header_get`, `header_tokens`, `WS_GUID`, and the digest helpers `sha1`, `b64_encode`, `b64_decode`.

## Extension negotiation

Pure string logic, part of the core. `parse_extensions` splits a `Sec-WebSocket-Extensions` value.

```tigr
from tigr_websocket import PmdConfig, pmd_client_offer, pmd_server_negotiate, pmd_client_accept

def main() -> None:
    cfg = PmdConfig()
    cfg.enabled = True
    offer: str = pmd_client_offer(cfg)
    params = pmd_server_negotiate(offer, cfg)            # params.response goes into the 101 answer
    print(params.ok, params.response)                    # True permessage-deflate
    mine = pmd_client_accept(params.response, cfg)
    print(mine.ok, mine.error == "")                     # True True

main()
```

- `pmd_server_negotiate(header, cfg)` picks the first acceptable `permessage-deflate` offer. Unknown or repeated parameters and bad values are declined (RFC 7692 section 7).
- `pmd_client_accept(header, cfg)` checks the server's answer. A non-empty `error` means the connection must be closed. An empty answer means the server declined: `ok` is false with no error.

To use the result, see [Compression](compression.md).
