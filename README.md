# imap

English | [简体中文](README.zh-CN.md)

Pure-Lin **IMAP4rev1/rev2** client (`RFC 3501` / `RFC 9051`) built for [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`, featuring a **Sans-IO Flat Arena** response/literal parser, RFC 2177 `IDLE` state machine, bounded MIME/RFC 2047 decoder, and a verified **TLS 1.3** IMAPS/STARTTLS transport over `lin-community/tls` (`>=0.5.0`). Zero `std.ffi`, `@Extern`, `@Link`, or `unsafe` (`[pure]`).

## Features

- **Sans-IO Pure Core** (`src/errors.lin`, `src/types.lin`, `src/protocol.lin`, `src/arena.lin`):
  - Zero I/O, zero clocks, zero global mutable state — portable to `wasm32` / `js` targets.
  - `ParseResponseLine(line, limits)` classifies `TaggedOk`, `TaggedNo`, `TaggedBad`, `Untagged`, and `Continuation`, accepting both `\r\n` and `\n` line endings while rejecting embedded CR/LF/NUL smuggling.
  - **Flat Arena** (`ImapArena`) linked strictly by `I32` indices (no recursive value enums) for safe parsing of nested `LIST` and `FETCH` / `ENVELOPE` payloads up to `IMAP_MAX_DEPTH = 64` and `IMAP_MAX_ARENA_NODES = 16384`.
  - **Pre-allocation literal guard**: oversized `{999999999}` or overflowing literal length markers return `.LimitExceeded` *before* allocating payload buffers.
  - Strict CRLF / NUL / control-character injection rejection across tags, usernames, passwords, mailbox names, search criteria, flags, and store modes.
- **RFC 2177 `IDLE` & Bounded MIME / RFC 2047 Decoder** (`src/idle_mime.lin`, pure Sans-IO):
  - `IdleSession` state machine (`IdleState`: `Ready`, `AwaitingContinuation`, `Idling`, `DonePending`, `Finished`; `IdleEvent`: `Exists`, `Expunge`, `Recent`, `Fetch`, `Bye`, `Other`) with `StartCommand`, `DoneCommand`, and `FeedLine`.
  - Bounded `multipart/*` parser (`ParseMimeMessage` with `MimeLimits`), `DecodeBase64Mime`, `DecodeQuotedPrintable`, `DecodeRfc2047Header`, and `SanitizeAttachmentFilename`.
- **Target-Gated Verified TLS 1.3 Client** (`@file:When(BuildTarget.HAS_NET)` in `src/transport.lin`, `src/client.lin`):
  - `ConnectTls` / `ConnectTlsWithConfig` (implicit IMAPS) and `ConnectStartTls` / `ConnectStartTlsWithConfig` (explicit `STARTTLS` upgrade with plaintext buffer reset).
  - Always enforces `insecureSkipVerify = false` and never downgrades to plaintext on handshake failure.
  - Full command set: `Login`, `List`, `Select`, `Search`, `FetchSummary`, `Store`, `Expunge`, `Logout`, and idempotent `Close`.

## Installation

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/imap" = "0.1.2"
```

## Quick Start

### Sans-IO Parser & Command Formatting

```lin
import imap

let limits = imap.ImapLimits.Default()
let cmd = try imap.FormatSelectCmd("A1", "INBOX")

match try imap.ParseResponseLine("A1 OK [READ-WRITE] SELECT completed\r\n", limits) {
	.TaggedOk(tag, text) => Println(tag + ": " + text)
	_ => {}
}
```

### Verified IMAPS / STARTTLS Client

```lin
import imap

let limits = imap.ImapLimits.Default()
var cli = try imap.ImapClient.ConnectTls("imap.example.com", 993, limits)
defer { cli.Close() }

try cli.Login("alice@example.com", "app-password")
let status = try cli.Select("INBOX")
let hits = try cli.Search("UNSEEN")
if hits.Len() > 0 {
	let summary = try cli.FetchSummary(hits[0])
	Println(summary.subject + " from " + summary.from)
}
try cli.Logout()
```

Use `ImapClient.ConnectTlsWithConfig(host, port, limits, serverName, rootCaPem)` or `ImapClient.ConnectStartTlsWithConfig(host, port, limits, serverName, rootCaPem)` when specifying a custom SNI hostname or root CA PEM bundle.

## Performance Baselines

Measured on `Lin 0.20.2` (`aarch64-macos`, `lin bench . --samples 5 --time 200ms`):

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseTaggedOk` | 2.2 us | 2.2 us | - | 44 B | 2 |
| `BenchParseFetchEnvelope` | 42.3 us | 40.6 us | - | 3.2 KB | 25 |
| `BenchParseLiteral16KB` | 32.3 us | 34.8 us | 483.3 MB/s | 32.8 KB | 14 |
| `BenchFormatSelectCmd` | 3.5 us | 3.6 us | - | 108 B | 3 |

`BenchParseLiteral16KB` currently clones the raw input slice into `ImapArena.source` (so total allocation is ~2× payload size) to keep ownership self-contained with zero `unsafe`.

## Known Limitations

- Does not implement an IMAP server or automatic background `IDLE` socket loop (use `IdleSession` to drive RFC 2177 exchanges).
- Relies on `lin-community/tls` (`>=0.5.0`), which supports **TLS 1.3 only** (legacy TLS 1.2 servers are not supported) and requires an exported CA PEM bundle on Windows where system certificate stores are not PEM files.

## License

Apache-2.0 — see [LICENSE](LICENSE).
