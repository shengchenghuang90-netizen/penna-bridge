# Penna Bridge

把你電腦裡已購買／已登入的 **Codex**、**Claude Code** 或 **Antigravity CLI**，直接變成 iPad／iPhone 版 **Penna** 的 AI 供應商，並提供：

- **自動掃描本機 CLI**：開起來就自動偵測 `codex`、`claude`、`agy` 狀態與一鍵登入。
- **OpenAI 相容 `/v1` 代理＋QR Code 配對**：在 Penna App 掃一下即可連線。
- **防休眠撐住電腦**：服務開啟期間自動防止 macOS / Windows 休眠。
- **遠端對話紀錄＋專案長期記憶（`AGENT.md`）**：以筆記資料夾為專案單位，記住你下達的長期要求，換筆記也不用重講。
- **電腦唯讀看筆記**：同 Apple ID（支援 macOS iCloud 與 Windows iCloud 雲碟）在電腦檢視筆記。

## 直接下載（點擊即下載，不需操作 GitHub）

- **macOS (Apple Silicon)**：[點此直接下載 Penna-Bridge-macOS.dmg](https://github.com/shengchenghuang90-netizen/penna-bridge/releases/latest/download/Penna-Bridge-macOS.dmg)
- **Windows (x64)**：[點此直接下載 Penna-Bridge-Windows.zip](https://github.com/shengchenghuang90-netizen/penna-bridge/releases/latest/download/Penna-Bridge-Windows.zip)（解壓縮後雙擊 `Penna Bridge.exe` 即可使用）

> 本倉庫僅提供預編譯安裝檔與使用說明，不公開原始碼。

## 3 步驟開始使用（外出也免裝其他軟體）

1. 在電腦開啟 **Penna Bridge**，確認 Codex / Claude / Antigravity 其中一個已登入並勾選啟用。
2. 點一下 **「產生 QR Code」**（軟體會自動建立加密的遠端 HTTPS 連線，平板完全不需要裝 VPN）。
3. 在 iPad / iPhone 開啟 **Penna → 設定 → AI → 使用已購買的 AI**，掃描 QR Code 即自動完成配對！

> 安全把關：外出連線僅開放 `/v1`（強制驗證隨機 API 金鑰），管理介面與筆記檢視器永遠只限本機電腦存取。使用期間請保持電腦開機、不要睡眠。
