<div align="right"><strong>🇨🇳中文</strong>  | <strong><a href="./README.md">🇬🇧English</a></strong></div>

# 🔄 Parallel Sync — Obsidian 的 Google Drive 同步外掛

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

## 📑 簡介

> **Parallel Sync 是一款 Obsidian 保管庫與 Google Drive 雙向同步外掛，支援並行傳輸。**
> 它使用你自己的 Google OAuth 用戶端，檔案只在你的裝置與你的 Google Drive 之間傳輸，中間不經過第三方同步服務。

**💡 特點：** 最多 **3 個檔案同時上傳/下載**，帶進度顯示和有限重試 · **雙語界面**（中文 / English，預設跟隨 Obsidian 界面語言）· **一鍵更新**，直接從本倉庫更新，失敗自動備份回滾 · **同步刪除開關** · **單向保護模式**（本地為準 / 雲端為準）· 衝突副本、排除規則、最大檔案大小限制、可選的跨裝置設定/主題/外掛同步。

**🔋 分支自：** [GSync](https://github.com/dg0988/ObsidianGSync)（作者 dg0988，MIT 授權）。感謝原作者提供的基礎。

## 🚀 如何安裝

手動安裝（尚未上架 Obsidian 社群外掛商店）：

### 1. 下載

從本倉庫下載 `main.js` 和 `manifest.json`。

### 2. 放進保管庫

在保管庫中建立資料夾 `.obsidian/plugins/parallel-sync/`，把兩個檔案放進去：

```text
<你的保管庫>/.obsidian/plugins/parallel-sync/
├── main.js
└── manifest.json
```

### 3. 啟用外掛

重啟 Obsidian，在「設定 → 第三方外掛」中啟用 **Parallel Sync**。

> ⚠️ **請先停用原版 GSync 外掛。** Parallel Sync 是 GSync 的分支，兩個外掛同時同步同一個保管庫會互相衝突。

### 4. 使用 Google 登入

Parallel Sync 使用**你自己的** Google OAuth 用戶端：

1. 在 [Google Cloud Console](https://console.cloud.google.com/) 建立專案，啟用 **Google Drive API**。
2. 在「API 和服務 → 憑證」中，建立類型為 **Web 應用程式** 的 **OAuth 用戶端 ID**。
3. 新增以下「已授權重定向 URI」（必須完全一致）：

   ```text
   https://jack1ez.github.io/parallel-sync/callback.html
   ```

4. 在外掛設定中填入用戶端 ID 和密鑰，點「使用 Google 登入」，在瀏覽器中授權。
5. 選擇要同步的 Drive 資料夾（例如 `Obsidian/Jackie Note`，不存在時會自動建立）。

回調頁（[`callback.html`](callback.html)，由 GitHub Pages 託管）只把 Google 的一次性登入碼轉發到你裝置上的 `obsidian://parallel-sync-auth`，不儲存、不外傳任何資料。你也可以自建一份，並在「登入重新導向頁面」設定中指向它。

**更新：** 在外掛設定中點「檢查更新」一鍵更新，或手動覆蓋 `main.js` / `manifest.json` 後重啟 Obsidian。

## 🕹 如何使用

| 功能 | 說明 |
| --- | --- |
| **🔄 立即同步** | 功能區圖示、命令面板（**Parallel Sync：立即同步**）或設定頁 |
| **⏰ 自動同步** | 設定間隔分鐘數（`0` = 關閉），和/或啟動時同步 |
| **📊 進度** | 狀態欄顯示檢查/傳輸進度；命令面板可查看上次同步報告 |
| **📂 資料夾配對** | 把特定保管庫資料夾同步到不同的 Drive 資料夾（整個保管庫之外） |
| **🌐 語言** | 設定中選 自動 / 中文 / English；自動跟隨 Obsidian 界面語言 |

一個保管庫對應一個外掛實例（Obsidian 外掛按保管庫安裝）。

## 🧰 更多功能

**除了基本雙向同步，Parallel Sync 還提供幾個保護開關：**

<details><summary>1. 🗑 同步刪除開關（預設開啟）</summary><br>
<p>

- **開啟：** 一側刪除檔案，另一側會移至垃圾桶（Drive 垃圾桶 / Obsidian 垃圾桶）。
- **關閉：** 刪除只留在該側，另一側的副本會保留、也不會還原回來；重新開啟後，這些刪除會在下次同步時同步過去。

</p>
</details>
<details><summary>2. 🛡 單向保護模式（預設關閉）</summary><br>
<p>

| 模式 | 效果 |
| --- | --- |
| **關閉（雙向）** | 正常雙向同步 |
| **本地為準（只上傳）** | 雲端的修改和刪除不會覆蓋或刪除本地檔案 |
| **雲端為準（只下載）** | 本地的修改和刪除不會上傳 |

兩種模式下，刪除仍依「同步刪除」開關處理。只套用於筆記/檔案，不影響設定與外掛同步；僅供檢視的資料夾維持僅供檢視。

</p>
</details>
<details><summary>3. ⚔️ 衝突處理</summary><br>
<p>

兩側都有變更時，雲端版本會另存為「（衝突 …）」副本，不會悄悄丟失內容。

</p>
</details>
<details><summary>4. ⚙️ 設定與外掛同步</summary><br>
<p>

可選地讓每台裝置的 Obsidian 設定、主題和社群外掛保持一致，使用整個保管庫雲端資料夾內的設定資料夾。Parallel Sync 自身的設定和每台裝置的視窗版面永遠不會同步。變更抵達後請重新啟動 Obsidian。

</p>
</details>

## ❓ 常見問題

<details>
	<summary>1. 為什麼要用自己的 Google OAuth 用戶端❓</summary>
	<p>這樣檔案只在你的裝置與你的 Google Drive 之間傳輸，刷新令牌只保存在你的裝置上，沒有第三方伺服器能看到你的筆記。</p>
</details>
<details><summary>2. 能和 GSync 同時用嗎❓</summary><br>
<p>不能。Parallel Sync 是 GSync 的分支，啟用前請先停用原版 GSync，否則兩個外掛會搶同一個保管庫的檔案。</p>
</details>
<details><summary>3. 哪些功能還沒實現❓</summary><br>
<p>

如實列出：

- 沒有保存觸發同步（只有手動、定時和啟動時同步）。
- 沒有移動/改名檢測 — 移動資料夾會被視為刪除 + 新檔案，內容可能重新傳輸。
- 沒有離線隊列，也沒有 Markdown 三方合併（衝突時保留「（衝突 …）」副本）。
- 移動端切回前台不會立即 pull；iOS 只能在前台同步。
- 不支援共用雲端硬碟（Shared Drives）。
- 首次同步會逐一比較/計算現有檔案的雜湊，大保管庫需要一些時間。

</p>
</details>
<details><summary>4. 發布檔案在哪裡❓</summary><br>
<p>

| 檔案 | 用途 |
| --- | --- |
| `main.js` / `manifest.json` | 外掛發布檔案；同時是一鍵更新源 |
| `callback.html` | Google 登入回調頁（GitHub Pages 託管） |
| `LICENSE` | MIT 授權 |

</p>
</details>

## ❤️ 支持

如果 Parallel Sync 對你有幫助，歡迎給本倉庫點一個 ⭐。

## ✨ 致謝

分支自 [GSync](https://github.com/dg0988/ObsidianGSync)（作者 **dg0988**）。感謝原作者提供的基礎。

## 📄 授權

本專案以 [MIT 授權](LICENSE) 發布，授權檔案中保留了原作者的版權聲明。
