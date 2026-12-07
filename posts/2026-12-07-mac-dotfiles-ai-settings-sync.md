---
date: 2026-12-07
title: 多 AI Agent 跨電腦同步：用 dotfiles 讓 Codex、Claude Code 共用規則與設定
category: 技術
tags: [macOS, AI, Codex, Claude Code, 工作流]
description: 同時用 Codex 和 Claude Code、又有好幾台 Mac 時，怎麼讓兩個 agent 共用同一份規則，並讓每台電腦的設定保持一致？用 Git 與 GNU Stow 同步規則、設定檔、敏感檔權限、skills 與 MCP，同時保留每台專用的設定。
meta:
  - property: og:image
    content: /2026-12-07-mac-dotfiles-ai-settings-sync/cover.jpg
---

::: info TL;DR

- **多個 agent**：規則只寫一份 `AGENTS.md`，Claude 的 `CLAUDE.md` 用 `@` 匯入；兩邊設定檔格式不同，但都用「共用檔＋本機檔＋合併腳本」處理；擋住 `.env` 的規則兩邊各寫一份
- **多台電腦**：規則檔用 Stow 連結，repo 裡的就是正本；設定檔留在本機，由腳本把共用檔合併進去，這台專用的設定直接寫在本機檔
- **不同步的**：登入憑證、`~/.claude.json`、對話紀錄和快取，每台各自登入
- 想直接做一套：把下面的提示詞貼給 Codex 或 Claude Code，或參考後面的[精簡版腳本](#自己做一套-精簡版腳本)

```text
幫我在 ~/.dotfiles 建立一套 dotfiles，讓 Codex 和 Claude Code 共用同一份規則，並在多台 Mac 間同步設定：

1. 結構：codex/.codex/、claude/.claude/ 兩個 GNU Stow 套件，加上 scripts/
2. 用 stow --no-folding 連結：~/.codex/AGENTS.md、~/.claude/CLAUDE.md；CLAUDE.md 用 @~/.codex/AGENTS.md 匯入同一份規則
3. ~/.codex/config.toml 和 ~/.claude/settings.json 不連結，留在本機。共用的值分別放 codex/.codex/config.shared.toml、claude/.claude/settings.shared.json，由腳本合併：
   - Claude：一般欄位以共用檔為準，物件逐層合併，陣列保留本機項目再補上共用項目，型別不同就停下來
   - Codex：只合併白名單內的欄位；檔案權限只允許共用檔加 deny，不允許 read 或 write
4. 兩個 agent 都擋住讀取 **/.env、**/.env.*、**/secrets/**（Codex 用權限 profile，Claude 用 permissions.deny）
5. 這台專用的設定放本機的 config.toml 和 settings.json，不進 Git
6. 不要放進 repo：auth.json、~/.claude.json、token、OAuth 憑證、對話紀錄、快取
7. 從我目前的設定整理出要共用的內容，先列給我確認；不要整個搬 ~/.codex 或 ~/.claude
8. 腳本要有 --dry-run；替換或寫入既有檔案前先備份。做完先跑 dry-run 給我看，等我確認才套用，也不要幫我 commit 或 push

參考：https://kakahikari.me/posts/2026-12-07-mac-dotfiles-ai-settings-sync.html
```

agent 改完之後，第二台 Mac 只要 `git clone` 到 `~/.dotfiles`，再跑 `bash scripts/sync.sh --dry-run`，確認沒問題後換成 `--apply`

:::

![Cover](/2026-12-07-mac-dotfiles-ai-settings-sync/cover.jpg)

上一篇[用 Git + GNU Stow 管理 dotfiles：快速重建開發環境](./2026-02-24-manage-dotfiles-on-macos.md)，介紹了 dotfiles 與 Stow 的基本用法，這篇接著處理多個 AI agent 的設定

同時用 Codex 和 Claude Code，又有好幾台 Mac 時，回覆語言、工作規則、模型偏好、skills、MCP，以及 agent 能做什麼、不能做什麼的權限，會往兩個方向走散：

- **不同 agent 之間**：兩邊的設定檔格式不同，同一條規則（例如回覆語言、不准讀 `.env`）要各寫一份，很容易改了一邊忘了另一邊
- **不同電腦之間**：在 Mac A 調好的設定，Mac B 不會自己跟上；每台各改各的，久了同一件事在不同電腦上，agent 的做法就不一樣

這篇要一次處理這兩件事：規則只寫一份，兩個 agent 都讀得到；設定在每台 Mac 保持一致，同時保留每台自己的差異。動手之前，要先想清楚：哪些設定該跟著人走，哪些只該留在那台電腦？

做法是先看官方本身能幫你同步什麼，剩下的再用 `.dotfiles` repo 補上：Git 負責傳設定，GNU Stow 在每台 Mac 建連結；AI agent 的設定則看檔案的性質，有的直接連結，有的用腳本合併。`.zshrc` 這類一般設定檔怎麼用 Stow 管理，見上一篇

## 官方能幫你同步哪些設定？

**全域設定只代表這台電腦的每個專案都會套用，不代表它會自己跑到另一台電腦。** 官方文件裡沒有提到 Codex 或 Claude Code 能把整套個人設定在兩台 Mac 之間雙向同步，也沒有建議用 Git＋Stow

### Codex：設定檔有固定位置，但要自己搬到另一台

Codex 的全域設定放在 `~/.codex/config.toml`，個人通用的工作規則放在 `~/.codex/AGENTS.md`。每台 Mac 都知道要去哪裡找設定，但文件沒有說登入帳號後，這兩個檔案會自動同步到其他電腦

所以在 Mac A 改了這兩個檔案，Mac B 不會跟著更新，要另外把檔案傳過去、放到位。這篇用 Git 存共用的版本，再用 Stow 或合併腳本套用到每台電腦

### Claude Code：帳號裡的 skills 和插件會同步，其他設定還是留在本機

Claude Code 的使用者設定是 `~/.claude/settings.json`，這台電腦的所有專案都會套用；個人工作規則則寫在 `~/.claude/CLAUDE.md`

官方真正會幫你跨電腦同步的，是**在 claude.ai 帳號裡啟用的 skills 和插件**。步驟是：

1. 在 claude.ai 帳號裡啟用要共用的 skills／插件
2. 兩台 Mac 的 Claude Code 終端機介面都登入同一個 claude.ai 帳號
3. 開啟 Claude Code，它會下載帳號裡啟用的內容；終端機要同步 skills，需要 v2.1.273 以上
4. 到另一台 Mac 確認有載入；帳號插件在 `/plugin` 或 `claude plugin list` 裡會顯示成 `<name>@synced`

這是單向的：從帳號下載到各台電腦。直接改本機下載下來的檔案，不會傳回帳號；自己放在 `~/.claude/skills/` 的檔案、從本機 marketplace 裝的插件，也不會因此加進帳號。另外，要用 `/login` 登入 claude.ai 帳號才會同步，用 API key 等其他方式登入的不行

### 一張表看懂誰負責同步

| 想讓每台 Mac 都一樣的東西   | 官方放在哪、怎麼同步                          | 這篇怎麼做                               |
| --------------------------- | --------------------------------------------- | ---------------------------------------- |
| Codex 個人設定              | `~/.codex/config.toml`                        | 共用的值放 Git，每台用腳本合併進本機檔   |
| Codex 個人規則              | `~/.codex/AGENTS.md`                          | 放 Git，用 Stow 連到每台                 |
| Claude Code 個人設定        | `~/.claude/settings.json`                     | 共用的值放 Git，每台用腳本合併進本機檔   |
| Claude Code 個人規則        | `~/.claude/CLAUDE.md`                         | 放 Git，用 Stow 連到每台                 |
| claude.ai 帳號 skills／插件 | 帳號自動下載                                  | 兩台登入同一個帳號就好                   |
| 自己寫的 skills             | 各 agent 的個人 skills 資料夾                 | 可以放進 Git                             |
| 全域 MCP                    | Codex 的使用者 TOML、Claude 的 user scope     | 共用不含秘密的設定或指令，每台各自登入   |
| 禁止讀取敏感檔              | Codex 權限 profile、Claude `permissions.deny` | 兩邊各寫一份；共用檔只能加限制，不能放寬 |

## 帳號沒同步的設定，哪些該放進 dotfiles？

「登入同一個帳號」不等於「每台電腦的設定都一樣」。dotfiles 管的是換電腦後能重建回來的環境，所以先把東西分成三種：

| 類型           | 例子                                               | 怎麼處理                         |
| -------------- | -------------------------------------------------- | -------------------------------- |
| 共用偏好       | 回覆語言、程式碼規範、常用設定、自己寫的 skills    | 放進 Git，套用到每台 Mac         |
| 每台不同的值   | 專案的絕對路徑、某些工具的 PATH、本機 MCP 啟動位置 | 留在本機；合併共用設定時保留下來 |
| 執行狀態和秘密 | 登入 token、OAuth 憑證、對話紀錄、快取、信任紀錄   | 不放進 dotfiles                  |

設定檔裡也可能藏著秘密。例如在 `settings.json` 的環境變數或 MCP 的 headers 直接填了 API key，就不能因為它叫「設定」就 commit 進去。所以我的環境只挑需要的檔案放進 repo，不會把整個 `~/.codex` 或 `~/.claude` 複製過去

### Codex：規則和設定分開處理

Codex 的個人設定預設在 `~/.codex/config.toml`。想讓兩台 Mac 的預設模型、工具和權限一致，每台的這個檔案都要更新；光是把檔案放進 dotfiles repo，設定還沒有真的生效

工作規則放在 `~/.codex/AGENTS.md`。如果同一個資料夾還有 `AGENTS.override.md`，要確認它會不會蓋掉原本的規則，不然同步完 Codex 讀到的可能是另一份。載入規則見 [AGENTS.md 官方說明](https://developers.openai.com/codex/guides/agents-md/)

我的環境對兩者用不同做法：

- `AGENTS.md` 和快捷鍵檔用 Stow 連結，repo 裡的檔案就是正本
- `config.toml` 留在本機，只合併挑選過的共用欄位

這樣更新共用偏好時，各台電腦自己的其他設定不會被動到

### Claude Code：只同步個人設定，不整包搬 ~/.claude

Claude Code 的個人設定在 `~/.claude/settings.json`，個人工作規則在 `~/.claude/CLAUDE.md`。這兩個適合放進 dotfiles，但 commit 前要檢查裡面的環境變數、權限規則和路徑。[Claude Code 設定文件](https://code.claude.com/docs/en/settings)與[指令文件](https://code.claude.com/docs/en/memory)分別說明這兩個檔案

要注意 `~/.claude.json` 是另一個檔案：它由 Claude Code 自己維護，裡面混著登入、MCP 和專案狀態，跟 `~/.claude/settings.json` 不是同一個東西。所以這套流程不複製它，也不會把整個 `~/.claude` 資料夾變成連結

和 Codex 一樣，規則和設定分開處理：

- `CLAUDE.md` 和 status line 腳本用 Stow 連結，repo 裡的檔案就是正本
- `settings.json` 留在本機，由腳本把 repo 裡的 `settings.shared.json` 合併進去

為什麼設定檔不直接連結，後面「Claude 的 settings.json 為什麼也改成合併？」會說明

### 一份個人規則，兩個 agent 一起用

Codex 和 Claude Code 如果要用同樣的語言和工作偏好，分別維護兩份一樣的文字，很容易改了一邊忘了另一邊

專案裡多個 agent 怎麼共用規則，在[多 AI Agent 共存指南：AGENTS.md、CLAUDE.md 與 Skills 配置](./2026-05-06-multi-ai-agent-workflow-agents-md.md)寫過；這裡處理的是使用者層級、要跟著每台電腦走的個人規則

目前的做法是把規則寫在 `codex/.codex/AGENTS.md`，連到 `~/.codex/AGENTS.md`，再讓 `~/.claude/CLAUDE.md` 匯入它：

```markdown
@~/.codex/AGENTS.md
```

Claude Code 支援這種 `@` 匯入語法，詳見[官方文件](https://code.claude.com/docs/en/memory#import-additional-files)。這裡共用的只是文字規則；Codex 的 TOML 設定和 Claude 的 JSON 設定還是各管各的。

這樣做有個小代價：一台只用 Claude 的新電腦，也要把被匯入的那份 `AGENTS.md` 放到位。如果之後規則越寫越多，可以考慮另外放；以目前來說，一份就夠了

### Skills：可以放進 Git，但要放對資料夾

自己寫的 skill 通常包含 `SKILL.md`、參考文件和腳本，很適合放進 Git。要讓這台電腦的每個專案都能用，就放到各工具的個人 skills 資料夾：

| 工具        | 個人 skills 資料夾  |
| ----------- | ------------------- |
| Codex       | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |

來源：[Codex skills](https://developers.openai.com/codex/skills/)、[Claude Code skills](https://code.claude.com/docs/en/skills)。本機可能還有舊版或插件用的其他資料夾，搬的時候要對照自己的版本，不要看到叫 `skills` 的資料夾就整包搬

前面提到的帳號 skills 會下載到 `~/.claude/skills/synced/`，這個資料夾交給官方管。用 Git 管自訂 skill 時，只挑自己維護的資料夾，不要把官方下載的內容也加進去

插件也一樣，要分清楚「設定裡啟用了」和「本機真的裝了」。Claude Code 會把 `enabledPlugins` 記在設定檔，但換電腦後還是要確認 marketplace、插件本體和它需要的工具都在。claude.ai 帳號啟用的插件會自己下載；從本機 marketplace 裝的則不會上傳到帳號。我的環境不搬插件快取；哪些插件該共用、哪些只放部分電腦，後面「共用與單機專用設定怎麼拆？」會整理

### MCP：設定可以共用，登入要每台各自做

Codex 的全域 MCP 寫在 `~/.codex/config.toml`。Claude Code 加 MCP 時要用 `--scope user`，這台電腦的所有專案才會用到同一個 server；預設的 local scope 只在加入時所在的資料夾有效

例如下面是官方的 user scope 指令格式。網址只是範例，要換成自己的 HTTP MCP 網址：

```bash
claude mcp add --transport http my-server --scope user https://mcp.example.com/mcp
claude mcp list
```

在 Mac A 跑完，Mac B 不會自動出現同樣的設定。可以把不含秘密的指令存進 dotfiles，每台各跑一次。Claude 會把 user scope 的 MCP 寫進 `~/.claude.json`，所以這裡的做法是重跑指令加回需要的 server，而不是複製整個狀態檔。來源：[Claude Code MCP 的 user scope 文件](https://code.claude.com/docs/en/mcp)

跨電腦時，優先共用 server 名稱、連線方式和不含秘密的參數。需要 token 的，設定檔只寫環境變數的名稱，實際的值每台各自提供；需要 OAuth 的，每台各自登入一次

例如 Codex 的 HTTP MCP 支援 `bearer_token_env_var`，設定裡只要寫環境變數名稱。詳見 [Codex MCP 文件](https://developers.openai.com/codex/mcp/)。另外，從 Dock 開啟的 App 不一定拿得到終端機裡的環境變數，要用你實際開啟的方式測過

目前我的環境 Codex 合併白名單只放了明確列出的 MCP 欄位，不會同步任意 MCP 設定。要新增其他 server，得連合併規則一起改，不能只在共用 TOML 多寫幾行

Codex 的 `auth.json` 可能有 access token，官方明講要把它當密碼看待。所以每台電腦各自登入，認證檔不放進 Git。[Codex 認證文件](https://developers.openai.com/codex/auth/)

### 擋住敏感檔：兩個 agent 各寫一份

讓 agent 讀專案時，`.env`、`secrets/` 這類檔案最好直接在設定裡擋掉，不要每次靠提示詞提醒。這屬於個人偏好，適合跟著 dotfiles 到每台電腦；但 Codex 和 Claude Code 的寫法完全不同，沒辦法共用同一份檔案

Codex 用的是權限 profile。在 `config.toml` 定義一個沿用內建 `:workspace` 的 profile，再對工作區裡的路徑加上 `deny`：

```toml
default_permissions = "protected-workspace"

[permissions.protected-workspace]
extends = ":workspace"

[permissions.protected-workspace.filesystem.":workspace_roots"]
"**/.env" = "deny"
"**/.env.*" = "deny"
"**/secrets/**" = "deny"
```

`deny` 比 `write`、`read` 優先，`**` 可以連工作區裡的子專案一起擋。這個功能官方還標示為 Beta，而且**不能和舊的 `sandbox_mode`／`sandbox_workspace_write` 同時設定**，只能二選一。另外，網路設定 `enabled = true` 只代表允許連線；沒開代理的話，網域規則不會生效。來源：[Codex 權限文件](https://learn.chatgpt.com/codex/permissions)與[設定參考](https://developers.openai.com/codex/config-reference/)。

Claude Code 則寫在 `settings.json` 的 `permissions`：

```json
{
  "permissions": {
    "deny": ["Read(**/.env)", "Read(**/.env.*)", "Read(**/secrets/**)"]
  }
}
```

規則照 deny、ask、allow 的順序比對，先符合哪一條就用哪一條。至於會比對到多深的資料夾，要看寫法：

- 只寫檔名（例如 `Read(./.env)`）：任何深度的子資料夾都會比對到
- 中間有路徑（例如 `Read(./config/credentials.json)`）：只比對目前資料夾下的那個位置
- 「資料夾名稱加 `/**`」的 deny 規則：是例外，任何深度的同名資料夾都會比對到

這和 Git 的 `.gitignore` 規則不完全一樣，很容易搞錯；想把子專案也擋住，直接用 `**/` 開頭最清楚。以 Claude Code 2.1.337 搭配假檔案實測，結果和官方文件說的一致。官方也提醒，`Read` 的 deny 能擋住它認得的 `cat`、`head` 等指令，但 Bash 裡還有其他指令可能讀到被擋的檔案。來源：[Claude Code 權限文件](https://code.claude.com/docs/en/permissions)

所以同步這類規則時要注意：

- 改了其中一邊，記得檢查另一邊；兩邊的語法和擋到的範圍要分開確認
- 需要開例外時寫精確的檔名，例如裡面只有密碼管理工具的參照、沒有明文的檔案；不要用寬鬆的萬用字元一起放行
- 個人設定只是預設值，不是強制規定；專案設定或啟動參數還是可能加上別的規則。真的要強制，要用各工具的管理員設定
- 寫完規則，放一個假的 `.env` 實際測試，確認 agent 真的讀不到

## 用 Git 和 Stow 串起同步流程

AI 的設定整理好之後，就可以和上一篇的 dotfiles 放在同一套流程裡

Git 負責記錄版本、在電腦之間傳遞；[GNU Stow](https://github.com/aspiers/stow/blob/master/doc/stow.texi)負責把 repo 裡的設定連到家目錄

我的環境中，和 AI agent 有關的 repo 結構：

```text
.dotfiles/
├── claude/.claude/
│   ├── CLAUDE.md
│   ├── settings.shared.json
│   └── statusline-script.sh
├── codex/.codex/
│   ├── AGENTS.md
│   ├── config.shared.toml
│   └── keybindings.json
└── scripts/
    ├── sync.sh
    ├── sync-codex.py
    └── sync-claude.py
```

Stow 會把每個資料夾（Stow 稱為套件）裡的檔案，照相對路徑連到家目錄。例如 `codex/.codex/AGENTS.md` 會連成 `~/.codex/AGENTS.md`，`claude/.claude/CLAUDE.md` 會連成 `~/.claude/CLAUDE.md`

腳本加了 `--no-folding`，讓 `.claude`、`.codex` 保持是本機的一般資料夾，只連結挑選的檔案，App 自己產生的其他檔案就留在原地。另外，套用之後 repo 不能搬走或刪掉，不然連結會失效

<ModalImage
  src="/2026-12-07-mac-dotfiles-ai-settings-sync/img01-sync-architecture.png"
  caption="AI agent 設定的兩條路徑：規則用 Stow 連結，設定檔用腳本合併"
/>

### 為什麼 Codex 設定要另外合併？

`config.shared.toml` 是我的環境自己定義的共用檔，**Codex 本身不會讀它**。它雖然也會被連到 `~/.codex`，但要靠 `sync-codex.py` 合併進本機的 `config.toml` 才會生效

合併用的是白名單：共用檔只能寫腳本允許的欄位，有寫的就蓋過本機的值，其他本機的值都保留。每台電腦的專案和工具路徑都不一樣，這樣比整份 `config.toml` 換掉安全

檔案存取規則是白名單的例外：共用檔可以對任何路徑加 `deny`，但不能加 `read` 或 `write`。意思是共用設定只能多加限制，不能幫各台電腦放寬權限；路徑也不用在腳本裡再列一次

這個做法的代價：

- 改了共用 TOML，要重新跑一次同步才會生效
- 合併會重寫 TOML，值會保留，但原本的註解和排版會不見
- 從共用檔刪掉欄位，本機已經有的值不會跟著刪
- 如果改用自訂的 `CODEX_HOME`，目前腳本會直接拒絕同步，要先處理資料夾位置的差異

「刪掉欄位不會跟著刪」有一個例外：設定格式改版的時候。例如從舊的 `sandbox_mode` 改用權限 profile，官方規定兩者只能留一個；如果合併時只加新設定、沒刪舊值，兩套設定就會同時存在。這時要由腳本負責轉換，但只刪掉以前由共用檔寫進去的值；如果是本機自己另外改過的舊設定，同步應該停下來讓人決定，而不是直接蓋掉

以上都是我的環境中腳本的行為，不是 Codex 官方的同步功能。權限、網路和模型的設定也可能隨版本改變；要加進共用欄位之前，先確認兩台電腦都支援、也真的需要

### Claude 的 settings.json 為什麼也改成合併？

最直覺的做法，是把 `~/.claude/settings.json` 也用 Stow 連到 repo。這樣確實能同步，但用久了會遇到兩個問題：

- **App 會直接改到共用檔**：在 Claude Code 介面裡允許某個網站、調整模型或啟用插件，都會寫進 `settings.json`，也就是 repo 裡的檔案。私人網域、只有這台用的插件，很容易在下次 commit 時一起被提交
- **沒地方放這台電腦專用的設定**：Claude Code 的設定分成使用者、專案、專案本機和管理員這幾層，沒有「只給這台電腦用的使用者設定」。使用者設定一連到 repo，就變成所有電腦共用

<ModalImage
  src="/2026-12-07-mac-dotfiles-ai-settings-sync/img02-claude-link-vs-merge.png"
  caption="之前 App 透過連結寫進 repo；之後共用檔單向合併，App 只寫本機檔"
/>

所以改成和 Codex 一樣的做法：repo 只放 `settings.shared.json`，由 `sync-claude.py` 合併進本機的 `settings.json`。好處是：

- **本機檔可以放這台專用的設定**：只屬於這台的設定，直接寫在 `~/.claude/settings.json`。終端機和 VS Code 擴充功能讀的是同一份，不用靠啟動參數或 alias 補
- **App 改的東西只留在本機**：在介面上的改動不會再出現在 dotfiles 的 Git diff；只有你自己去改 `settings.shared.json`，共用設定才會變
- **換電腦時不會整份蓋掉**：已經有設定的電腦套用時，本機多出來的欄位和規則都會保留，不用先把整份檔案跟 repo 一行行比對
- **兩個 agent 同一套做法**：Codex 和 Claude 都是「共用檔＋本機檔＋合併腳本」，不用記兩種流程

合併規則故意寫得很單純：一般欄位以共用檔為準，物件一層層往下合併；`permissions.allow`、`permissions.deny` 這種陣列保留本機原有的項目，再補上共用檔有、本機沒有的。和 Codex 不同，這裡沒有白名單，因為 `settings.shared.json` 整份都是自己寫給所有電腦用的。如果同一個欄位在本機和共用檔的型別不同（例如一邊是陣列、一邊是字串），同步會停下來讓人決定。

代價也和 Codex 那邊一樣：

- 在介面改的值只留在本機；想讓其他電腦也用，要自己整理回 `settings.shared.json`
- 同一個欄位以共用檔為準，本機在介面改過的值，下次同步會被改回去
- 從共用檔刪掉項目，本機已經有的不會跟著刪
- 合併會重寫 JSON，排版會變成腳本的格式

如果原本用的是連結：共用檔改名後，原本指向 repo 的 `settings.json` 連結就會失效。同步腳本會先把這個失效的連結移到備份，再用共用設定建立新的本機檔；如果是其他人或其他工具建的連結，同步會停下來，不會去動它

## 自己做一套：精簡版腳本

我的環境沒有公開 repo，下面是保留核心邏輯的精簡版，可以直接照抄。放進前面的 repo 結構，`scripts/` 底下兩個檔案就能跑

`scripts/sync.sh`：預設只預覽，加 `--apply` 才會建立連結和合併設定。需要先裝好 GNU Stow 和 Python 3

```bash
#!/usr/bin/env bash
# 用法：bash scripts/sync.sh --dry-run（預設，只預覽）或 --apply
set -euo pipefail
cd "$(dirname "$0")/.."
mode="${1:---dry-run}"
packages=(codex claude)

if [[ "$mode" == "--apply" ]]; then
  # --no-folding：只連結檔案，~/.codex、~/.claude 保持一般資料夾
  stow --no-folding --target="$HOME" "${packages[@]}"
  python3 scripts/merge-claude.py --apply
else
  stow --no-folding --simulate --verbose --target="$HOME" "${packages[@]}"
  python3 scripts/merge-claude.py
fi
```

`scripts/merge-claude.py`：照前面說的規則，把 `settings.shared.json` 合併進本機的 `settings.json`，寫入前先備份在同一個資料夾

```python
#!/usr/bin/env python3
"""把 settings.shared.json 合併進本機的 ~/.claude/settings.json；加 --apply 才寫入"""
import json
import shutil
import sys
import time
from pathlib import Path

SHARED = Path(__file__).resolve().parent.parent / "claude/.claude/settings.shared.json"
LOCAL = Path.home() / ".claude/settings.json"


def merge(local, shared, path=""):
    result = dict(local)
    for key, value in shared.items():
        name = f"{path}.{key}" if path else key
        current = result.get(key)
        nested = isinstance(value, (dict, list)) or isinstance(current, (dict, list))
        if key in result and nested and type(current) is not type(value):
            sys.exit(f"型別不一致，請手動處理：{name}")
        if isinstance(value, dict):
            result[key] = merge(current or {}, value, name)
        elif isinstance(value, list):
            # 陣列保留本機項目，再補上共用檔有、本機沒有的
            base = current or []
            result[key] = base + [item for item in value if item not in base]
        else:
            result[key] = value  # 一般欄位以共用檔為準
    return result


if LOCAL.is_symlink():
    sys.exit(f"{LOCAL} 是連結，先移走備份再執行")
local = json.loads(LOCAL.read_text()) if LOCAL.exists() else {}
merged = merge(local, json.loads(SHARED.read_text()))
if merged == local:
    print("OK  settings.json 已包含共用設定")
elif "--apply" not in sys.argv:
    print("需要合併 settings.json：加上 --apply 寫入")
else:
    if LOCAL.exists():
        backup = LOCAL.with_name(f"settings.json.bak-{time.strftime('%Y%m%d-%H%M%S')}")
        shutil.copy2(LOCAL, backup)
        print(f"已備份：{backup}")
    LOCAL.parent.mkdir(exist_ok=True)
    LOCAL.write_text(json.dumps(merged, indent=2, ensure_ascii=False) + "\n")
    print("OK  已合併共用設定")
```

以上兩個腳本已用 GNU Stow 2.4.1 在暫存的家目錄跑過：預覽、套用、重跑不重複寫入，以及型別衝突時停下來，結果都符合預期

精簡版和完整版的差別要先知道：

- **沒有自動備份連結衝突**：家目錄已經有一般檔案（例如原本的 `~/.claude/CLAUDE.md`）時，Stow 會整批停下來、不會覆蓋。先自己把原檔移走備份，再重跑
- **沒有 Codex 合併**：Codex 要合併 TOML，但 Python 內建的 `tomllib` 只能讀、不能寫，要另外處理輸出。規則照前面「為什麼 Codex 設定要另外合併？」那節，可以交給 agent 照 TL;DR 的提示詞寫
- **沒有 `--check`**：後面的指令用的是我的環境中的完整版；用精簡版的話，只有 `--dry-run` 和 `--apply`
- **少了一些保護**：完整版會拒絕處理變成連結的 `~/.claude`、寫入前確認檔案沒被正在執行的 Claude Code 改過，也會處理舊連結的轉換和失效連結的清理。照抄前，先在不重要的環境跑過一次

## 新 Mac 怎麼設定？

先裝好 Git、GNU Stow（安裝方式見上一篇）和 Python 3，Codex、Claude Code 也要另外安裝並登入

下面的指令假設你已經有一份自己的 dotfiles repo，用的是我的環境中的完整版腳本；用精簡版的話，略過不支援的選項即可。網址換成自己的，不要直接拿別人的權限設定來用

```bash
git clone "<你的-dotfiles-repo-URL>" "$HOME/.dotfiles"
cd "$HOME/.dotfiles"
bash scripts/sync.sh --dry-run
```

預覽會列出要建立哪些連結、哪些既有檔案會先備份，以及 Codex 和 Claude 的設定需不需要合併。預覽不會改任何設定；如果缺少腳本指定的 Python，合併的預覽會提示還沒完成

**已經有設定的 Mac，也一樣先看預覽再套用。** Codex 和 Claude 的設定會合併，本機多出來的值會保留；但同一個欄位會以共用檔為準。例如你在本機改用了較新的模型，套用後會被改回共用檔的值。如果本機的比較新，先把想共用的部分整理回 repo。`CLAUDE.md` 這類用 Stow 連結的檔案則是整份換掉，原本的檔案會移到備份

確認沒問題後，先關掉會寫入這些設定的 App，再執行：

```bash
bash scripts/sync.sh --apply
bash scripts/sync.sh --check
```

`--apply` 會備份會衝突的檔案、建立連結，再合併 Codex 和 Claude 的設定（我的環境中的完整版也會照 Brewfile 安裝軟體，這篇不展開）。`--check` 檢查的是連結對不對、有沒有留下失效的連結，以及 Codex、Claude 的共用值有沒有合併

## 共用與單機專用設定怎麼拆？

判斷方法很簡單：**換到另一台電腦也用得到的，才放進共用檔**。只對某台電腦、某個專案或某種工作情況有用的值，就算格式一樣，也要放在不進 Git 的地方。常見要拆出來的有：

- 只在某台電腦安裝的工具路徑
- 私人或公司內部的網域、主機名稱
- 只有部分電腦需要的插件與 MCP
- 任何形式的 token 與憑證

<ModalImage
  src="/2026-12-07-mac-dotfiles-ai-settings-sync/img03-config-layers.png"
  caption="設定依範圍分成三層：所有電腦、這台電腦、這個專案"
/>

Shell 也是同樣的道理：共用的 `.zshrc` 再載入不進 Git 的 `~/.zshrc.local`，只有這台要用的 PATH 就寫在本機檔。下面只整理 AI agent 的部分

### Codex：本機的 config.toml 就是這台專用的設定

Codex 的 `config.toml` 留在本機，腳本只會合併白名單裡的共用值，所以這台專用的設定直接寫在本機的 `config.toml` 就好，例如只有這台需要的 MCP server。注意不要順手加進 `config.shared.toml`；白名單會擋掉沒列出的欄位，這正是它把關的用意。

### Claude Code：本機的 settings.json 就是這台專用的設定

改成合併之後，Claude Code 的拆法和 Codex 一樣，看範圍決定放哪裡：

| 範圍             | 放在哪裡                             | 說明                                                       |
| ---------------- | ------------------------------------ | ---------------------------------------------------------- |
| 每台電腦都要     | repo 的 `settings.shared.json`       | 共用偏好、通用的 deny 規則                                 |
| 只有這台要       | 本機的 `~/.claude/settings.json`     | 私人網域、只在這台用的插件；合併時會保留                   |
| 只跟某個專案有關 | 專案的 `.claude/settings.local.json` | 不進專案的 Git；陣列設定會和使用者設定合在一起，不會互相蓋 |

Claude Code 本身也會把各層的 `permissions.allow` 這類陣列合在一起，所以寫在專案本機設定的規則，不會把使用者設定的清掉。來源：[Claude Code 設定文件](https://code.claude.com/docs/en/settings)。

### 插件：共用的插件要連 marketplace 一起寫

插件分三種情況：

- **每台都要用**：在 `settings.shared.json` 同時寫 `enabledPlugins`，以及插件所屬 marketplace 的 `extraKnownMarketplaces`。只寫啟用的話，新電腦不認得這個 marketplace，插件就載入不了
- **只有部分電腦要用**：不要寫進共用設定，在那幾台另外安裝，啟用設定留在本機的 `settings.json`；只跟某個專案有關的，就裝在那個專案的 scope
- **從 claude.ai 帳號啟用的**：交給帳號同步，它會以 `<name>@synced` 載入，不用寫進 dotfiles

寫在 `extraKnownMarketplaces`、但本機還沒加的 marketplace，Claude Code 會在背景自動加入，再下載已啟用的插件。換電腦後還是建議到 `/plugin` 看一下錯誤分頁，確認沒有「未安裝」的插件。來源：[插件載入說明](https://code.claude.com/docs/en/plugins/loading)。

### 網域和內部服務：當成半個秘密

允許清單裡的網域、MCP 網址和主機名稱雖然不是 token，但可能讓人看出你用了哪些內部服務或私人主機。如果 dotfiles repo 打算公開，這些值要放在本機的 `settings.json` 或專案本機設定，不要放進 `settings.shared.json`。就算 repo 不公開，也先想想：另一台電腦真的需要連這個網域嗎？

## Mac A 改了設定，Mac B 怎麼跟上？

先分清楚這個改動歸誰管。claude.ai 帳號的 skills／插件在帳號那邊改，另一台會自己下載；本機的全域設定和自訂檔案，則走下面的 Git 流程。兩邊各管各的，才知道另一台拿到的是哪個版本。

Stow 管的檔案其實都指向 repo。所以在本機改 `~/.codex/AGENTS.md` 或 `~/.claude/CLAUDE.md`，就等於在改 repo 裡的檔案。

Codex 的 `~/.codex/config.toml` 和 Claude 的 `~/.claude/settings.json` 則是本機檔。在 Mac A 的 App 裡改了偏好，**不會自動寫回 repo 的共用檔**。要讓 Mac B 也套用，先把想共用的值整理到 `config.shared.toml` 或 `settings.shared.json`（Codex 的欄位還要在白名單裡），在 Mac A 重新同步並檢查一次。只屬於 Mac A 的值就留在本機。

<ModalImage
  src="/2026-12-07-mac-dotfiles-ai-settings-sync/img04-mac-a-to-b-flow.png"
  caption="Mac A 修改共用設定後，經 Git 傳到 Mac B 再套用與檢查"
/>

Mac A 改完共用設定後，先看一下 dotfiles 的 diff，確認沒有夾帶本機路徑或憑證，再 commit 並 push。到 Mac B 先確認：

```bash
cd "$HOME/.dotfiles"
git status --short
```

如果有本機的改動，先整理或存起來；確認沒有未提交的改動後，再執行：

```bash
git pull --ff-only
bash scripts/sync.sh --dry-run
bash scripts/sync.sh --apply
bash scripts/sync.sh --check
```

兩台都改過同一份設定的話，要先自己處理差異。`git pull --ff-only` 只是避免更新時默默產生 merge，它不會幫你決定哪一台的設定才對

這也不是即時同步：要先用 Git 把改動傳過去，再重跑一次同步，App 也要重新載入設定。特別是 Codex、Claude 的共用設定檔，就算已經拉到最新版本，也一定要再合併一次才會生效

## 連結都對了，還要確認真的能用

連結檢查只能證明檔案有指向 repo，不能證明內容是對的。如果套用前沒比對，本機比較新的設定可能被 repo 裡的舊版蓋掉，檢查卻還是顯示 `OK`。備份能讓你把原本的內容找回來，但不能取代套用前的比對

所以同步完至少確認三件事：

1. 檔案有沒有放對：連結指向預期的檔案，Codex 和 Claude 的共用值已經合併
2. 設定內容對不對：本機需要的值還在，沒有被舊版或另一台的偏好蓋掉
3. 工具能不能用：agent 讀得到規則，MCP 和插件能正常載入，敏感檔真的被擋住

可以開一個新對話，請兩個 agent 說說目前讀到的個人規則，看有沒有預期的內容；再放一個假的 `.env`，確認兩邊都讀不到。MCP 也要確認連線和登入狀態：有設定檔，不代表 server 已經裝好或登入了

原本檔案的備份，在腳本輸出列出的 `~/.dotfiles-backups/` 子資料夾裡。確認功能和設定都沒問題後，再決定要不要刪；如果只看到 `--check` 通過就刪掉備份，萬一設定內容其實有缺，就少了一條還原的路

另外，同步中途失敗不會自動復原。出錯之前可能已經搬走了原本的檔案；要留下錯誤訊息和備份位置，照 repo 的還原說明處理。從共用檔刪掉 Codex 欄位，本機的值也同樣還在

從 repo 刪掉某個設定檔也是一樣：家目錄會留下一個指向不存在檔案的失效連結。我的環境中的完整版腳本會記錄上次建立了哪些連結，下次 `--apply` 時，把清單裡失效的連結移到備份資料夾；不在清單裡的連結不會處理，避免動到其他工具建的連結

要讓多台 Mac 保持一致，靠的是一份可追蹤的共用設定，加上一個明確保留每台差異的方法。先把 AI agent 的規則、設定和登入認證分清楚，再放進 dotfiles，之後換電腦或更新環境，都能用同一套流程重建、驗證

---

參考資料：

- [Codex 設定文件](https://developers.openai.com/codex/config-basic/)
- [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md/)
- [Codex skills](https://developers.openai.com/codex/skills/)
- [Codex MCP](https://developers.openai.com/codex/mcp/)
- [Codex 認證](https://developers.openai.com/codex/auth/)
- [Codex 權限](https://learn.chatgpt.com/codex/permissions)
- [Codex 設定參考](https://developers.openai.com/codex/config-reference/)
- [Claude Code 設定](https://code.claude.com/docs/en/settings)
- [Claude Code 指令與匯入](https://code.claude.com/docs/en/memory)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code 插件安裝與管理](https://code.claude.com/docs/en/plugins/install)
- [Claude Code 插件載入](https://code.claude.com/docs/en/plugins/loading)
- [Claude Code 權限](https://code.claude.com/docs/en/permissions)
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- [GNU Stow 官方原始碼中的使用手冊](https://github.com/aspiers/stow/blob/master/doc/stow.texi)
