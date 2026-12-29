# imap

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0` 的纯 Lin **IMAP4rev1/rev2** 客户端（`RFC 3501` / `RFC 9051`）：包含 **Sans-IO 扁平 Arena** 响应/字面量解析器、RFC 2177 `IDLE` 状态机、有界 MIME/RFC 2047 解码器，以及基于 `lin-community/tls`（`>=0.5.0`）的强校验 **TLS 1.3** IMAPS/STARTTLS 传输层。非测试源码零 `std.ffi`、`@Extern`、`@Link` 与 `unsafe`（`[pure]`）。

## 核心特性

- **Sans-IO 纯核心**（`src/errors.lin`、`src/types.lin`、`src/protocol.lin`、`src/arena.lin`）：
  - 无 IO、无系统时钟、无全局可变状态，天然兼容 `wasm32` / `js` 目标。
  - `ParseResponseLine(line, limits)` 准确识别 `TaggedOk`、`TaggedNo`、`TaggedBad`、`Untagged`、`Continuation`，兼容 `\r\n` 与 `\n`，并拒绝行内嵌 CR/LF/NUL 走私。
  - **扁平 Arena（`ImapArena`）**：全部节点通过 `I32` 索引连接（零自递归值枚举），安全解析 `LIST` 与 `FETCH` / `ENVELOPE` 嵌套列表（硬顶 `IMAP_MAX_DEPTH = 64`、`IMAP_MAX_ARENA_NODES = 16384`）。
  - **分配前字面量长度防线**：伪造超大 `{999999999}` 或溢出字面量长度在分配任何缓冲前即返回 `.LimitExceeded`。
  - 严格拦截 tag、用户名、密码、邮箱名、搜索条件、flags 与 store 模式中的 CRLF / NUL / 控制字符注入。
- **RFC 2177 `IDLE` 与有界 MIME / RFC 2047 解码器**（`src/idle_mime.lin`，纯 Sans-IO）：
  - `IdleSession` 状态机（`IdleState`：`Ready`、`AwaitingContinuation`、`Idling`、`DonePending`、`Finished`；`IdleEvent`：`Exists`、`Expunge`、`Recent`、`Fetch`、`Bye`、`Other`），提供 `StartCommand`、`DoneCommand` 与 `FeedLine`。
  - 有界 `multipart/*` 解析器（`ParseMimeMessage` 配合 `MimeLimits`）、`DecodeBase64Mime`、`DecodeQuotedPrintable`、`DecodeRfc2047Header` 与 `SanitizeAttachmentFilename`。
- **目标门控 TLS 1.3 客户端**（`@file:When(BuildTarget.HAS_NET)`：`src/transport.lin`、`src/client.lin`）：
  - 提供 `ConnectTls` / `ConnectTlsWithConfig`（隐式 IMAPS）与 `ConnectStartTls` / `ConnectStartTlsWithConfig`（显式 `STARTTLS` 升级并清空明文预读缓冲）。
  - 强制 `insecureSkipVerify = false`，握手失败绝不回退明文。
  - 覆盖核心命令：`Login`、`List`、`Select`、`Search`、`FetchSummary`、`Store`、`Expunge`、`Logout` 与幂等 `Close`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/imap" = "0.1.4"
```

## 快速上手

### Sans-IO 响应解析与命令构造

```lin
import imap

let limits = imap.ImapLimits.Default()
let cmd = try imap.FormatSelectCmd("A1", "INBOX")

match try imap.ParseResponseLine("A1 OK [READ-WRITE] SELECT completed\r\n", limits) {
	.TaggedOk(tag, text) => Println(tag + ": " + text)
	_ => {}
}
```

### IMAPS / STARTTLS 客户端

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

需要指定自定义 SNI 域名或根证书 PEM 时，请调用 `ImapClient.ConnectTlsWithConfig(host, port, limits, serverName, rootCaPem)` 或 `ImapClient.ConnectStartTlsWithConfig(host, port, limits, serverName, rootCaPem)`。

## 性能基线

在 Apple Silicon (`aarch64-macos`) 上使用 `Lin 0.22.0-rc.1`（`lin bench . --samples 5 --time 200ms`）实测：

| 基准测试 | `0.1.3` | `0.1.4` | 加速比 | 吞吐（`0.1.4`） | 内存 / 分配（`0.1.4`） |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseTaggedOk` | `302.9 ns`（`45 B / 2a`） | `117.9 ns` | **2.57x** | - | `0 B / 0a` |
| `BenchFormatSelectCmd` | `360.7 ns`（`88 B / 2a`） | `142.7 ns` | **2.53x** | - | `36 B / 1a` |
| `BenchParseLiteral16KB` | `3.2 us`（`4.79 GB/s`，`19.0 KB / 8a`） | `1.3 us` | **2.46x** | `11.76 GB/s` | `737 B / 4a`（堆占用降低 `26.4x`） |
| `BenchParseFetchEnvelope` | `4.1 us`（`2.7 KB / 16a`） | `2.8 us` | **1.46x** | - | `2.1 KB / 5a`（分配次数减少 `3.2x`） |

说明：`ParseFetchSummaryFromBytes` 基于 65 帧栈数组直接对输入 `Slice[U8]` 解析，无需拷贝 16 KiB 字面量载荷；`ParseSexprArena` 仍保留自包含的 `ImapArena.source` 拷贝且全程零 `unsafe`。

## 已知限制（Known Limitations）

- 不包含 IMAP 服务端实现或自动后台 `IDLE` 套接字循环（可通过 `IdleSession` 驱动 RFC 2177 状态流转）。
- 依赖 `lin-community/tls`（`>=0.5.0`），仅支持 **TLS 1.3**（不支持旧版 TLS 1.2 服务端）；Windows 下系统证书库非 PEM 文件，需显式传入导出的 CA PEM。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
