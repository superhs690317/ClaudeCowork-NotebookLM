# NotebookLM MCP 連接 Claude Code 安裝紀錄

**日期：** 2026-04-14  
**作業系統：** Windows 11 Home (Build 26200)  
**Claude Code 版本：** 2.1.92  
**帳號：** superhs690317@gmail.com  

---

## 概述

本紀錄記載將 `notebooklm-mcp-cli` 整合至 Claude Code 桌面版（Windows）的完整過程，包含每個步驟的執行結果與遭遇的問題及解法。

---

## 步驟零：環境檢查

### 執行結果

| 項目 | 結果 |
|------|------|
| 作業系統 | Windows 11 Home 10.0.26200 ✅ |
| Git | v2.53.0.windows.2 ✅ |
| uv | 未安裝 ❌（需要安裝） |
| Claude Code | 桌面版（無 CLI） |
| 網路連線 | 正常，google.com 可達 ✅ |

---

## 步驟一：安裝 uv 與 notebooklm-mcp-cli

### 安裝 uv

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**結果：** uv 0.11.6 安裝至 `C:\Users\super\.local\bin\`

安裝後需加入 PATH：
```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 安裝 notebooklm-mcp-cli

```bash
uv tool install notebooklm-mcp-cli
```

**結果：** notebooklm-mcp-cli v0.5.22 安裝成功，含 74 個依賴套件  
**執行檔位置：**
- `C:\Users\super\.local\bin\nlm.EXE`
- `C:\Users\super\.local\bin\notebooklm-mcp.EXE`

---

## 步驟二：登入 Google 帳號

```bash
nlm login
```

### 問題：UnicodeEncodeError

**錯誤訊息：**
```
UnicodeEncodeError: 'cp950' codec can't encode character '\u2713' in position 0: 
illegal multibyte sequence
```

**原因：** Windows 繁中系統使用 cp950 碼頁，`rich` 套件嘗試輸出 ✓（U+2713）符號時失敗。

**解法：** 此為純顯示問題，**登入實際已成功完成**。執行 `nlm doctor` 確認：

```
Authentication
  Default profile: default
  Cookies: present (43 cookies)
  CSRF token: yes
  Account: superhs690317@gmail.com
```

---

## 步驟三：設定 MCP 連接

### 初次嘗試：nlm setup add claude-code

```bash
nlm setup add claude-code
```

**問題：** `Warning: 'claude' command not found in PATH`

原因：Claude Code 桌面版沒有 `claude` CLI 指令，`nlm` 無法自動偵測。

工具提示手動設定路徑：`~/.claude/settings.json`

### 嘗試一：寫入 ~/.claude/settings.json（無效）

```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "C:\\Users\\super\\.local\\bin\\notebooklm-mcp.EXE"
    }
  }
}
```

**問題：** 重啟後 MCP 仍顯示「still connecting」，工具未出現。

### 嘗試二：改用 uvx 方式（無效）

```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "C:\\Users\\super\\.local\\bin\\uvx.EXE",
      "args": ["notebooklm-mcp"]
    }
  }
}
```

**問題：** uvx 啟動時需要額外時間建立環境，導致連接逾時。

### 嘗試三：同時加入 .mcp.json（無效）

在專案根目錄 `.mcp.json` 加入相同設定，配合 `~/.claude/settings.json` 雙重設定。

**問題：** 重啟後 MCP 清單仍未顯示 `notebooklm-mcp`。

### 診斷：確認 MCP 伺服器本身正常

```bash
notebooklm-mcp --debug
```

**輸出：**
```
INFO     Starting MCP server 'notebooklm' with transport 'stdio'
```

確認伺服器程式本身運作正常，問題在於 Claude Code 桌面版讀取的**設定檔位置不同**。

### 關鍵發現：正確設定檔

透過 Settings → Developer → Local MCP servers 的截圖確認，桌面版 MCP 設定檔為：

```
C:\Users\super\AppData\Roaming\Claude\claude_desktop_config.json
```

而非 `~/.claude/settings.json`。

### 最終解法：寫入 claude_desktop_config.json

```json
{
  "preferences": { ... },
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "C:\\Users\\super\\.local\\bin\\notebooklm-mcp.EXE",
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "PYTHONLEGACYWINDOWSSTDIO": "0"
      }
    }
  }
}
```

