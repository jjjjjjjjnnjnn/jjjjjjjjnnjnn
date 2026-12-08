# Robert (@jjjjjjjjnnjnn)

Independent developer building local-first developer tools, verifiable AI agent runtimes, and cross-platform systems utilities.  
独立开发者，专注本地优先工具、可验证智能体运行时与跨平台系统自动化。

> **Philosophy:** Reproducible artifacts, explicit failure boundaries, zero fake fixes.  
> **Live Playground:** [Try `dsh-remedy` directly in your browser](https://jjjjjjjjnnjnn.github.io/dsh-remedy/)

---

### Active Public Suite (Agent Runtimes & Tooling)

| Project | Role | Verified Highlights | Install / Link |
|---|---|---|---|
| **[ai-terminal-pet](https://github.com/jjjjjjjjnnjnn/ai-terminal-pet)** | 56 px always-on-top AI agent status strip (`1.0.24` / DSH `1.2.37` / OpenCode `1.0.24`) | `4.58 MiB` static Go binary (`CGO_ENABLED=0`), `516` tests, zero telemetry; tracks DeepSeek Harness, Claude Code, OpenCode, Antigravity locally (Windows unsigned / SmartScreen, macOS CI-only) | `dsh plugin add dsh-ai-terminal-pet` · [Releases](https://github.com/jjjjjjjjnnjnn/ai-terminal-pet/releases) |
| **[dsh-remedy](https://github.com/jjjjjjjjnnjnn/dsh-remedy)** | Resident stream repair & session doctor for DeepSeek Harness (`0.5.1`) | Splits provably fused tool-call arguments on `llm/stream` and re-throws ambiguous payloads unchanged; `55` patches (`as of 0.4.20` fact card), `523` tests / `7` mutation gates, zero `app.asar` patches, macOS CI-only | `dsh plugin add dsh-remedy` · [Playground](https://jjjjjjjjnnjnn.github.io/dsh-remedy/) |
| **[dsh-triage](https://github.com/jjjjjjjjnnjnn/dsh-triage)** | Offline, read-only judgment layer & pre-flight compatibility CLI for DSH (`0.4.0` npm / `v0.3.15` GitHub) | Generates upgrade-day admission cards & pinpoints silent plugin failures (`1,016` tests `as of 0.3.13`; `--apply` backup + `--undo`; local HTTP route has no DSH auth check; macOS CI-only) | `dsh-triage upgrade --to next --card` · [Repo](https://github.com/jjjjjjjjnnjnn/dsh-triage) |

<details>
<summary>Archived / Unmaintained Experiments</summary>

- **[relayos-mcp](https://github.com/jjjjjjjjnnjnn/relayos-mcp)** — Multi-agent orchestrator MCP server for Claude Code and Cursor workflows *(archived / unmaintained)*
- **[auto-site-dl](https://github.com/jjjjjjjjnnjnn/auto-site-dl)** — Resilient media extraction & archiving CLI with SSRF guardrails *(archived / unmaintained)*
- **[aftermask](https://github.com/jjjjjjjjnnjnn/aftermask)** — Local small-LLM narrative runtime demo in Godot 4 *(archived / unmaintained)*

</details>
---

### Proof & Engineering Discipline

I publish reproducible benchmarks, formal counterexamples, and the exact boundary where a claim stops holding — never vanity download totals or inflated promises.

- **DSH `llm/stream` & `dsh-remedy-core` (`0.5.1`):** Single-pass structural JSON splitters & resealers with `0` runtime dependencies (`25.8 kB` core tarball), tested across `523` tests and `7` mutation-checked gates (`7/7` caught).
- **Pre-flight vs. In-flight (`dsh-triage` + `dsh-remedy`):** Across a measured `192`-unit DSH profile (`upgrade-card`), `119` declared rows are denied and `73` are indeterminable on a target runtime before clicking upgrade; during runtime, `dsh-remedy` repairs provable fused calls or re-throws the original failure unchanged.
- **Multi-Terminal Overlay (`ai-terminal-pet`):** `516` Go tests across `15` packages, local named-pipe aggregation with zero outbound network.
- **Upstream Triage:** Answering real failure reports with reproducible local artifacts in [DeepSeek Harness Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).

---

### Connect & Packages

- **npm:** [npmjs.com/~jjjjjjjjnnjnn](https://www.npmjs.com/~jjjjjjjjnnjnn) (`dsh-remedy`, `dsh-remedy-core`, `dsh-triage`, `dsh-ai-terminal-pet`, `opencode-ai-terminal-pet`)
- **dev.to:** [dev.to/jjjjjjjjnnjnn](https://dev.to/jjjjjjjjnnjnn)
- **X:** [@JJjj1955714](https://x.com/JJjj1955714)
- **Email:** [rongjiajun2025@outlook.com](mailto:rongjiajun2025@outlook.com)
