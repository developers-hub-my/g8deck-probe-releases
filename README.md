# G8Deck Probe

**Monitoring for servers G8Deck does not manage. Push-only. Read-only by default.**

G8Deck Probe is one small binary for a server G8Deck has no access to: a client's or a
third party's host. It reports three things to G8Deck so the server shows up under
Monitoring:

| Signal | Answers |
|---|---|
| Uptime (`ping`) | Is it still reporting? |
| Capacity (`reveal`) | OS, kernel, CPU, memory, how full each disk is |
| Hygiene (`hygiene`) | Is each disk under target, and how did the cleanup run end |

By **Developers Hub Sdn Bhd** · https://devhub.my · a G8Deck product

This repo holds the compiled downloads only. Get them from **[Releases](https://github.com/developers-hub-my/g8deck-probe-releases/releases/latest)**.

## Install it from G8Deck

In G8Deck, open **Monitoring → Probe hosts**, add the server and copy its one-line
installer. Run it as root on that server. The installer is served by your G8Deck control
plane: it fetches the binary from the control plane (never from GitHub), writes the
config and the host's token, and starts the `g8deck-probe` systemd service.

The control plane downloads a pinned version from these releases and checks it against
`SHA256SUMS` before it serves it.

## Downloads

| File | For |
|---|---|
| `g8deck-probe-v<ver>-linux-amd64` | Linux on x86-64 |
| `g8deck-probe-v<ver>-linux-arm64` | Linux on ARM (Graviton, Ampere) |
| `SHA256SUMS` | Checksums |

Static binaries: no runtime, no dependencies.

## Verify a download

```sh
VER=0.1.0
curl -fLO "https://github.com/developers-hub-my/g8deck-probe-releases/releases/download/v$VER/g8deck-probe-v$VER-linux-amd64"
curl -fLO "https://github.com/developers-hub-my/g8deck-probe-releases/releases/download/v$VER/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS
```

## What it can do on your server

- It looks only at the server it is installed on. It never scans the network.
- It only sends, over HTTPS, with a token issued for that one host. It opens no port and
  accepts no commands.
- It sends sizes and counts, never file names or file contents.
- It changes nothing on the server unless cleanup mode is switched on in its config.
- It does not update itself.

`g8deck-probe payload` prints exactly what would be sent, and sends nothing.

The binaries are not code-signed; integrity is the pinned SHA-256.
