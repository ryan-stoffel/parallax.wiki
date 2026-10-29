# Decision Records

A decision that affects more than one issue gets a record in [`docs/decisions/`](https://github.com/ryan-stoffel/parallax/tree/develop/docs/decisions). Records supersede [`docs/PLAN.md`](https://github.com/ryan-stoffel/parallax/blob/develop/docs/PLAN.md) where they differ, and a later record can supersede an earlier one. The [full index](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/README.md) lists every record with a one-line summary.

This page groups them by topic. Records are written for contributors and describe the decision as made, so the code is the final word on what ships.

## Process and repo

| Record | Topic |
| --- | --- |
| [0001](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0001-ci-before-product-code.md) | CI before product code |
| [0021](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0021-linear-work-record.md) | Linear is the work record |
| [0003](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0003-naming.md) | Naming: Parallax and `plxd` |
| [0018](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0018-pr-visuals-on-request.md) | PR visuals on request |

## Platform and app

| Record | Topic |
| --- | --- |
| [0022](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0022-desktop-app.md) | The desktop app's stack and layout |
| [0023](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0023-cross-platform.md) | macOS, Windows, and Linux |
| [0085](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0085-ui-style-guide.md) | UI style guide |
| [0083](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0083-project-surfaces.md) | A Project's surfaces read as one place |
| [0033](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0033-sidebar-attention.md) | Sidebar shows what needs you |
| [0075](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0075-arc-sidebar.md) | Arc-style sidebar |
| [0087](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0087-sidebar-rows-no-areas-or-folders.md) | Rows, no areas or folders |
| [0090](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0090-projects-page-and-spaces.md) | Projects page and Spaces |
| [0073](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0073-areas.md) | Areas |
| [0076](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0076-chrome-extensions-library.md) | Chrome extensions in the side panel browser |

## plxd core

| Record | Topic |
| --- | --- |
| [0007](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0007-editor-plxd-protocol.md) | JSON-RPC over `plxd attach` |
| [0010](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0010-plxd-attach.md) | How `plxd attach` starts plxd |
| [0009](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0009-plxd-data-folder-and-project-host.md) | Data folder and exit codes |
| [0052](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0052-orchestration-kernel.md) | Orchestration kernel |
| [0059](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0059-orchestration-rewrite.md) | Orchestration rewrite after T3 Code |
| [0060](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0060-provider-sessions.md) | Provider sessions across turns |
| [0016](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0016-event-log-retention.md) | Event log retention |
| [0014](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0014-agent-runs.md) | Agent runs |
| [0013](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0013-worker-sandbox.md) | Worker sandbox |

## Threads

| Record | Topic |
| --- | --- |
| [0017](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0017-normal-threads.md) | Normal threads |
| [0034](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0034-threads-are-full-claude-code.md) | A thread is full Claude Code |
| [0027](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0027-claude-permission-modes.md) | Claude permission modes |
| [0031](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0031-permission-requests.md) | Permission requests over stdio |
| [0054](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0054-provider-neutral-access-levels.md) | Access levels for every provider |
| [0048](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0048-durable-queue-and-steer.md) | Queued messages and steer |
| [0049](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0049-auto-resume-usage-limits.md) | Resume after usage limits |
| [0050](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0050-fork-a-thread.md) | Fork a thread at a turn |
| [0058](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0058-thread-naming.md) | Thread naming |
| [0062](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0062-checkpoints-and-revert.md) | Checkpoints and revert |
| [0047](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0047-thread-search-and-context.md) | Thread search and context |
| [0026](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0026-prompt-images.md) | Images in prompts |
| [0071](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0071-file-uploads.md) | File uploads |
| [0074](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0074-files-move-in-chunks.md) | Files move in chunks |
| [0041](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0041-thread-lineage-and-host-mcp.md) | Thread lineage and host MCP |

## Providers and accounts

| Record | Topic |
| --- | --- |
| [0004](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0004-subscription-providers.md) | Subscriptions through official CLIs |
| [0012](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0012-account-routing.md) | Account routing |
| [0040](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0040-provider-instances.md) | Provider instances and ACP agents |
| [0061](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0061-claude-agent-sdk.md) | Claude through the Agent SDK |
| [0035](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0035-codex-threads.md) | Codex on `codex app-server` |
| [0036](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0036-cursor-threads.md) | Cursor threads |
| [0053](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0053-cursor-sdk.md) | Cursor through its SDK |
| [0055](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0055-opencode-http.md) | OpenCode over HTTP |
| [0070](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0070-ollama-cloud.md) | Ollama Cloud |
| [0088](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0088-hubs.md) | Account pools are gone, several accounts warn |
| [0089](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0089-cliproxyapi-hubs.md) | CLIProxyAPI hubs |
| [0039](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0039-usage-from-ccusage.md) | Usage page |
| [0050](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0050-github-setup.md) | GitHub setup with `gh` |
| [0086](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0086-github-through-plxd.md) | GitHub through plxd |
| [0067](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0067-clerk-accounts.md) | Parallax accounts in Clerk |
| [0037](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0037-accounts.md) | Supabase accounts (superseded by 0067) |

## Projects

| Record | Topic |
| --- | --- |
| [0024](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0024-coordinator-chat.md) | Coordinator chat |
| [0042](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0042-project-children-are-threads.md) | Children are threads |
| [0078](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0078-coordinator-instructions-pinned.md) | Coordinator instructions are pinned |
| [0079](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0079-coordinator-continuity.md) | Coordinator continuity |
| [0019](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0019-coordinator-mcp-tools.md) | Coordinator MCP tools |
| [0025](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0025-coordinator-wake-ups.md) | Coordinator wake-ups |
| [0043](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0043-project-inbox-and-autonomy.md) | Inbox and autonomy |
| [0044](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0044-project-memory.md) | Project memory |
| [0005](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0005-shared-context-folder.md) | Shared context folder |
| [0081](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0081-board-items.md) | Board items |
| [0082](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0082-you-memory-across-machines.md) | You memory across machines |
| [0045](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0045-integration-branch.md) | Integration branch |
| [0046](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0046-project-scheduler.md) | Placing children across accounts |
| [0057](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0057-project-threads-on-another-computer.md) | Threads on another computer |
| [0032](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0032-project-names-and-icons.md) | Names and icons |
| [0038](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0038-image-icons.md) | Image icons |
| [0069](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0069-spaces.md) | Spaces |

## Agent tools and triggers

| Record | Topic |
| --- | --- |
| [0063](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0063-schedules-pr-watches-and-delegation.md) | Schedules, webhooks, PR watches, delegation |
| [0064](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0064-agent-ui-tools-and-terminals.md) | Terminals and browser, HTML, device tools |
| [0077](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0077-computer-use.md) | Computer use |
| [0084](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0084-upstream-serve-sim.md) | iOS Simulator streaming |

## Remote access

| Record | Topic |
| --- | --- |
| [0065](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0065-remote-reach.md) | Reach from any device |
| [0056](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0056-parallax-connect.md) | Parallax Connect over Tailscale |
| [0072](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0072-connect-stays-up.md) | Connect keeps plxd running |
| [0068](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0068-relay.md) | Parallax Relay |
| [0066](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0066-update-connected-hosts.md) | Updating connected hosts |

## Releases

| Record | Topic |
| --- | --- |
| [0028](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0028-release-channels.md) | Nightly and standard releases |
| [0051](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0051-promote-a-nightly.md) | Promote a nightly |
| [0029](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0029-app-packaging.md) | App packaging |
| [0030](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0030-release-versions.md) | Release versions and signing |
| [0006](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0006-release-versioning-and-packaging.md) | Versioning and packaging (early) |

## History: the editor fork

| Record | Topic |
| --- | --- |
| [0002](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0002-editor-fork-strategy.md) | Editor fork strategy |
| [0008](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0008-editor-overlay.md) | Editor overlay |
| [0011](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0011-agents-window-baseline.md) | Agents window baseline |
| [0015](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0015-subagent-chats.md) | Subagent chats |
| [0020](https://github.com/ryan-stoffel/parallax/blob/develop/docs/decisions/0020-drop-the-editor-fork.md) | Drop the editor fork |
