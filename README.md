<div align="right"><strong><a href="./README-cn.md">🇨🇳中文</a></strong>  | <strong>🇬🇧English</strong></div>

# 🔄 Parallel Sync — Google Drive sync for Obsidian

<div style="display: flex;justify-content: center;" align="center">
	<a href="https://github.com/Jack1ez/parallel-sync/blob/main/manifest.json">
    <img src="https://img.shields.io/badge/version-1.2.6-blue?style=flat-square" alt="version">
  </a>
	<a href="https://obsidian.md" style="margin: 0 5px;">
    <img src="https://img.shields.io/badge/Obsidian-1.12.3%2B-7C3AED?style=flat-square" alt="Obsidian">
  </a>
  <a href="https://github.com/Jack1ez/parallel-sync/blob/main/LICENSE">
		<img alt="GitHub" src="https://img.shields.io/github/license/Jack1ez/parallel-sync?style=flat-square">
	</a>
</div>

## 📑 Introduction

> **Parallel Sync is a two-way Google Drive sync plugin for Obsidian vaults, with parallel transfers.**
> It uses your own Google OAuth client, so files only ever go between your device and your Google Drive — no third-party sync service in between.

**💡 Features:** Up to **3 files upload/download concurrently** with progress display and limited retries · **Bilingual UI** (English / 中文, follows Obsidian's language by default) · **One-click updates** from this repository, with backup and rollback on failure · **Sync deletions toggle** · **One-way protection modes** (local wins / cloud wins) · Conflict copies, exclude rules, max file size limit, optional settings/themes/plugins sync across devices.

**🔋 Forked from:** [GSync](https://github.com/dg0988/ObsidianGSync) by dg0988 (MIT). Thanks to the original author for the foundation this builds on.

## 🚀 How to install

Manual install (not in the Obsidian community plugin store yet):

### 1. Download

Download `main.js` and `manifest.json` from this repository.

### 2. Put them in your vault

Create the folder `.obsidian/plugins/parallel-sync/` in your vault and put both files in it:

```text
<your-vault>/.obsidian/plugins/parallel-sync/
├── main.js
└── manifest.json
```

### 3. Enable the plugin

Restart Obsidian, then enable **Parallel Sync** under Settings → Community plugins.

> ⚠️ **Disable the original GSync plugin first.** Parallel Sync is a fork of GSync; running both against the same vault will cause conflicts.

### 4. Sign in with Google

Parallel Sync uses **your own** Google OAuth client:

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Drive API**.
2. Under **APIs & Services → Credentials**, create an **OAuth client ID** of type **Web application**.
3. Add this exact **Authorized redirect URI**:

   ```text
   https://jack1ez.github.io/parallel-sync/callback.html
   ```

4. In the plugin settings, enter the client ID and client secret, then click **Sign in with Google** and approve access in your browser.
5. Choose the Drive folder to sync (e.g. `Obsidian/Jackie Note`; created if missing).

The callback page ([`callback.html`](callback.html), hosted via GitHub Pages) only forwards Google's one-time sign-in code to `obsidian://parallel-sync-auth` on your device. It stores nothing and sends nothing anywhere else. You can also host your own copy and point the **Sign-in redirect page** setting at it.

**Updating:** use **Check for updates** in the plugin settings for one-click updates, or replace `main.js` / `manifest.json` manually and restart Obsidian.

## 🕹 How to use it

| function | description |
| --- | --- |
| **🔄 Sync now** | Ribbon icon, command palette (**Parallel Sync: Sync now**), or the settings page |
| **⏰ Auto-sync** | Set an interval in minutes (`0` = off), and/or sync on startup |
| **📊 Progress** | Status bar shows checking/transfer progress; last sync report is in the command palette |
| **📂 Folder pairs** | Sync specific vault folders to different Drive folders, in addition to the whole vault |
| **🌐 Language** | Auto / 中文 / English in settings; Auto follows Obsidian's UI language |

One vault per plugin instance (Obsidian plugins are per-vault).

## 🧰 More Functions

**Beyond basic two-way sync, Parallel Sync provides a few protection switches:**

<details><summary>1. 🗑 Sync deletions toggle (default on)</summary><br>
<p>

- **On:** deleting a file on one side moves it to the trash on the other (Drive trash / Obsidian trash).
- **Off:** deletions stay on that side only — the other copy is kept and is not restored here. Turning it back on syncs those deletions on the next sync.

</p>
</details>
<details><summary>2. 🛡 One-way protection modes (default off)</summary><br>
<p>

| Mode | Effect |
| --- | --- |
| **Off (two-way)** | Normal two-way sync |
| **Local wins (upload only)** | Drive changes and deletions never overwrite or delete local files |
| **Cloud wins (download only)** | Local changes and deletions are never uploaded |

Deletions still follow the **Sync deletions** switch in both modes. Applies to notes/files, not settings/plugins sync; view-only folders stay view-only.

</p>
</details>
<details><summary>3. ⚔️ Conflict handling</summary><br>
<p>

If both sides changed the same file, Drive's version is saved as a `(conflict …)` copy so nothing is silently lost.

</p>
</details>
<details><summary>4. ⚙️ Settings & plugins sync</summary><br>
<p>

Optionally keep Obsidian settings, themes and community plugins the same on every device, using the vault's config folder inside the whole-vault Drive folder. Parallel Sync's own settings and each device's window layout are never synced. Restart Obsidian after changes arrive.

</p>
</details>

## ❓ Question

<details>
	<summary>1. Why do I need my own Google OAuth client❓</summary>
	<p>So your files only go between your device and your Google Drive. The refresh token stays on your device; no third-party server sees your notes.</p>
</details>
<details><summary>2. Can I run it together with GSync❓</summary><br>
<p>No. Parallel Sync is a fork of GSync — disable the original GSync before enabling Parallel Sync on the same vault, or the two will fight over the same files.</p>
</details>
<details><summary>3. What is not implemented yet❓</summary><br>
<p>

Honest list:

- No save-triggered sync (only manual, interval, and startup sync).
- No move/rename detection — moving a folder is treated as delete + new files, so content may be re-transferred.
- No offline queue and no three-way Markdown merge (conflicts keep a `(conflict …)` copy instead).
- No immediate pull when returning to the foreground on mobile; iOS syncs in the foreground only.
- Shared Drives are not supported.
- First sync compares/hashes existing files and can take a while on large vaults.

</p>
</details>
<details><summary>4. Where are the release files❓</summary><br>
<p>

| File | Purpose |
| --- | --- |
| `main.js` / `manifest.json` | Plugin release files; also the in-plugin update source |
| `callback.html` | Google sign-in redirect page (GitHub Pages) |
| `LICENSE` | MIT license |

</p>
</details>

## ❤️ Support

If Parallel Sync helps you, a ⭐ on this repository is appreciated.

## ✨ Acknowledgements

Forked from [GSync](https://github.com/dg0988/ObsidianGSync) by **dg0988**. Thanks to the original author for the foundation this builds on.

## 📄 License

Licensed under the [MIT License](LICENSE). The original copyright notice is retained in the license file.
