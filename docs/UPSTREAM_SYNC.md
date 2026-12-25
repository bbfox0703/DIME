# 上游比對紀錄 (jrywu/DIME)

這份文件記錄本 fork 併入了哪些上游 commit、哪些沒有併入、原因是什麼。下次比對時先看這裡。

- **已比對到：** `af2526b`（2026-12-21）
- **最近一次比對：** 2026-12-25，分支 `merge-upstream-202612`
- **推送規則：** 只推 `origin`（bbfox0703/DIME），一律不推 `upstream`

## 下次比對的步驟

1. 取得上游更新，並列出還沒看過的 commit：

   ```powershell
   git fetch upstream
   git log --oneline --no-merges af2526b..upstream/master
   ```

2. 挑選要併入的 commit，用 `git cherry-pick` 逐一處理。commit 訊息保留上游的 commit 編號。
3. 確認「一定要保留的 fork 行為」都還在。
4. 跑測試。測試會改寫 `%APPDATA%\DIME`，先備份，跑完再還原。
5. 更新這份文件：改「已比對到」，並補上新的 commit。

上游的字根表放在 `installer/`，本 fork 放在 `Tables/`，所以字根表要手動複製。

## 一定要保留的 fork 行為

| 行為 | 位置 |
|---|---|
| 聯想詞直接按 `1234567890` 選字，不用 Shift | `SetupCompositionProcesseorEngine.cpp` 的 `SetupCandidateListRange`；由測試 `Fork_PhraseSelection_UsesDigitWithoutShift` 保護 |
| 沒有 Shift 英文模式 | 不得出現 `_isShiftedEnglish`、`ShiftEnglishDigitMode` 等程式碼 |
| 聯想詞顯示時有一個暫時的 composition，用來定位視窗 | `CandidateHandler.cpp`、`UIPresenter.cpp` |
| 多螢幕 DPI 定位 | `CDpiAwarenessScope`、`TextExtRectToPhysical`、`_MoveCandidateTo` |
| 行列 30 候選窗還沒建立時，選字鍵不會遺失 | `KeyEventSink.cpp` 的 `_IsKeyEaten` |
| UI-less 模式註冊，以及 `OnActivated` 傳入 profile GUID | `Register.cpp`、`ActiveLanguageProfileNotifySink.cpp` |
| 版本號加上 `custom` | `BuildInfo.cmd` |

## 已併入

### 2026-12 這次

