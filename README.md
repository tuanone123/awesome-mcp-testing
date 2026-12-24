<div align="center">

# Awesome MCP Testing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A curated list of tools for testing, evaluating, validating and debugging [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers** — inspectors, conformance suites, eval harnesses, per-language test libraries, security scanners, and CI recipes.

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](./LICENSE)

🌐 **[English](./README.md)** · **[🇻🇳 Tiếng Việt](./README.vi.md)**

</div>

---

> **Why this list?** There are big lists of MCP *servers* and *clients*, and a dedicated list for MCP *security* — but nothing focused on the question every builder eventually asks: **"is my MCP server actually correct, and how do I keep it that way?"** This list collects the tooling to answer that — from a quick handshake smoke test to full spec conformance, agent-level evaluation, and CI. Every link is a real, working project.

## Contents

- [Inspectors & Debuggers](#inspectors--debuggers)
- [Conformance & Protocol Testing](#conformance--protocol-testing)
- [Evaluation & Benchmarks](#evaluation--benchmarks)
- [Integration & Unit Testing Libraries](#integration--unit-testing-libraries)
- [Security & Scanning](#security--scanning)
- [Load & Performance Testing](#load--performance-testing)
- [Continuous Integration (CI)](#continuous-integration-ci)
- [Specs, Guides & Articles](#specs-guides--articles)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

## Inspectors & Debuggers

Interactive tools to poke at a server by hand — call tools, read resources, watch raw protocol traffic.

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — The **official** visual testing tool: a Web UI, CLI and TUI to call tools, read resources, run prompts and watch raw traffic over stdio / SSE / streamable-HTTP. (TypeScript)
- [MCPJam Inspector](https://github.com/MCPJam/inspector) — Open-source platform to chat with, inspect and debug MCP servers and apps; also runs E2E tests, evals and OAuth checks. (TypeScript)

## Conformance & Protocol Testing

Does the server obey the JSON-RPC 2.0 envelope and the MCP spec (handshake, `tools/list` schemas, error codes)?

- [MCP Conformance](https://github.com/modelcontextprotocol/conformance) — The **official** conformance test suite; validates each JSON-RPC message on the wire against the spec's JSON schema for the negotiated version. (TypeScript)
- [mcp-conformance](https://github.com/tuanone123/mcp-conformance) — Zero-dependency CLI smoke test for remote Streamable-HTTP servers: checks the `initialize` handshake, `tools/list` schema validity, `ping`, and JSON-RPC `-32601` error handling, with a CI-friendly exit code. (Node.js)
- [mcp-server-tester](https://github.com/steviec/mcp-server-tester) — CLI that verifies an MCP server behaves correctly both when called directly and via agents, with protocol and schema checks. (TypeScript)
- [mcp-validation](https://github.com/RHEcosystemAppEng/mcp-validation) — Validator that checks JSON-RPC 2.0 format and required fields, inspects advertised capabilities, and emits a JSON report (with optional security analysis). (Python)

## Evaluation & Benchmarks

Beyond protocol correctness: does an LLM + your server actually get the task done?

- [MCP-Bench](https://github.com/Accenture/mcp-bench) — Benchmark for tool-using LLM agents on complex real-world tasks mediated through MCP servers. (Python)
- [MCPBench](https://github.com/modelscope/MCPBench) — Evaluation benchmark for MCP servers across Web Search, Database Query and GAIA; supports local and remote servers. (Python)
- [mcp-eval](https://github.com/lastmile-ai/mcp-eval) — Lightweight eval framework for MCP servers (built on mcp-agent): structural checks plus LLM judges, with OpenTelemetry-backed metrics. (Python)
- [get-mcp-found](https://github.com/ChrisWu132/get-mcp-found) — CLI, agent skill and GitHub Action that runs real Claude Code and Codex jobs to see whether agents find and pick your server, and checks its tools against the Claude and ChatGPT directory rules. (JavaScript)

## Integration & Unit Testing Libraries

Write automated tests for your server in your own test runner. The official SDKs ship in-memory transports so tests run in-process, with no network.

- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) — The **official** Python SDK; its in-memory client/transport is the recommended basis for automated server tests. (Python)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) — The **official** TypeScript SDK; `InMemoryTransport` enables sub-second, in-process integration tests. (TypeScript)
- [FastMCP](https://github.com/jlowin/fastmcp) — Popular Python framework for building MCP servers; ships an in-memory `Client` for fast, deterministic unit tests (see its [testing guide](https://gofastmcp.com/patterns/testing)). (Python)
- [mcp-test-client](https://github.com/crazyrabbitLTC/mcp-test-client) — Testing utility that provides an interface to make tool calls against an MCP server and assert on the responses. (TypeScript)

## Security & Scanning

Security testing is a field of its own — this is a short pointer; see the dedicated [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) list for depth.

- [mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) — Static and dynamic scanner/monitor for MCP connections; detects tool poisoning, rug pulls (tool pinning) and scans tool descriptions. (Python)
- [MCP-Shield](https://github.com/riseandignite/mcp-shield) — Scans installed MCP servers for tool-poisoning attacks, exfiltration channels and cross-origin escalations. (TypeScript)

## Load & Performance Testing

There is no MCP-native load tester yet; the practical approach is to drive the HTTP endpoint with a general-purpose load tool.

- [k6-mcp-server](https://github.com/QAInsights/k6-mcp-server) — An MCP server wrapping Grafana **k6**; a useful reference for load-testing HTTP MCP endpoints. (Python)
- [grafana/run-k6-action](https://github.com/grafana/run-k6-action) — Official Grafana GitHub Action to run k6 load tests in CI, applicable to streamable-HTTP MCP endpoints. (TypeScript)

## Continuous Integration (CI)

There isn't a dedicated, maintained "test my MCP server" GitHub Action yet — the honest recipe is to run one of the CLIs above inside a normal CI job:

- Run a fast smoke test on every push — e.g. `npx mcp-conformance $MCP_URL` (fails the build on any regression). See its [GitHub Actions example](https://github.com/tuanone123/mcp-conformance#use-in-ci-github-actions).
- Script the [MCP Inspector CLI](https://github.com/modelcontextprotocol/inspector) — `npx @modelcontextprotocol/inspector --cli …` is designed for CI and agent feedback loops.
- Run [mcp-server-tester](https://github.com/steviec/mcp-server-tester) or the official [MCP Conformance](https://github.com/modelcontextprotocol/conformance) suite for deeper checks.

## Specs, Guides & Articles

- [MCP Specification (latest)](https://modelcontextprotocol.io/specification/latest) — The canonical protocol specification (JSON schema, SEPs).
- [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) — Source repo for the spec and documentation.
- [MCP Inspector guide](https://modelcontextprotocol.io/docs/tools/inspector) — Official guide to using the Inspector.
- [Debugging MCP](https://modelcontextprotocol.io/legacy/tools/debugging) — Official debugging guide: logging, transports, and common failure modes.
- [Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server) — Official server-building tutorial with testing touchpoints.
- [FastMCP testing guide](https://gofastmcp.com/patterns/testing) — How to write in-memory unit and integration tests for FastMCP servers.

## Related Awesome Lists

- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — The canonical, large list of MCP servers.
- [awesome-mcp-clients](https://github.com/punkpeye/awesome-mcp-clients) — Curated MCP clients.
- [awesome-mcp-devtools](https://github.com/punkpeye/awesome-mcp-devtools) — Dev tools, SDKs and libraries for building MCP servers (closest adjacent list).
- [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) — Curated MCP security resources.

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md). In short: **the project must be real and the link must work**, it must be genuinely about *testing/evaluating/validating* MCP servers, one item per pull request, in the right category, with a one-line factual description.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](./LICENSE) — released under [CC0 1.0 Universal](./LICENSE). To the extent possible under law, the contributors have waived all copyright and related rights to this list. Each listed tool keeps its **own** license — always check the source before use.
