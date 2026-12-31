# Hi, I'm Zero

Java Backend & AI Engineering — focused on **stateless MCP (`2026-07-28`) compatibility**, **deterministic offline JVM diagnostics**, and **zero-public-port self-hosted agent bridges**.

专注于 **Java 后端与 AI 工程化**：企业级 Spring Boot 3.5 无状态 MCP 适配、离线可追溯 JVM 诊断、以及零公网端口的自托管智能体桥接工具。

---

## Featured Projects

### [mcp-modern-boot35-starter](https://github.com/z1010223zero-pixel/mcp-modern-boot35-starter)
Stateless **MCP `2026-07-28` ("Modern")** Spring Boot Starter for **Spring Boot `3.5.x` + Java 17+** — zero Boot BOM overrides, opt-in Spring AI `1.1.8` `@Tool` bridge, 3-phase HMAC key rotation, bounded streaming guard, and optional Micrometer `Observation` integration.
- **Verified status**: `0.1.0` Release Candidate — `24/24` official `@modelcontextprotocol/conformance@0.2.0` core + MRTR `input-required-result-*` scenarios passing (`80` passed / `0` failed), `41/41` starter tests, Apache-2.0. *(Not yet published to Maven Central.)*

### [jvm-offline-diag](https://github.com/z1010223zero-pixel/jvm-offline-diag)
Local, offline, deterministic Java 17 CLI + Agent Skill for restricted/intranet environments where live JVM attach (`jcmd`/Arthas) is prohibited.
- **Verified status**: Phase 1 supports HotSpot JDK 17/21 traditional platform-thread `jstack -l` dumps with strict JSON Schema (`jstack-report-v1.1.json`, Draft 2020-12), `evidence_id` line-range traceability, and explicit `confirmed_facts` / `signals` / `refusals` separation.

### [telegram-muse-bridge](https://github.com/z1010223zero-pixel/telegram-muse-bridge)
24/7 self-hosted **Telegram & WeChat (iLink)** remote-control bridge for Meta Muse AI agents — outbound-only HTTPS/long-polling and Noise XX transport, zero public ports.
- **Verified status**: Pure-stdlib Python 3.10+ Telegram core, shared SQLite WAL (Schema v4) ledger, on-demand wake or passive `daemon` keep-awake mode, native approval cards with fail-closed payment guard, `/screen` and single-session `/watch`, MIT.

### [mcp-context-shield](https://github.com/z1010223zero-pixel/mcp-context-shield)
Java 21 single-upstream `stdio` MCP proxy for verifiable, line-number-preserving context compression and redact-first egress filtering during JVM troubleshooting.
- **Verified status**: `v0.1` vertical prototype supporting Classic (`2025-11-25`) and Modern (`2026-07-28`) same-version passthrough with zero extra LLM calls. *(Undergoing Stage 1 validation and independent audit.)*

### [RecodeExpenses](https://github.com/z1010223zero-pixel/RecodeExpenses)
Offline-first Android expense tracker (Android 7.0+, MIT) with integer-cent Room ledger, calculator keypad, on-device Chinese ML Kit receipt OCR, encrypted `.rebk` backups, and optional self-hosted WebDAV/S3 sync.
- **Verified status**: Public preview `v1.3.0-rc13` (`52` suites / `310` JVM unit tests passing, `:app:lintDebug` 0 errors).

---

## Engineering Principles

- **Honest status over hype**: Every repo separates implemented code, verified evidence, and explicit non-goals.
- **Deterministic boundaries**: Strict schemas, redact-first pipelines, fail-closed defaults, and rollback-safe automation.
- **Minimal operational surface**: Stdlib-first where practical, zero public listening ports when outbound polling suffices.

## Focus Areas

`Java 17/21` · `Spring Boot 3.5` · `MCP 2026-07-28` · `JVM Diagnostics` · `Python 3.10+` · `SQLite WAL` · `Self-Hosted Ops` · `Android (Kotlin/Compose)`