| 上游 commit | 內容 | 本 fork commit | 差異 |
|---|---|---|---|
| `a95ab68` (#138)、`160ff31` (#149) | 行列 30 字根表 v2026-1.11、詞庫 20260528 | `69354d5` | 只取字根表，沒有取 `160ff31` 的 CI 部分 |
| `7d26d64` (#152) | 修正萬用字元候選字的長度計算 | `f800761` | 無 |
| `6808c97` (#142) | 聯想詞清單的 Esc 不再傳給應用程式 | `f665cb0` | 去掉 Shift 英文的部分 |
| `da1be3c` (#142)，部分 | Backspace、Delete、Insert 交給應用程式 | `f665cb0` | 只取這三個鍵，其餘見下方 |
| `d7053ff`（含 `e5fbff4`） | 修正 `GetCurrentPage` 閃退；遊戲沒有正常文字輸入環境時仍可輸入 | `ab8a106` | 配合 fork 的聯想詞定位調整。閃退說明見 [SDL_UILESS_CRASH.md](SDL_UILESS_CRASH.md) |
| `32c7a58` (#156) | 改用目前焦點所在的輸入環境 | `58bb687` | 無 |
| `fcdab2a` (#141) | 避免 Java 誤認 DIME 的陰影視窗 | `dddeded` | 無 |
| `c9a2f75` (#148) | 修正重複清理與 COM 參考的保留 | `410c5dc` | 保留 fork 的 `_StartLayout(context, cookie, range)`；去掉 #140、#158 的測試 |
| `af713c6` (#148) | 選字鍵為空時的翻頁保護、延遲回呼的保護 | `c0624f8` | 去掉 #140、#158 的測試 |

### 之前已併入

| 上游 commit | 內容 | 本 fork commit |
|---|---|---|
| 到 v1.3.610 為止 | 整批合併 | `bbe2dfb`、`d2faf84` |
| `561d0a2` (#125 #127) | 聯想詞、反查重新載入、提示位置 | `0145179` |
| `fda1775` (#127) | 反查與特別碼提示並列 | `fe7104b` |
| `37e4645` | 設定視窗捲動時隱藏子控制項 | `8355527` |
| `8dbe28c` (#127 #130) | Firefox 提示位置、大型自建字根表匯入 | `1f1ce59` |
| `5682420` (#130) | 匯入驗證與測試 | `3acab75` |
| `7293dca` (#127) | Firefox 網址列提示位置 | `90c2dfd` |
| `ea9feea` (#127) | Firefox 提示的水平位置 | `d0fbbcb` |
| `a75b180`、`43740d9` (#126) | 數字鍵盤閃退 | `bc70f48`（`a75b180` 的保護也在程式碼中） |
| `1bb70b6` | 測試修正 | `623f1f4` |
| `c10cf13` (#127) | 提示的垂直位置與順序 | `2f4b25b` |
| `440f153` (#132) | 行列詞組鍵 `'` 被吃掉 | `071eb09` |
| `fc574d1`、`a595243` (#135) | 候選窗保持在 Firefox 自動完成視窗上方 | `72a5115`、`b49ac5f` |

## 沒有併入

### 與 fork 行為衝突，不要併入

| 上游 commit | 內容 | 原因 |
|---|---|---|
| `312c1a0`、`50edea4`、`2ad8648`、`3fae273` (#134) | Shift 英文模式的修正與設定 | 本 fork 沒有 Shift 英文模式 |
| `a253b90` (#136) | 聯想詞要按 Shift＋數字鍵盤選字 | 與「不用 Shift 選字」相反 |
| `9295787` (#146) | Shift 英文模式的標點輸出設定 | 屬於 Shift 英文模式的設定（`ShiftEnglishPunctuationMode`），本 fork 沒有該模式 |
| `da1be3c` (#142) 其餘部分 | 一般按鍵直接關閉聯想詞並正常輸入 | 改成 Shift＋數字選字；方向鍵也會無法瀏覽聯想詞 |
| `351654e` (#160) | 應用程式處理按鍵時關閉聯想詞清單 | 假設顯示聯想詞時沒有 composition，本 fork 有 |

### 有用但風險較高，可以另外評估

| 上游 commit | 內容 | 原因 |
|---|---|---|
| `e01536e`、`b048914` (#140) | Excel 第一個按鍵的候選窗位置、模式提示位置 | 改寫定位時機，會動到 fork 的多螢幕 DPI 程式碼，需要用 Excel 實測 |
| `8c9ffea`（合併 `fa7677d`，#158） | 滾輪捲動文件時取消輸入、在候選窗內捲動 | 同上，需要實測 |

### 大型新功能，需要時再評估

| 上游 commit | 內容 | 備註 |
|---|---|---|
| `4e16462`、`23df498`、`7a90cb9`、`f84aeda` | 智慧選字、注音標點 | 改動很大，後三個依賴第一個 |
| `3a40d54` | 行列 30 快捷鍵、智慧選字視窗跟隨游標 | 與行列 30 使用者有關，但依賴智慧選字 |
| `d7eeb3d` (#128 #129)、`d752cb8` (#129) | 四碼行列 Big5、候選字預選 | 要一起評估 |
| `dfdc07a` | 預設使用可展開的橫式候選窗 | 會改變預設外觀 |
| `7874b59` | 注音共用一份索引字根表 | 上游用新的 `bpmf-ext.cin` 取代 `phone.cin` |
| `9d83381` | 大易三碼簡碼 | |
| `39d5264` | 注音 profile 改名為「DIME注音」 | 會改變安裝後的顯示名稱 |

### 與本 fork 無關

- **CI 與建置：** `6524740`、`8fb92c1`、`47fe1a8`、`2348880`、`5447686`、`f2fe038`。
- **上游遊戲模式的附加工具與紀錄：** `9406152`、`5a9a85f`、`657180f`、`18ee3ca`、`be8905e`、`f5476de`、`ea75039`、`76ab45a`、`e846e8f`。閃退修正本身已從 `d7053ff` 併入。
- **README、文件與發行說明：** `17863d4`、`a19bc96`、`8b427ab`、`2fce982`、`f9553ed`、`11db4ef`。
- **自動產生的安裝檔與檢查碼：** 訊息結尾有 `[bot]` 的 commit。

## 驗證狀態（2026-12-25）

- Debug x64 測試 649 項全部通過。
- Release 可以建置：x64、Win32、ARM64EC 的 `DIME.dll` 和 `DIMESettings.exe`。
- 已在 Windows 11 x64 上由 1.3.714 升級到 1.3.726，沒有重新開機。
- 使用者實測 1.3.726：Europa Universalis IV 輸入字根不再閃退，行列 30 的聯想詞可以直接按數字選字。
- 還沒實測：遊戲中選字時按 Backspace（只有自動測試 `Fork_GameModeBackspace_*`）、其他 SDL2 遊戲、Java 程式。
