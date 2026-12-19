# stickleetoto

I'm a software engineering student building [DevSeat](https://github.com/DevSeat). I design local tools that help AI agents remember project decisions, choose what to read, and run calculations.

## [BIO Community Edition](https://github.com/stickleetoto/BIO-CE-Public) · Local memory for AI tools

**If I make a design decision in Claude Code today, how does Codex pick it up tomorrow?**

I built BIO CE so both tools can save and recall project decisions through the Model Context Protocol (MCP). Memories live in SQLite on your Windows PC. In the desktop app, you can see which tool wrote each version, mark a memory as wrong, or restore an earlier version.

I'm working on cross-script search. If you save `TokenScope` and later type `토큰스코프` in Korean, how can BIO CE find the same project without surfacing unrelated memories?

[v1.1.1 release notes](https://github.com/stickleetoto/BIO-CE-Public/blob/main/RELEASE_NOTES_v1.1.1.md) · [Known limitations](https://github.com/stickleetoto/BIO-CE-Public/blob/main/docs/known-limitations.md)

## Tools for coding agents

| Project | What it does |
| --- | --- |
| [Yekaterina](https://github.com/stickleetoto/Yekaterina) | Exposes 1,486 operations (v1.5.0) through three MCP tools — `yk.find`, `yk.spec`, and `yk.compute`. |
| [TokenScope](https://github.com/stickleetoto/TokenScope) | Estimates a file's token count locally before an agent reads it. |
| [MCPMeter](https://github.com/stickleetoto/MCPMeter) | Measures traffic, latency, and estimated token counts for individual MCP tool calls. |
| [Cognitive Guard](https://github.com/DevSeat/devseat-cognitive-guard-public) | Trims context before a model call using deterministic Python code. |
| [Smart Kernel Brain](https://github.com/stickleetoto/Smart-Kernel-Brain) | Finds local files by name through a Rust CLI, daemon, or MCP server. |
| [GitMake](https://github.com/stickleetoto/GitMake) | Turns a folder or ZIP into a GitHub update you can review before publishing and verify afterward. |

## Research and simulations

- **[WINN/CIN](https://github.com/stickleetoto/WINN-CIN)** — Can local rules learned on a small 3D grid work on a larger one? In one [Phase 2 experiment](https://github.com/stickleetoto/WINN-CIN/blob/main/docs/RESEARCH_STATUS.md), the learned rule performed worse after 48 steps than after 24.
- **[PHYSIS AI](https://github.com/stickleetoto/PHYSIS-AI)** — A Korean-language math and physics workbench. Plot the derivative of a position function, then run a simulation to check your prediction against the measured velocity.

## How I work

I define the interfaces and failure cases, use AI coding agents to implement changes, and check the results against regression tests and benchmarks.
