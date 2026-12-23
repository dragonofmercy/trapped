# Changelog

All notable changes to Trapped are listed here. The format follows [Keep a Changelog](https://keepachangelog.com) and versions follow [Semantic Versioning](https://semver.org).

## [1.2.0] - 2026-12-23

- Security: a small mail repeating an embedded image thousands of times can no longer crash Trapped
- Security: the name of an attachment can no longer point the Save window to another folder or a network share
- Security: more executable file types can only be saved, not opened (`.jse`, `.vbe`, `.msp`, `.iso`, `.py`...)
- About window with the version and links to GitHub
- Links in a mail open in your browser even while its images are still loading
- Detects another program using the port on `127.0.0.1` when listening on `0.0.0.0`
- Other options can be saved while the port is busy
- Disk space of deleted mails is given back at the next start, once more than half of the file is empty
- Large inboxes show 500 mails at a time, and large mail sources only their first MB until you ask for the rest

## [1.1.0] - 2026-12-23

- Security: a client can no longer fill the memory with endless lines, connections, recipients or mails
- New mails are refused once the stored mails reach 5 GB, until you delete some; nothing is deleted automatically
- The sending app now gets an error when a mail could not be stored
- Asks for confirmation before accepting mail from other machines (`0.0.0.0`)
- Updated dependencies, including security fixes

## [1.0.0] - 2026-11-04

- Catches every mail your apps send to `127.0.0.1:2525`, nothing is ever delivered
- One inbox per SMTP username, created on its first mail
- See each mail as HTML (desktop or mobile width), text, source and headers
- Open or save attachments
- Search mails, delete several at once, unread counts per inbox
- Change the port, and accept mail from other machines on your network
- Keeps running in the tray when you close the window
- Automatic updates
