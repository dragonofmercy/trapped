<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" alt="Trapped" width="96" height="96">
</p>

<h1 align="center">Trapped</h1>

<p align="center">A local SMTP mail catcher for Windows, for developers who need to see what their app sends.</p>

<p align="center">
  <a href="https://github.com/dragonofmercy/trapped/releases/latest"><img src="https://img.shields.io/github/v/release/dragonofmercy/trapped?color=2563eb&label=version" alt="Version"></a>
  <a href="https://github.com/dragonofmercy/trapped/releases"><img src="https://img.shields.io/github/downloads/dragonofmercy/trapped/total?color=2563eb&label=downloads" alt="Downloads"></a>
  <a href="https://tauri.app/"><img src="https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white" alt="Tauri 2"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D7" alt="Windows 10 and 11, x64">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a" alt="License: MIT"></a>
  <a href="https://github.com/dragonofmercy/trapped/stargazers"><img src="https://img.shields.io/github/stars/dragonofmercy/trapped?style=flat&color=eab308" alt="Stars"></a>
  <a href="https://ko-fi.com/dragonofmercy"><img src="https://img.shields.io/badge/Donate-Ko--fi-ff5e5b?logo=kofi&logoColor=white" alt="Donate on Ko-fi"></a>
</p>

![Trapped](.github/screenshot.webp)

Trapped listens on `127.0.0.1:2525`, accepts every message, never relays anything, and shows what it caught like a webmail: the HTML rendering, the text version, the raw source, the headers and the attachments. Point your app's mail settings at it, send, and click the links in the mail (email verification, password reset, 2FA).

## Features

- **Catches everything** - any sender, any recipient, nothing ever leaves your machine.
- **Inboxes** - the SMTP username picks the inbox, so each project gets its own. An inbox is created on its first mail; mail sent without a username goes to `Inbox-Name`.
- **Mail view** - HTML (desktop or mobile width), text, source, headers and attachments. Tabs only show when the mail has that content. Inline images (`cid:`) are displayed.
- **Attachments** - open or save them. Executable files can only be saved.
- **Search and bulk delete** in the mail list, unread counts per inbox.
- **Configurable** - SMTP port, and listen address: `127.0.0.1` (this machine only) or `0.0.0.0` (other machines too, e.g. a shared Docker host).
- **Tray icon** - closing the window keeps Trapped running in the notification area.
- **Automatic updates** - when a new version is out, a banner offers to install it. Nothing is installed without your click, and no network means no banner.

## Laravel setup

```
MAIL_MAILER=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=2525
MAIL_USERNAME=Inbox-Name
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

`MAIL_USERNAME` is the inbox the mail lands in; any password is accepted. No TLS. When Trapped listens on `0.0.0.0`, use this machine's IP as `MAIL_HOST` on the other machines. The Options window shows this block with your current port, ready to copy.

## Where things are stored

- Mails and settings: `%APPDATA%\com.trapped.desktop\trapped.db`. Past 5 GB, new mails are refused until you delete some.
- Opened attachments: `%LOCALAPPDATA%\com.trapped.desktop\attachments\` (emptied at each start)

## Requirements

- Windows 10 or 11
- Microsoft Edge WebView2 Runtime (already included in Windows 11 and up-to-date Windows 10)

## Building from source

Requires [Rust](https://rustup.rs) and [Node.js](https://nodejs.org).

```
npm ci
npm run tauri build -- --no-sign
```

The MSI and NSIS installers are written to `src-tauri\target\release\bundle\`. The `--no-sign` option skips signing the update files, which needs the maintainer's private key.

For development: `npm ci`, then `npm run tauri dev`.

## AI disclaimer

This application is developed with the help of [Claude Code](https://claude.com/claude-code),
an AI coding assistant. I decide what gets built and review the changes, and every
feature is tested by hand by me before it is released.

## Support

If this project helps to increase your productivity, you can give me a cup of coffee :)

<a href="https://ko-fi.com/dragonofmercy"><img src="https://cdn.ko-fi.com/cdn/kofi2.png?v=3" alt="Donate" width="160"></a>

## License

MIT
