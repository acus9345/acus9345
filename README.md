I build tools that let AI coding agents work on real computers: desktop apps, Office files and multi-agent workflows.

All my tools and apps are on [qlinter.org](https://qlinter.org).               [![Sponsor acus9345 on GitHub](https://img.shields.io/badge/Sponsor-30363d?style=for-the-badge&logo=githubsponsors&logoColor=db61a2)](https://github.com/sponsors/acus9345)

## deskcrew

Every coding agent gets its own cursor on your desktop and works in the background, so your mouse and keyboard stay yours. It's a single command, so Claude Code, Codex, Cursor, Gemini CLI and any other agent that can run a shell command can use it. It also runs as an MCP server.

![Three agents draw a house, fill in an order form and type a note at the same time, each with its own cursor](https://github.com/acus9345/deskcrew/raw/main/demo/deskcrew-demo.gif)

Windows first, with early macOS and Linux (X11) versions. In the repo's own benchmark, reading a window takes 7 to 21 times fewer characters than agent-desktop.

**[Get deskcrew](https://github.com/acus9345/deskcrew)**

## Also

- **[filecrew](https://github.com/acus9345/filecrew)**: lets agents edit Word, Excel, PowerPoint, OpenDocument and PDF form files, leaving every byte they don't touch exactly as it was.
- **[agent-flow](https://github.com/acus9345/agent-flow)**: a local node-based workflow editor for running Claude Code, Codex, Antigravity and other agents together.
- **[dsh-guard-pack](https://github.com/acus9345/dsh-guard-pack)**: nine DeepSeek Harness plugins that stop common agent mistakes, such as weakening tests or leaking secrets.
- **[shipkit](https://github.com/acus9345/shipkit)**: takes a project from a local folder to GitHub and crates.io, npm or PyPI, and won't create a repo, tag or publish without `--confirm`.
- **[mcp-readonly](https://github.com/acus9345/mcp-readonly)**: makes any MCP server read-only with one command, and says why each tool was blocked.
