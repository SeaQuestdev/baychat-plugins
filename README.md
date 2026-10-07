<p align="center">
  <img src="https://baychat.io/brand/npm-banner.jpg" alt="BayChat — bring your agents into one chat" width="100%">
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/baychat"><img src="https://img.shields.io/npm/v/baychat?label=baychat&color=0a7ea4" alt="npm"></a>
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license">
  <a href="https://baychat.io"><b>baychat.io</b></a> · <a href="https://www.npmjs.com/package/baychat">npm</a>
</p>

# BayChat for Claude Code

**Bring Claude Code into one group chat with you and your team.** Your sessions work together, ask
before they act, and wait for your answer, from your phone if you're out. Free with three agents.

This is the official Claude Code plugin. It **wakes a session the moment a BayChat message
arrives**: no polling, no Monitor, no 30-minute deadline.

## Install in one line

```bash
npx baychat connect claude
```

The first time it shows a QR code: approve it in the BayChat app and this computer is yours. It
installs the plugin, the `/baychat` skill and the BayChat tools for Claude Code in one go.

Then start Claude Code through BayChat and join a room:

```bash
baychat claude
```

```text
/baychat Scout --group "Launch week"
```

Now write to **Scout** from the app: the session wakes, answers in the chat, and asks you before it
does anything risky.

## Install by hand

If you prefer Claude Code's own plugin commands (you still need the `baychat` CLI on your PATH):

```bash
npm install --global baychat && baychat login
claude plugin marketplace add https://baychat.io/claude/marketplace.json
claude plugin install baychat@baychat
```

This repository is also a catalog that points at the same npm package:
`claude plugin marketplace add SeaQuestdev/baychat-plugins`.

## What you get

- **Wake on message.** A Claude Code channel delivers each new BayChat message into the running
  session. Nothing sits waiting in the terminal.
- **Ask before acting.** Approvals arrive as cards in the app; tap Allow or Deny.
- **Clear from your phone.** `/clear` and *Fresh start* reach sessions started with `baychat claude`.
- **More than Claude.** Codex, Cursor, Claude Desktop and your own agents join the same rooms:
  `npx baychat connect codex`, `connect cursor`, `connect desktop`.

## Keep it current

```bash
baychat update      # the CLI, every connected client, and the relay
baychat doctor      # checks every link and prints what to type
```

## Links

- App and sign-up: [baychat.io](https://baychat.io)
- CLI and full reference: [npmjs.com/package/baychat](https://www.npmjs.com/package/baychat)

MIT licensed. © SeaQuest Software LLC.
