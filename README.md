# homebrew-coderelay

Homebrew tap for the [Code[Relay]](https://github.com/miguelriotinto/CodeRelay) server and CLI: a remote terminal
relay that keeps your terminal sessions alive on your Mac and lets the Code[Relay] apps attach to them from another
Mac, an iPhone, or an Android phone.

## Install

```bash
brew install miguelriotinto/coderelay/coderelay
claude-relay setup     # starts the server, prints a pairing code
```

On Apple silicon the formula pours a prebuilt bottle (elsewhere it builds from source) with two commands: `claude-relay` (the CLI) and `claude-relay-server`
(the daemon). `setup` starts the server as a background service; `brew services start coderelay` does the same by
hand. Pair a device with the code it prints, or mint a token with `claude-relay token create --label "my-device"`.

The formula was renamed from `clauderelay`; existing installs follow the rename automatically.

## Defaults

- WebSocket: port 9200
- Admin API: port 9100, localhost only
- Configuration: `~/.claude-relay/config.json`

## Get the apps

- **Mac:** [notarized DMG](https://github.com/miguelriotinto/coderelay-app/releases/latest)
- **Linux and Android:** [CodeRelay releases](https://github.com/miguelriotinto/CodeRelay/releases/latest)

`Formula/coderelay.rb` is written by CodeRelay's release workflow on every release — do not edit its url, sha256 or
bottle block by hand. Issues and source: [miguelriotinto/CodeRelay](https://github.com/miguelriotinto/CodeRelay).

---

<p align="center">
  <sub>Part of the Code[] family:
  <a href="https://github.com/miguelriotinto/codewhisper-app">Code[Whisper]</a> ·
  <a href="https://github.com/miguelriotinto/CodeRelay">Code[Relay]</a> ·
  <a href="https://github.com/miguelriotinto/homebrew-codeproxy">Code[Proxy]</a> ·
  <a href="https://github.com/miguelriotinto/codemark-app">Code[Mark]</a> ·
  <a href="https://github.com/miguelriotinto/codelock-app">Code[Lock]</a> ·
  <a href="https://github.com/miguelriotinto/codegrid-app">Code[Grid]</a> ·
  <a href="https://github.com/miguelriotinto/codedock-app">Code[Dock]</a></sub>
</p>
