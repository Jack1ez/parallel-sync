# Parallel Sync

Two-way Google Drive sync for Obsidian vaults, with parallel transfers.
Obsidian Vault 與 Google Drive 雙向同步，支援並行傳輸。

- `main.js` / `manifest.json` — plugin release files (also the in-plugin update source)
- `callback.html` — Google sign-in redirect page, hosted via GitHub Pages at
  https://jack1ez.github.io/parallel-sync/callback.html
  It only forwards Google's one-time sign-in code to
  `obsidian://parallel-sync-auth` on your device; it stores and sends nothing else.

Forked from GSync by dg0988 (MIT). See upstream for the original project.
