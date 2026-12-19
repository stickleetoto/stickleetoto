<img src="./assets/rooftop.svg" width="100%" alt="stickleetoto — a cat watching the city at dusk from a rooftop">

I'm a software engineering student building [**DevSeat**](https://github.com/DevSeat). I make local tools that help coding agents remember decisions, choose which files to read, and run calculations.

## <img src="./assets/memory.svg" width="26" height="26" alt="" align="absmiddle"> BIO Community Edition

**If I make a design decision in Claude Code today, how does Codex pick it up tomorrow?**

I built [BIO CE](https://github.com/stickleetoto/BIO-CE-Public) so both agents can share project memories through the Model Context Protocol (MCP). The data stays in SQLite on your Windows PC. In the desktop app, you can see who wrote each version, flag a mistake, or restore an earlier version.

> **What I'm working on** · If I save `TokenScope` and search for `토큰스코프` in Korean, can BIO CE find the same project without pulling in unrelated memories?

[Source code](https://github.com/stickleetoto/BIO-CE-Public) · [v1.1.1 release notes](https://github.com/stickleetoto/BIO-CE-Public/blob/main/RELEASE_NOTES_v1.1.1.md) · [Known limitations](https://github.com/stickleetoto/BIO-CE-Public/blob/main/docs/known-limitations.md)

## <img src="./assets/terminal.svg" width="26" height="26" alt="" align="absmiddle"> Tools for coding agents

| Project | What it does |
| :--- | :--- |
| [TokenScope](https://github.com/stickleetoto/TokenScope) | Estimates how many tokens a file will cost before the agent reads it. |
| [MCPMeter](https://github.com/stickleetoto/MCPMeter) | Measures traffic, latency, and estimated token counts per MCP call. |
| [Cognitive Guard](https://github.com/DevSeat/devseat-cognitive-guard-public) | Trims context in Python before a request reaches the model. |
| [Yekaterina](https://github.com/stickleetoto/Yekaterina) | Offers 1,486 operations in v1.5.0 through `yk.find`, `yk.spec`, and `yk.compute`. |
| [Smart Kernel Brain](https://github.com/stickleetoto/Smart-Kernel-Brain) | Finds local files by name through a Rust CLI, daemon, or MCP server. |
| [GitMake](https://github.com/stickleetoto/GitMake) | Turns a folder or ZIP into a GitHub update you can review before publishing and verify afterward. |

## <img src="./assets/flask.svg" width="26" height="26" alt="" align="absmiddle"> Research and simulations

**[WINN/CIN](https://github.com/stickleetoto/WINN-CIN)** · How well do local rules learned on a small 3D grid scale? Even on a 4×4×4 grid, [one experiment](https://github.com/stickleetoto/WINN-CIN/blob/main/docs/RESEARCH_STATUS.md) saw success drop from 98.4% at 24 steps to 85.8% at 48.

**[PHYSIS AI](https://github.com/stickleetoto/PHYSIS-AI)** · A Korean-language math and physics workbench. Plot the derivative of a position function, then compare it with the velocity measured in a simulation.

---

**How I work** · I design interfaces and define failure cases. AI coding agents help implement changes, and I check the results with regression tests and benchmarks.
