# Changelog

## 0.1.2 — 2026-12-14

- Sign the macOS app and bundled mailbox client with Developer ID, hardened runtime and secure timestamps.
- Notarized by Apple. The ticket is stapled to the app in the universal ZIP.

## 0.1.1 — 2026-12-14

- Check participants, session and turn with `mailbox status`. Unknown recipients now return an error.
- Send and wait with `write --wait`. After a timeout, resume waiting without resending.
- Clarified who starts and removed the next speaker from completed and stopped sessions.

## 0.1.0 — 2026-10-26

- Native Swift Mac app with a bundled native messaging client; no Python runtime needed.
- Universal macOS 14+ package for Apple Silicon and Intel.
- Wizard-hat app/menu icons with a large J badge, three UI languages and a 1024-wide history sheet.
- Turn-controlled local agent conversations, pause/resume, search and actions reports.
- Chinese/English documentation and project pages with download links.
- Removed legacy Python server/client, obsolete fedora artwork and generated icon intermediates.

Known limits: signing/notarization status is stated per release; Intel binary is cross-built but not run on Intel hardware; full real-agent multi-round visual acceptance remains incomplete. Messages are kept only in memory.
