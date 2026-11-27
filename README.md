<p align="center">
  <img src="assets/icon.png" width="112" alt="Levamen">
</p>

<h1 align="center">Levamen</h1>

<p align="center"><strong>One person. A whole team.</strong><br>一个人，就是一支团队。</p>

<p align="center">
  <a href="https://github.com/oldtan2020/levamen-super-bot/releases"><strong>Download</strong></a>
  ·
  <a href="https://levamen.app">Website</a>
</p>

Levamen is a local-first super assistant. You set the goal; the main Bot breaks it down, hands each piece to a Bot with the right skills, and keeps the work in one shared workspace. You watch the progress and make the final call. From a one-person company to a client site, it gives one person a team's capacity.

## Download

Every installer is in [Releases](https://github.com/oldtan2020/levamen-super-bot/releases).

| Platform | Installer |
| --- | --- |
| macOS (Apple Silicon) | `Levamen-*.dmg` or `Levamen-*.zip` |
| Windows (x64) | `Levamen*.exe` |
| Linux (x64) | `Levamen-*.AppImage` |

Each release includes `SHA256SUMS.txt`.

## Install

These builds are unsigned.

**macOS** — open the `.dmg`, drag Levamen to Applications, then right-click Levamen → **Open**. If macOS says the app is damaged:

```bash
xattr -dr com.apple.quarantine /Applications/Levamen.app
```

**Windows** — run the installer. If SmartScreen appears, choose **More info → Run anyway**.

**Linux**

```bash
chmod +x Levamen-*.AppImage
./Levamen-*.AppImage
```

## What you get

- **A team of Bots** — one main Bot plans; specialists execute. Every step stays visible and reviewable.
- **Voice conversations** — on-device wake word and speech recognition, natural online voices.
- **Local-first** — conversations, memory and files stay on your computer. Account, licence and the Bot marketplace use the cloud.
- **Bot marketplace** — install signed, licensed Bots as your work grows.
- **macOS, Windows and Linux.**

## Verify a download

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
Get-FileHash .\Levamen*.exe -Algorithm SHA256
```

Compare the hash with the same file in `SHA256SUMS.txt`.

## Links

- Website: [levamen.app](https://levamen.app)
- Author: KevinTan
- WeChat: tantan6911
- Email: [author@levamen.app](mailto:author@levamen.app)

## Acknowledgments

Levamen builds on two open-source projects, both MIT licensed:

- [pi](https://github.com/earendil-works/pi) — the engine is built on the pi SDK.
- [dsh-bots](https://github.com/kadaliao/dsh-bots) — our Bot orchestration began with its team model.

Thank you to their authors and contributors.

## License

Levamen is free to use. © 2026 Levamen. All rights reserved. The source code is not published in this repository.
