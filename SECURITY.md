# Security policy

## Supported versions

Only the [latest release](https://github.com/dragonofmercy/trapped/releases/latest) gets security fixes. Trapped offers the update itself when a new version is out.

## Reporting a vulnerability

Please do not open a public issue. Use [private vulnerability reporting](https://github.com/dragonofmercy/trapped/security/advisories/new) on GitHub instead, so the problem stays private until a fix is released.

Include the Trapped version, your Windows version, the steps to reproduce and what an attacker could do with it. If a specific mail triggers the problem, attach its raw source with any personal data removed.

## Known limits

Trapped is a development tool and should not be exposed to the internet. These behaviors are intended and are not vulnerabilities:

- The SMTP server has no TLS and accepts any username and password.
- When it listens on `0.0.0.0`, any machine that can reach the port can send mail to it. The default is `127.0.0.1`, this machine only.
- Trapped limits connections, mail size and storage, but a client that can reach the port can still use up those limits and keep other mails from getting in.
- Caught mails are stored unencrypted in `%APPDATA%\com.trapped.desktop\trapped.db`.
- Remote images in a mail are loaded when you open it, so their server sees your IP address and knows the mail was opened. Scripts in mails are blocked.

A mail that runs scripts in the app, reads or writes files it should not, or crashes Trapped is a vulnerability, so please report it.
