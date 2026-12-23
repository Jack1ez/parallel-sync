# Parallel Sync

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.2.6-blue.svg)](manifest.json)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.12.3%2B-7C3AED.svg)](https://obsidian.md)

**Two-way Google Drive sync for Obsidian vaults, with parallel transfers.**
**Obsidian Vault 與 Google Drive 雙向同步，支援並行傳輸。**

[English](#english) · [中文](#中文) · [License / 授權](#license--授權)

---

## English

Parallel Sync syncs an Obsidian vault with a Google Drive folder using your
own Google OAuth client — no third-party sync service in between. It is a
fork of [GSync](https://github.com/dg0988/ObsidianGSync) by dg0988, focused on
parallel transfers, a bilingual UI, and one-way protection modes.

### Features

- **Parallel transfers** — up to 3 files upload/download concurrently, with
  progress display and limited retries.
- **Two-way sync** — whole vault, plus optional extra folder pairs.
- **Bilingual UI** — English / 中文, follows Obsidian's language by default
  (Auto / 中文 / English in settings).
- **One-click updates** — check for updates in settings and update in place
  from this repository, with backup and rollback on failure.
- **Sync deletions toggle** (default on) — when on, deleting a file on one
  side moves it to the trash on the other. When off, deletions stay on that
  side only: the other copy is kept and is not restored, and turning it back
  on syncs those deletions on the next sync.
- **One-way protection modes** (default off):
  - *Off (two-way)* — normal two-way sync.
  - *Local wins (upload only)* — Drive changes and deletions never overwrite
    or delete local files.
  - *Cloud wins (download only)* — local changes and deletions are never
    uploaded.
  - Deletions still follow the Sync deletions switch in both modes. Applies
    to notes/files, not settings/plugins sync; view-only folders stay
    view-only.
- **Conflict handling** — if both sides changed, Drive's version is saved as
  a `(conflict …)` copy.
- **Exclude rules**, max file size limit, and optional sync of Obsidian
  settings/themes/community plugins across devices.
- **Your own Google account** — sign in with your own OAuth client; the
  refresh token stays on your device.

### Installation

Manual install (not in the Obsidian community plugin store):

1. Download `main.js` and `manifest.json` from this repository.
2. In your vault, create the folder `.obsidian/plugins/parallel-sync/` and
   put both files in it.
3. Restart Obsidian, then enable **Parallel Sync** under
   Settings → Community plugins.
4. Open the Parallel Sync settings and complete the Google sign-in below.

> ⚠️ **Disable the original GSync plugin first.** Parallel Sync is a fork of
> GSync; running both against the same vault will cause conflicts.

Updates: use **Check for updates** in the plugin settings for one-click
updates, or replace `main.js` / `manifest.json` manually and restart Obsidian.

### Google OAuth setup

Parallel Sync uses **your own** Google OAuth client, so your files only ever
go between your device and your Google Drive.

1. In [Google Cloud Console](https://console.cloud.google.com/), create a
   project and enable the **Google Drive API**.
2. Under **APIs & Services → Credentials**, create an **OAuth client ID**
   of type **Web application**.
3. Add this exact **Authorized redirect URI**:

   ```text
   https://jack1ez.github.io/parallel-sync/callback.html
   ```

4. In the plugin settings, enter the client ID and client secret, then click
   **Sign in with Google** and approve access in your browser.
5. Choose the Drive folder to sync (e.g. `Obsidian/Jackie Note`; created if
   missing).

The callback page ([`callback.html`](callback.html), hosted via GitHub Pages)
only forwards Google's one-time sign-in code to
`obsidian://parallel-sync-auth` on your device. It stores nothing and sends
nothing anywhere else. You can also host your own copy and point the
**Sign-in redirect page** setting at it.

### Usage

- Sync manually from the ribbon icon, the command palette
  (**Parallel Sync: Sync now**), or the settings page.
- Set an auto-sync interval (minutes; `0` = off) and/or sync on startup.
- The status bar shows checking/transfer progress; the last sync report is
  available from the command palette.
- One vault per plugin instance (Obsidian plugins are per-vault). Use folder
  pairs to sync specific vault folders to different Drive folders.

### Known limitations

Honest list of what is **not** implemented yet:

- No save-triggered sync (only manual, interval, and startup sync).
- No move/rename detection — moving a folder is treated as delete + new
  files, so content may be re-transferred.
- No offline queue and no three-way Markdown merge (conflicts keep a
  `(conflict …)` copy instead).
- No immediate pull when returning to the foreground on mobile; iOS syncs
  in the foreground only.
- Shared Drives are not supported.
- First sync compares/hashes existing files and can take a while on large
  vaults.

### Repository layout

| File | Purpose |
| --- | --- |
| `main.js` / `manifest.json` | Plugin release files; also the in-plugin update source |
| `callback.html` | Google sign-in redirect page (GitHub Pages) |
| `LICENSE` | MIT license |

---

## 中文

Parallel Sync 使用你自己的 Google OAuth 用戶端，將 Obsidian 保管庫與
Google Drive 資料夾雙向同步，中間不經過第三方同步服務。它是
[GSync](https://github.com/dg0988/ObsidianGSync)（作者 dg0988）的分支，
重點在並行傳輸、雙語界面和單向保護模式。

### 功能

- **並行傳輸** — 最多 3 個檔案同時上傳/下載，帶進度顯示和有限重試。
- **雙向同步** — 整個保管庫，並可額外配對多個資料夾。
- **雙語界面** — 中文 / English，預設跟隨 Obsidian 界面語言
  （設定中可選 自動 / 中文 / English）。
- **一鍵更新** — 在設定中檢查更新，直接從本倉庫更新，失敗時自動備份回滾。
- **同步刪除開關**（預設開啟）— 開啟時，一側刪除檔案，另一側會移至垃圾桶；
  關閉後，刪除只留在該側，另一側的副本會保留、也不會還原回來，
  重新開啟後這些刪除會在下次同步時同步過去。
- **單向保護模式**（預設關閉）：
  - *關閉（雙向）* — 正常雙向同步。
  - *本地為準（只上傳）* — 雲端的修改和刪除不會覆蓋或刪除本地檔案。
  - *雲端為準（只下載）* — 本地的修改和刪除不會上傳。
  - 兩種模式下，刪除仍依「同步刪除」開關處理。只套用於筆記/檔案，
    不影響設定與外掛同步；僅供檢視的資料夾維持僅供檢視。
- **衝突處理** — 兩側都有變更時，雲端版本會另存為「（衝突 …）」副本。
- **排除規則**、最大檔案大小限制，以及可選的跨裝置同步 Obsidian
  設定/主題/社群外掛。
- **使用自己的 Google 帳戶** — 用自己的 OAuth 用戶端登入，
  刷新令牌只保存在你的裝置上。

### 安裝方法

手動安裝（未上架 Obsidian 社群外掛商店）：

1. 從本倉庫下載 `main.js` 和 `manifest.json`。
2. 在保管庫中建立資料夾 `.obsidian/plugins/parallel-sync/`，
   把兩個檔案放進去。
3. 重啟 Obsidian，在「設定 → 第三方外掛」中啟用 **Parallel Sync**。
4. 打開 Parallel Sync 設定，完成下面的 Google 登入。

> ⚠️ **請先停用原版 GSync 外掛。** Parallel Sync 是 GSync 的分支，
> 兩個外掛同時同步同一個保管庫會互相衝突。

更新：在外掛設定中點「檢查更新」一鍵更新，或手動覆蓋
`main.js` / `manifest.json` 後重啟 Obsidian。

### Google OAuth 設定

Parallel Sync 使用**你自己的** Google OAuth 用戶端，檔案只在你的裝置與
你的 Google Drive 之間傳輸。

1. 在 [Google Cloud Console](https://console.cloud.google.com/) 建立專案，
   啟用 **Google Drive API**。
2. 在「API 和服務 → 憑證」中，建立類型為 **Web 應用程式** 的
   **OAuth 用戶端 ID**。
3. 新增以下「已授權重定向 URI」（必須完全一致）：

   ```text
   https://jack1ez.github.io/parallel-sync/callback.html
   ```

4. 在外掛設定中填入用戶端 ID 和密鑰，點「使用 Google 登入」，
   在瀏覽器中授權。
5. 選擇要同步的 Drive 資料夾（例如 `Obsidian/Jackie Note`，
   不存在時會自動建立）。

回調頁（[`callback.html`](callback.html)，由 GitHub Pages 託管）只把
Google 的一次性登入碼轉發到你裝置上的 `obsidian://parallel-sync-auth`，
不儲存、不外傳任何資料。你也可以自建一份，並在「登入重新導向頁面」
設定中指向它。

### 使用說明

- 可從功能區圖示、命令面板（**Parallel Sync：立即同步**）
  或設定頁手動同步。
- 可設定自動同步間隔（分鐘，`0` = 關閉）和/或啟動時同步。
- 狀態欄顯示檢查/傳輸進度；命令面板可查看上次同步報告。
- 一個保管庫對應一個外掛實例（Obsidian 外掛按保管庫安裝）。
  可用資料夾配對把特定保管庫資料夾同步到不同的 Drive 資料夾。

### 已知限制

以下功能**尚未實現**，如實列出：

- 沒有保存觸發同步（只有手動、定時和啟動時同步）。
- 沒有移動/改名檢測 — 移動資料夾會被視為刪除 + 新檔案，
  內容可能重新傳輸。
- 沒有離線隊列，也沒有 Markdown 三方合併（衝突時保留「（衝突 …）」副本）。
- 移動端切回前台不會立即 pull；iOS 只能在前台同步。
- 不支援共用雲端硬碟（Shared Drives）。
- 首次同步會逐一比較/計算現有檔案的雜湊，大保管庫需要一些時間。

### 倉庫結構

| 檔案 | 用途 |
| --- | --- |
| `main.js` / `manifest.json` | 外掛發布檔案；同時是一鍵更新源 |
| `callback.html` | Google 登入回調頁（GitHub Pages 託管） |
| `LICENSE` | MIT 授權 |

---

## License / 授權

Parallel Sync is a fork of [GSync](https://github.com/dg0988/ObsidianGSync)
by dg0988. Thanks to the original author for the foundation this builds on.

Parallel Sync 是 [GSync](https://github.com/dg0988/ObsidianGSync)
（作者 dg0988）的分支，感謝原作者提供的基礎。

Licensed under the [MIT License](LICENSE). The original copyright notice is
retained in the license file.

本專案以 [MIT 授權](LICENSE) 發布，授權檔案中保留了原作者的版權聲明。
