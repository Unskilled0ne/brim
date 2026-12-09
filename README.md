> **Moved.** This guard is now `brim` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# brim

**Request bodies capped before they fill memory — an unbounded-read DoS proven blocked both ways in CI.**

A handler that does `body = stream.read()` trusts the client about size. Send a
multi-gigabyte body — or a slow, endless one — and the process buffers all of it,
exhausting memory: a cheap denial of service. `brim` reads with an explicit
ceiling and rejects anything larger, buffering **at most the cap plus one byte**,
and proves both directions on every push.

```
read_unbounded(5 MB stream)                 ─► buffers all 5 MB in memory       → DoS (the risk)
read_capped(5 MB stream, max_bytes=1000)     ─► BodyTooLarge, ≤ 1001 bytes read   → BLOCKED (bounded)
read_capped("hello world", max_bytes=1000)   ─► b"hello world"                     → OK
read_capped(cap bytes) / (cap+1 bytes)        ─► accepted / rejected                → EXACT BOUNDARY
```

## How it works

[`brim.py`](brim.py):

- **`read_capped(stream, max_bytes)`** — reads exactly `max_bytes + 1` bytes. If
  the result is longer than `max_bytes`, the body is over the limit, so it raises
  `BodyTooLarge` and **never reads or buffers the rest** — the memory used is
  bounded by the cap regardless of how big the client's body is.
- **`read_unbounded`** — `stream.read()`, included only to demonstrate the
  exhaustion in the tests.

The test drives both through a `CountingStream` that records how many bytes were
actually pulled, proving the capped reader stops at `cap + 1`.

## Run it

Requires Docker.

```bash
bash tests/run_bodysize.sh
```

Expected tail:

```
 brim body size limit: 7 passed, 0 failed
```

## Layout

```
brim.py            read_capped (bounded read + BodyTooLarge) + read_unbounded (the demo)
tests/test_brim.py the two-way proof (unbounded buffers 5 MB, capped stops at cap+1; boundary cases)
tests/run_bodysize.sh runs it in a pinned Python image
.github/workflows/ CI: the body-size proof + shellcheck
```

## Limits (what this does and does not prove)

- **A `Content-Length` header is a claim, not a limit.** Enforce the cap on the
  bytes you actually read, as here; don't trust the declared length (and reject
  conflicting/absent length on chunked bodies). Set the limit at the proxy *and*
  the app.
- **Cap the right unit per endpoint.** A JSON API wants a small cap; an upload
  endpoint a larger one streamed to disk, not memory. Also bound per-field sizes
  and the number of multipart parts.
- **Size is one DoS vector.** Pair with request rate limiting (companion `weir`
  repo), decompression-ratio limits (companion `ration` repo) and timeouts for
  slow senders — a tiny but endless body needs a time/idle limit, not just a byte
  cap.
- **`read_unbounded` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
