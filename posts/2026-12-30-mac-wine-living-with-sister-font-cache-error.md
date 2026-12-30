---
date: 2026-12-30
title: Mac 用 Sikarugir Wine 玩《黑白妹》：黑畫面與字型快取錯誤的解法
category: 除錯
tags: [macOS, Wine]
description: 在 Mac 上用 Sikarugir 玩《黑白妹》，遇到黑畫面和 The next character could not be cached 錯誤。裝字型、改語系都沒用，最後把遊戲 Config.exe 的圖形設定改成 Software Mode 和 DirectX 9 才解決。
meta:
  - property: og:image
    content: /2026-12-30-mac-wine-living-with-sister-font-cache-error/cover.jpg
---

::: info TL;DR

- **症狀**：遊戲黑畫面，或跳出 `The next character could not be cached`
- **解法**：執行遊戲資料夾裡的 `Config.exe`，把 Graphics Display Mode 改成 `Software Mode`、DirectX version to use 改成 `DirectX 9`
- **不用先試的**：在我的環境，補字型、改登錄檔、切換語系和重裝遊戲都沒有用

:::

![Cover](/2026-12-30-mac-wine-living-with-sister-font-cache-error/cover.jpg)

最近用 [Sikarugir](https://github.com/Sikarugir-App/Sikarugir) 在 Mac 上玩 Steam 的 Windows 遊戲。它可以把 Windows 軟體用 Wine 包成 Mac 能開的 App，之前玩《暴食的怪獸公主：惑星美食之旅》都沒什麼問題，沒想到換成《妹相隨～黑白世界的繽紛冒險～》（黑白妹）就卡住了

原本以為只是缺中文字型，花了不少時間裝字型、改登錄檔、換語系，最後才發現要改的是遊戲自己的圖形設定

## 遇到的問題

發生環境：macOS 27、M5 Pro

安裝順序：先在 Steam 把《黑白妹》的語言切換成簡體中文，再安裝「補丁」

一開始啟動遊戲只有黑畫面。調整圖形設定後可以進入遊戲，卻又跳出這個錯誤：

```text
The next character could not be cached
=> Character [...] font size 20
```

錯誤訊息提到 Character 和 font size，加上 Wine 的檔案總管也有部分中文字變成方框，很自然就往「缺字型」的方向查

## 解法：Software Mode + DirectX 9

《黑白妹》是用 WOLF RPG Editor 做的，遊戲資料夾裡有一個 `Config.exe`，可以調整圖形設定

1. 在 Steam 對遊戲按右鍵，選「管理」→「瀏覽本機檔案」
2. 找到 `Config.exe` 並執行
3. 先關掉遊戲，照下表修改，按「OK」儲存後重新啟動遊戲

| 設定項目               | 設定值        |
| ---------------------- | ------------- |
| Graphics Display Mode  | Software Mode |
| DirectX version to use | DirectX 9     |
| Screen Settings        | Window Mode   |

<ModalImage
  src="/2026-12-30-mac-wine-living-with-sister-font-cache-error/img01.png"
  caption="Config.exe 的設定畫面"
/>

改完就能正常玩，字型快取錯誤也沒有再出現。其中最關鍵的，是把 Graphics Display Mode 從 **3D Mode 改成 Software Mode**

## 試過但沒用的方法

### 安裝字型

先把遊戲和「補丁」附的字型複製到 Wine 的 `C:\windows\Fonts`：

- `07yasashi.ttf`
- `08gothic.ttf`
- `Lolita.ttf`
- `MSGOTHIC.TTF`
- `PixelifySans-VariableFont_wght.ttf`

再用 Sikarugir 的 Winetricks 安裝 CJK 字型。後來甚至用 Python 的 fontTools 讀出每個字型的正式名稱，手動寫進 Windows 登錄檔，確認字型都已經註冊

錯誤依然存在

### 切換語系

我的 Wine 環境是繁體中文，「補丁」則是簡體中文，安裝「補丁」時也真的出現亂碼。網路上有玩家提到可以用 Locale Emulator 處理這類問題，所以我也在 Sikarugir 的 Unix Commands 試著改成簡體中文語系：

```bash
export LANG=zh_CN.UTF-8
export LC_ALL=zh_CN.UTF-8
```

還有日文語系：

```bash
export LANG=ja_JP.UTF-8
export LC_ALL=ja_JP.UTF-8
```

兩種都沒有解決

### 重裝遊戲、換 Steam 語言

接著懷疑是「補丁」造成的，我用的版本是：

```text
Living With Sister Monochrome Fantasy CN Patch v6 with Cosplay DLC
```

於是移除遊戲重新安裝，不裝「補丁」，直接測 Steam 原版的簡體中文版和英文版。結果兩個版本都出現一樣的錯誤

到這裡才開始懷疑，問題可能不在字型、語系或「補丁」，而是畫面怎麼畫出來的

## 為什麼字型錯誤會跟圖形設定有關？

以下是我從測試結果推測的，沒有從 Wine 或遊戲引擎的原始碼確認

遊戲要顯示文字，除了讀取字型，可能還要把每個字轉成圖形材質再存進快取。如果 Wine 轉譯圖形的部分和遊戲引擎不合，就可能在這一步失敗，跳出來的錯誤看起來卻像是字型問題

`Config.exe` 的說明寫到，3D Mode 用顯示卡畫畫面，Software Mode 則是用 CPU 畫的安全模式，比較穩定，但速度較慢、畫質也最低。改用 CPU 後少走了一段 GPU 的流程，可能剛好避開了這個問題

## 結語

這次最大的坑，就是太相信錯誤訊息指的方向。看到字型錯誤就一直裝字型，看到亂碼就一直換語系，真正有用的設定卻藏在遊戲自己的圖形選項裡

如果你也在 Mac 上用 Wine 玩《黑白妹》，遇到黑畫面或 `The next character could not be cached`，可以先試試 **Software Mode + DirectX 9**。其他用 WOLF RPG Editor 做的遊戲我沒有測過，但如果遊戲資料夾裡也有 `Config.exe`，同樣值得一試

---

參考資料：

- [Sikarugir](https://github.com/Sikarugir-App/Sikarugir)
