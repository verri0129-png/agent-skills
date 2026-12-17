[English](./README.md) | **繁體中文**

# Agent Skills

收錄開源的 **Agent Skills**（`SKILL.md`），適用支援 `SKILL.md` 標準或會載入 Markdown 規則與記憶檔（`AGENTS.md`、`CLAUDE.md`、`GEMINI.md`、`MEMORY.md` 等）的 AI 工具與 Agent。

| Skill | 功能 |
|---|---|
| [`prune-my-md`](./skills/prune-my-md/SKILL.md) | 精簡常駐的 AI 指令與記憶檔，清除重複、疊寫與過期內容，同時保護所有硬紅線不遺漏、不弱化。 |

---

## 為什麼需要 `prune-my-md`

規則與記憶檔越寫越長時，AI 常在後面一直補新條文而不是回去改舊的，最後導致規則互相打架、檔案過肥，讓 AI 漏看或忘記真正重要的限制。

`prune-my-md` 用減法幫你維持檔案精簡：
- **消除疊寫與重複**：抓出反覆強調、打補丁或跨檔重複的規則，合併成唯一一份最新版本。
- **硬紅線保護與反向 diff 核對**：允許合併重寫文字，但確保每條紅線的範圍、數值、例外與語氣強度完整保留，並逐條檢查 diff 中所有被刪掉的行。
- **局部紅線置頂**：在不打亂既有章節順序、同步標記區塊或時間序／CLI 管理清單的前提下，把被塞在後段的紅線移回該區最前面，避免重要規則被埋沒。
- **重視位元組與既有上限（不硬湊數字）**：同時量測行數與位元組總量，尊重你或專案原本設定的上限，絕不為了湊數字刪掉有效規則。
- **AI 判斷與時間戳備份**：先解析 `@import` 與 symlink 找出正本，逐條分類（`Keep` 保留／`Merge` 合併／`Move` 搬移／`Remove` 刪除／`Ask` 待確認），先經你確認再寫入，且寫入前一律先備份至 `~/.prune-my-md-backups/<timestamp>/` 不覆蓋。

### 已經有官方診斷跟社群工具，為什麼還要自己寫？
- **各家官方內建功能**（例如 Claude Code 的 `/doctor`／`/memory`、Antigravity 與 Codex 用來壓縮對話的 `/compact`，或 Codex 的 `project_doc_max_bytes` 大小上限）大多只做到提醒過肥、截斷超標內容或壓縮對話紀錄——都不會幫你合併 `AGENTS.md`／`CLAUDE.md`／`GEMINI.md`／`MEMORY.md` 裡打補丁的條文、把塞在後面的紅線拉回前段，也沒有改寫前後逐條核對紅線沒被弱化的關卡。
- **社群上的相關工具與最佳化腳本** 多半偏重拆檔搬家、壓縮對話紀錄，或需要額外安裝外部 CLI／評測腳本——因為沒找到完全符合「零依賴單檔＋硬紅線保護＋局部紅線置頂」的工具，才決定自己動手寫。

## 快速開始

```bash
# 透過 skills CLI 安裝
npx skills add verri0129-png/agent-skills --skill prune-my-md
```

或手動將 `skills/prune-my-md/` 複製到對應工具的技能目錄後手動呼叫：
- **Claude Code：** 放入 `~/.claude/skills/prune-my-md/`（或 `.claude/skills/prune-my-md/`），在對話中輸入 `/prune-my-md`。
- **Codex：** 放入 `~/.agents/skills/prune-my-md/`（或 `.agents/skills/prune-my-md/`），在對話中輸入 `$prune-my-md`。
- **OpenCode：** 放入 `.agents/skills/prune-my-md/`（或 `~/.agents/skills/prune-my-md/`），在對話中輸入 `@prune-my-md`。
- **Qwen Code：** 放入 `.qwen/skills/prune-my-md/`（或 `~/.qwen/skills/prune-my-md/`），在對話中輸入 `/prune-my-md`。
- **Antigravity / Gemini CLI：** 放入 `.agents/skills/prune-my-md/`，在對話中說要執行 `prune-my-md`。

- **已實測**：Claude Code、Antigravity / Gemini CLI、Codex、OpenCode、Qwen Code。

### 整理範例（Before / After）

```markdown
<!-- Before（整理前：重複規則、過期暫時指令、硬紅線被埋在最末行） -->
- 縮排用空白，不要用 Tab。
- 提交前一定要跑測試。
- 補充：TS 檔縮排一律改用 2 個空白。
- 暫時規則：週五部署先跳過 lint 檢查。
- 嚴禁對 main 強制推送（force-push）或刪除正式環境資料。

<!-- After（整理後：紅線置頂、重複合併、過期暫時規則移除） -->
- 嚴禁對 main 強制推送（force-push）或刪除正式環境資料。
- 縮排用空白，不要用 Tab；TS 檔用 2 個空白。
- 提交前一定要跑測試。
```

## 歡迎 Fork 與交流，一起讓它更好

每個人都能依自己的環境自由 Fork 與微調；如果你有更好的做法或想法，也歡迎隨時開 Issue 或發 PR 一起交流改進。

## 授權

[MIT](./LICENSE)
