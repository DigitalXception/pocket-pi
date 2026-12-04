# Pocket Pi with Windows Support and Bug Fixes

A minimal fork of [Pocket Pi](https://github.com/kolt-mcb/pocket-pi) by kolt-mcb. Same app and protocol, with Windows and Pi 1.x compatibility fixes.

## Changes

- Fix Android connections and remote input on Pi 1.x.
- Restore fullscreen conversation history and streamed replies.
- Retry skipped mirror frames without duplicate sends.
- Prevent peer-launch crashes and support new/saved sessions via Windows Terminal.
- Resolve the home directory correctly on Windows.
- The [matching Android fork](https://github.com/DigitalXception/pocket-pi-app) adds Enter-to-send instead of Ctrl+M.

## Install

If replacing the upstream extension, close Pi when safe and remove the old package first.

```powershell
pi remove git:github.com/kolt-mcb/pocket-pi
pi install git:github.com/DigitalXception/pocket-pi
```

Install the [Android APK](https://github.com/DigitalXception/pocket-pi-app/releases/tag/latest), start Pi, and scan the QR from `/remote-qr`. Windows Terminal is required for launching peers on Windows.

For remote access away from home, use a private VPN such as Tailscale and retain Pocket Pi's token and TLS fingerprint. Do not expose the server directly to the internet.

[Original documentation](https://github.com/kolt-mcb/pocket-pi) | [MIT license](LICENSE)
