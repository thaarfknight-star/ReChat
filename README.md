<h1 align="center">ReChat</h1>

<p align="center">
  <b>Free, open-source Kick live chat &amp; donation goal overlays for Meld Studio on Windows.</b><br>
  Real-time Kick Pusher chat, Donofa / MasterStream / Telelivee goals, per-scene CSS profiles, and truly transparent browser overlays — no login required.
</p>

<p align="center">
  <a href="https://github.com/thaarfknight-star/ReChat/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#development">Development</a> ·
  <a href="CHANGELOG_FA.md">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/thaarfknight-star/ReChat/actions/workflows/build.yml"><img src="https://github.com/thaarfknight-star/ReChat/actions/workflows/build.yml/badge.svg" alt="Build"></a>
  <a href="https://github.com/thaarfknight-star/ReChat/releases/latest"><img src="https://img.shields.io/github/v/release/thaarfknight-star/ReChat?color=713BFF&label=release" alt="Latest release"></a>
  <a href="https://github.com/thaarfknight-star/ReChat/releases"><img src="https://img.shields.io/github/downloads/thaarfknight-star/ReChat/total?color=1D9E75" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3C3489" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/Tauri%20v2-Rust%20%2B%20TS-534AB7" alt="Tauri v2 + Rust + TypeScript">
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-6A62C9" alt="MIT OR Apache-2.0"></a>
</p>

<p align="center">
  <b>English</b> ·
  <a href="docs/readme/README.fa.md">فارسی</a>
</p>

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Real-time Kick Chat</b><br>
      Connects directly via Kick's Pusher WebSocket with username colors, badges, emotes, pinned messages, message deletion, and automatic reconnect.
    </td>
    <td width="33%" valign="top">
      <b>Donation Goal Overlays</b><br>
      Built-in live polling for Donofa, MasterStream, and Telelivee donation goals with transparent backgrounds — no chroma key needed.
    </td>
    <td width="33%" valign="top">
      <b>Per-Scene Profiles &amp; CSS</b><br>
      Create dedicated overlay URLs (<code>/chat?profile=…</code> &amp; <code>/goal?profile=…</code>) with live preview and a syntax-highlighted CSS editor.
    </td>
  </tr>
</table>

## Install

Download the latest Windows installer from [Releases](https://github.com/thaarfknight-star/ReChat/releases/latest), run ReChat, and add the local overlay URLs as Browser Sources in **Meld Studio** (or OBS):

- **Chat Overlay**: `http://localhost:17874/chat`
- **Goal Overlay**: `http://localhost:17874/goal`

## Features

- **Kick Live Chat (`kick.rs`, `kick_auth.rs`)**: Real-time Pusher stream with badges, emotes, user colors, pinned messages, deletions, and resilient auto-reconnect.
- **Donation & Goal Sources (`goal.rs`, `masterstream.rs`, `telelivee.rs`)**: Live polling for Donofa, MasterStream, and Telelivee goals without storing credentials.
- **Transparent Local Overlay Server (`server.rs`)**: Serves alpha-transparent overlays locally on port `17874` with per-scene profile routing.
- **Theme & Custom CSS Studio (`theme.rs`)**: Live preview, syntax-highlighted CSS editor, and built-in Meld Studio setup guide.

## Architecture

| Module | Responsibility |
| --- | --- |
| `src-tauri/src/kick.rs` / `kick_auth.rs` | Kick Pusher WebSocket chat client & optional auth helpers |
| `src-tauri/src/goal.rs` / `masterstream.rs` / `telelivee.rs` | Live donation goal fetchers for Donofa, MasterStream, and Telelivee |
| `src-tauri/src/server.rs` | Local HTTP/WebSocket server serving `/chat` and `/goal` overlays |
| `src-tauri/src/theme.rs` | Theme presets, per-scene profiles, and custom CSS persistence |
| `src/chat.ts` / `src/goal.ts` / `src/main.ts` | Overlay renderers and desktop configuration UI |

## Development

```bash
git clone https://github.com/thaarfknight-star/ReChat.git
cd ReChat
npm install
npm run tauri dev
```

## Privacy & Security

All settings, themes, and CSS profiles stay strictly on your local computer. ReChat collects zero telemetry and requires no account login to display chat or goal overlays.

## Contributors

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/thaarfknight-star">
        <img src="https://github.com/thaarfknight-star.png?size=96" width="72" height="72" alt="thaarfknight-star"><br>
        <b>thaarfknight-star</b>
      </a><br>
      <sub>Creator &amp; Maintainer</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/apps/gemini-code-assist">
        <img src="https://www.gstatic.com/lamda/images/gemini_sparkle_v002_d4735304ff6292a690345.svg" width="72" height="72" alt="Gemini"><br>
        <b>Gemini</b>
      </a><br>
      <sub>AI Co-Developer</sub>
    </td>
  </tr>
</table>

## License

Dual-licensed under **MIT** ([LICENSE-MIT](LICENSE-MIT)) or **Apache-2.0** ([LICENSE-APACHE](LICENSE-APACHE)), at your option.

<p align="center">
  <a href="https://github.com/thaarfknight-star/ReChat/stargazers"><img src="docs/media/star-history.svg" alt="ReChat Star History" width="680"></a>
</p>