加入 `PYTHONIOENCODING=utf-8` 環境變數，預防 cp950 編碼問題影響 MCP 伺服器。

**重啟後結果：** `notebooklm-mcp` 出現於 MCP 清單，連接成功。

---

## 步驟四：建立本地資料夾

```bash
mkdir -p ~/Documents/NotebookLM/{slides,infographics,audio,video,docs,sheets,mindmaps,quizzes}
```

**位置：** `C:\Users\super\Documents\NotebookLM\`

| 資料夾 | 用途 |
|--------|------|
| slides/ | 簡報 |
| infographics/ | 資訊圖表 |
| audio/ | 音訊（Podcast） |
| video/ | 影片 |
| docs/ | 文件 |
| sheets/ | 試算表 |
| mindmaps/ | 心智圖 |
| quizzes/ | 測驗 |

---

## 步驟五：驗證連接

重啟 Claude Code 後，透過以下工具確認連接成功：

```
mcp__notebooklm-mcp__server_info  → version: 0.5.22, update_available: false
mcp__notebooklm-mcp__notebook_list → 5 個筆記本讀取成功
```

**讀取到的筆記本：**
1. Taoyuan District Zhongping Land Readjustment Project Supervision Plan
2. Daxi Puding Green Corridor Phase II Inspection and Review
3. 桃園大溪埔頂綠廊道二期工程施工簡報
4. （無標題）
5. Methods for Buying and Selling Used Goods

---

## 最終設定檔彙整

### 主設定（必要）

**檔案：** `C:\Users\super\AppData\Roaming\Claude\claude_desktop_config.json`

```json
{
  "preferences": {
    "localAgentModeTrustedFolders": ["C:\\Users\\super\\Documents"],
    "allowAllBrowserActions": true,
    "coworkScheduledTasksEnabled": true,
    "ccdScheduledTasksEnabled": true,
    "sidebarMode": "code",
    "bypassPermissionsModeEnabled": true,
    "coworkWebSearchEnabled": true,
    "keepAwakeEnabled": true,
    "coworkOnboardingResumeStep": null
  },
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "C:\\Users\\super\\.local\\bin\\notebooklm-mcp.EXE",
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "PYTHONLEGACYWINDOWSSTDIO": "0"
      }
    }
  }
}
```

### 備用設定（可選）

**檔案：** `C:\Users\super\.claude\settings.json`

```json
{
  "mcpServers": {
    "notebooklm-mcp": {
      "command": "C:\\Users\\super\\.local\\bin\\notebooklm-mcp.EXE",
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "PYTHONLEGACYWINDOWSSTDIO": "0"
      }
    }
  }
}
```

**檔案：** `<專案根目錄>\.mcp.json`（同上格式）

---

## 問題總覽

| # | 問題 | 原因 | 解法 |
|---|------|------|------|
| 1 | `nlm login` 出現 UnicodeEncodeError | Windows cp950 碼頁不支援 ✓ 符號 | 僅顯示問題，登入已成功，用 `nlm doctor` 確認 |
| 2 | `nlm setup add claude-code` 失敗 | 桌面版無 `claude` CLI | 手動寫入設定檔 |
| 3 | MCP 顯示「still connecting」 | `~/.claude/settings.json` 非桌面版讀取路徑 | 改寫 `claude_desktop_config.json` |
| 4 | uvx 方式連接逾時 | uvx 啟動需額外時間 | 改用直接路徑 `notebooklm-mcp.EXE` |

---

## 可用的 MCP 工具清單（共 38 個）

連接成功後，Claude Code 內可使用以下 NotebookLM 工具：

**筆記本管理**
- `notebook_list` / `notebook_create` / `notebook_delete` / `notebook_rename`
- `notebook_get` / `notebook_describe` / `notebook_share_*`

**資料來源**
- `source_add` / `source_delete` / `source_describe` / `source_get_content`
- `source_rename` / `source_list_drive` / `source_sync_drive`

**查詢與研究**
- `notebook_query` / `notebook_query_start` / `notebook_query_status`
- `cross_notebook_query` / `research_import` / `research_start` / `research_status`

**內容產生**
- `studio_create` / `studio_delete` / `studio_revise` / `studio_status`
- `note` / `tag` / `export_artifact` / `download_artifact`

**其他**
- `batch` / `pipeline` / `chat_configure` / `server_info`
- `refresh_auth` / `save_auth_tokens`
