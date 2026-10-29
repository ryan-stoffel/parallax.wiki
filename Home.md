# Parallax

Parallax runs the coding agents you already pay for on computers you own: Claude Code, Codex, Cursor, OpenCode, Ollama Cloud, and any agent that speaks ACP. Each agent works in its own git worktree, and you review its diff when it's done. The agents run in `plxd`, a Rust daemon, on this computer, a machine you reach over SSH, or one on your tailnet. The desktop app runs on macOS, Windows, and Linux, and a web app, an iOS app, and a terminal app reach the same threads.

This wiki covers installing, using, and contributing to Parallax. The source of truth for design decisions is the [decision records](Decision-Records) in the repo.

## Concepts

| Term | Meaning |
| --- | --- |
| Thread | One agent working on one task, usually in its own worktree |
| Project | Work bigger than one chat. A coordinator plans it and starts a child thread for each piece. |
| Space | A named group of chats with no repository |
| Host | A computer running `plxd`. The app can attach to several. |
| Provider | An agent backend such as Claude Code or Codex, signed in on the host |
| Trigger | A schedule, webhook, or pull request watch that wakes an agent |

## Using Parallax

- [Installing](Installing)
- [Getting Started](Getting-Started)
- [Threads](Threads)
- [Providers](Providers)
- [Projects](Projects)
- [Spaces](Spaces)
- [Triggers](Triggers)
- [Hosts](Hosts)
- [Remote Access](Remote-Access)
- [Mobile](Mobile)
- [Terminal](Terminal)
- [Release Channels and Updates](Release-Channels-and-Updates)
- [Troubleshooting](Troubleshooting)

## Contributing

- [Architecture](Architecture)
- [Building from Source](Building-from-Source)
- [Decision Records](Decision-Records)
- [CONTRIBUTING.md](https://github.com/ryan-stoffel/parallax/blob/develop/CONTRIBUTING.md)

## Getting help

Ask questions in [Q&A](https://github.com/ryan-stoffel/parallax/discussions/categories/q-a), propose features in [Ideas](https://github.com/ryan-stoffel/parallax/discussions/categories/ideas), and report bugs in [issues](https://github.com/ryan-stoffel/parallax/issues). Report vulnerabilities privately as described in [SECURITY.md](https://github.com/ryan-stoffel/parallax/blob/develop/SECURITY.md).
