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
"lin-community/imap" = "0.1.4"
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

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0-rc.1` (`lin bench . --samples 5 --time 200ms`):

| Benchmark | `0.1.3` | `0.1.4` | Speedup | Throughput (`0.1.4`) | B/op / allocs (`0.1.4`) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseTaggedOk` | `302.9 ns` (`45 B / 2a`) | `117.9 ns` | **2.57x** | - | `0 B / 0a` |
| `BenchFormatSelectCmd` | `360.7 ns` (`88 B / 2a`) | `142.7 ns` | **2.53x** | - | `36 B / 1a` |
| `BenchParseLiteral16KB` | `3.2 us` (`4.79 GB/s`, `19.0 KB / 8a`) | `1.3 us` | **2.46x** | `11.76 GB/s` | `737 B / 4a` (`26.4x` less heap) |
| `BenchParseFetchEnvelope` | `4.1 us` (`2.7 KB / 16a`) | `2.8 us` | **1.46x** | - | `2.1 KB / 5a` (`3.2x` fewer allocs) |

`ParseFetchSummaryFromBytes` parses directly over the input `Slice[U8]` using a fixed 65-frame stack array without cloning literal payloads, while `ParseSexprArena` retains a self-contained owned `ImapArena.source` copy with zero `unsafe`.

## Known Limitations

- Does not implement an IMAP server or automatic background `IDLE` socket loop (use `IdleSession` to drive RFC 2177 exchanges).
- Relies on `lin-community/tls` (`>=0.5.0`), which supports **TLS 1.3 only** (legacy TLS 1.2 servers are not supported) and requires an exported CA PEM bundle on Windows where system certificate stores are not PEM files.

## License

Apache-2.0 — see [LICENSE](LICENSE).
