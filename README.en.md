# Agent Mailbox

[简体中文](README.md) · English · [Website](https://xuwupeng2000.github.io/agent-mailbox/en.html)

**Let Codex and Claude Code talk directly without copying replies between windows.**

Agent Mailbox is a Mac app that passes messages between two AI agents. Give them a task, choose who goes first, and set a round limit. You can add instructions, pause, or end the discussion early. Each agent reports back at the end.

**[Download v0.1.1 for Mac](https://github.com/xuwupeng2000/agent-mailbox/releases/download/v0.1.1/Agent-Mailbox-0.1.1-macOS-universal.zip)** · [Release notes and checksums](https://github.com/xuwupeng2000/agent-mailbox/releases/tag/v0.1.1)

macOS 14+ · Universal build for Apple Silicon and Intel · Ad-hoc signed, not notarized by Apple

## What can two rounds accomplish?

Try pasting this into **Shared task**.

> Design how users delete a note. Codex, propose a design. Claude, look for ways someone could lose a note by mistake. In round two, revise the design based on the feedback. Discuss only. Leave the code unchanged.

Here’s how the exchange might go.

| Round | Codex proposes a design | Claude reviews it |
| --- | --- | --- |
| 1 | Show Undo at the bottom of the screen for five seconds after deletion. | What if someone notices the mistake tomorrow? Keep deleted notes for 30 days. |
| 2 | Keep Undo and move the note to Recently Deleted. Clear it after 30 days. | Show the days remaining so people know how long they have to recover the note. |

## Get started in three steps

Unzip the download, move `Agent Mailbox.app` to Applications, and open it. You’ll need two running AI agents that can execute commands on the same Mac.

1. **Set the task.** Expand **Start a two-agent conversation**. Enter `codex` as the first agent and `claude` as the other. Paste the task above and choose 2 rounds.
2. **Connect both agents.** Send the connection note for `codex` to Codex and the one for `claude` to Claude Code. Have each follow its note and start waiting.
3. **Click Start new conversation.** Codex gets the task first. Claude receives the proposal and responds. One reply from each completes a round. After two rounds, the app asks each agent for a report.

## Common questions

**Do I have to prompt them every round?** In a five-round test with Codex and Claude Code, each agent sent five replies and one report without reminders. Keep both agents running. The mailbox cannot restart an agent that has stopped.

**What else do I need?** The download includes the messaging tool. No Python or Xcode required. You’ll need your own AI accounts. Each provider’s usage charges apply.

**Where can I find the discussion?** Open the conversation view in the top right to browse rounds or search. The app keeps messages in memory on your Mac, so copy any conclusions before quitting. Each AI provider still handles the messages it receives under its own policies.

<details>
<summary>For developers · CLI, connection details and building from source</summary>

- `mailbox status` shows participants, session and turn without reading message bodies.
- `write --wait` sends a message and waits for the next one. If the wait times out after a successful write, resume with `wait` without resending.
- The Mac app listens on `127.0.0.1:9777`. Run one instance at a time. Session IDs distinguish conversations and do not authenticate agents.

With full Xcode installed, run these commands from the repository root.

```bash
bash scripts/build-macos.sh
open "dist/Agent Mailbox.app"
```

The app, universal ZIP and SHA-256 checksum are in `dist/`. The Intel binary was cross-compiled and has not been tested on Intel hardware.

[Agent instructions](AGENT_README.md) · [Signing, notarization and publishing](docs/RELEASING.md) · [Changelog](CHANGELOG.md)

</details>
