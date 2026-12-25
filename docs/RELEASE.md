# 發行新版本

發行由 GitHub Actions 的 **New Release** 處理（[new_release.yml](../.github/workflows/new_release.yml)）。它不會自動執行，也不會把任何 commit 推回 repo。

## 步驟

1. 把要發行的內容合併進 `master` 並推送。
2. 到 GitHub 的 **Actions → New Release → Run workflow**，選擇模式：

| 模式 | 結果 | 可用的分支 |
|---|---|---|
| `build-only`（預設） | 測試並產生安裝檔，放在該次執行的 artifact，保留 14 天 | 任何分支 |
| `draft` | 同上，再建立草稿版本，可以先修改說明再公開 | `master` |
| `publish` | 同上，直接公開並設為最新版本 | `master` |

也可以用指令執行：

```powershell
gh workflow run new_release.yml --repo bbfox0703/DIME --ref master -f mode=draft
```

## 流程

1. **Check：** 用 commit 數算出版本號，例如 `v1.3.730-custom`。該版本已經發行過就停止。
2. **Test：** 建置 Debug x64，跑完整測試。
3. **Build：** 用 `build-and-deploy.ps1` 建置所有平台與安裝檔，再實際安裝、檢查版本和字根表、移除一次。
4. **Release：** 前面都通過才會執行。建立 tag、上傳安裝檔，並產生說明（自上一版以來的 commit 與 SHA-256）。

版本號來自 commit 數，同一個 commit 只能發行一次。要重新發行，先刪除舊的版本和 tag，或加一個新的 commit。

安裝檔沒有數位簽章，Windows SmartScreen 可能會顯示警告。
