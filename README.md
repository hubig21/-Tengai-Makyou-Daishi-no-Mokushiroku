# Tengai Makyou IV: PS Vita Cutscene Fix ｜ 天外魔境 第四默示錄 PS Vita 過場黑屏修正

A patch for the black-screen cutscenes in *Tengai Makyou: Daishi no Mokushiroku* (PSP, `ULJM-05106`) running on PS Vita Adrenaline.

修正《天外魔境 第四默示錄》（PSP，`ULJM-05106`）在 PS Vita Adrenaline 上過場動畫黑屏的問題。

### 📦 [Download ｜ 下載 (v0.1)](https://github.com/hubig21/-Tengai-Makyou-Daishi-no-Mokushiroku/releases/tag/v0.1)

**[English](#english)** ｜ **[繁體中文](#繁體中文)** ｜ **[SHA-1](#sha-1)**

---

## English

### The problem

On PS Vita Adrenaline, cutscenes play their audio but the screen stays black.

### Features

- **Small fix:** one instruction in the game's executable
- **No plugin needed:** GePatch is not required
- **No game data included:** you need your own copy of the game
- **Original file untouched:** the script writes a patched copy

### Compatibility

| Version | Status |
|---|---|
| Japanese | ✅ Tested on a real PS Vita (PSV2000) |
| Simplified Chinese translation | ✅ Cutscenes display correctly on real hardware |
| Traditional Chinese translation | ✅ Cutscenes display correctly on real hardware |
| English translation | ❔ **Untested.** Should work in theory if the translation left the video code unchanged |

Tested on Adrenaline 8.1.0 with the Japanese version: the unpatched game still shows a black screen; the patched game plays cutscenes correctly.

> This patch targets the black cutscenes only. It does not claim to fix flickering or GePatch graphical artifacts during gameplay.

### Before you start

- Back up your save data. The patched game keeps the same game ID, so it shares saves with the original.
- Use an `.iso` file. Decompress `.cso` files first.

### Option 1: PowerShell script (all versions)

1. Download `tm4_fmvfix.ps1` into a folder.
2. Open PowerShell in that folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\tm4_fmvfix.ps1 -Source "original.iso" -Output "patched.iso"
```

3. Wait for `完成 / Done:` followed by the output path.
4. Copy the patched ISO to `ux0:pspemu/ISO/` on your Vita and launch it from Adrenaline.

`-ExecutionPolicy Bypass` allows this downloaded script to run for that one command. Read the script first if you like; it is short.

The script checks the game ID and the original instruction, and stops if either does not match.

### Option 2: PPF 3.0 patch (Chinese translations only)

Apply `TM4_CHS_fmvfix.ppf` (Simplified) or `TM4_CHT_fmvfix.ppf` (Traditional) to a **copy** of your ISO with a PPF tool. These patches do not validate their input, so check the [SHA-1](#sha-1) of your ISO first.

There is no PPF for the Japanese version, because it would have to contain the game's decrypted executable.

### Technical details

The game places its movie buffer at `0x04374000`. This is inside the VRAM mirror that starts at `0x04200000`, where the hardware rearranges data on access to match the depth buffer layout. A real PSP reads back intact whatever was written through the same mirror. The likely explanation for the black screen is that the Vita's PSP emulator does not handle this mirror the same way (not verified).

The fix changes one instruction at offset `0x55A74` of the executable, moving the buffer to `0x04154000`, an ordinary (linear) VRAM address:

```
sll  v0,v0,2     ->     addu v0,zr,zr
```

For the Japanese version, the script also replaces the encrypted `EBOOT.BIN` with the unencrypted `BOOT.BIN` from your own disc image.

### Reporting results

Reports are welcome, especially for the English translation. Please open an issue with:

- Game version and the SHA-1 of your original ISO
- Vita model and Adrenaline version
- Whether the cutscenes display, and any error message from the script

---

## 繁體中文

### 問題

在 PS Vita Adrenaline 上，過場動畫只有聲音，畫面全黑。

### 特色

- **改動極小：** 只修改遊戲主程式的一個指令
- **不需外掛：** 不必安裝 GePatch
- **不含遊戲資料：** 你需要自備遊戲檔
- **不動原檔：** 腳本另外產生一份修正版

### 版本支援

| 版本 | 狀態 |
|---|---|
| 日版 | ✅ PS Vita（PSV2000）實機測試通過 |
| 簡體中文版 | ✅ 實機過場顯示正常 |
| 繁體中文版 | ✅ 實機過場顯示正常 |
| 英文版 | ❔ **未測試。** 只要漢化／英化沒有改到影片程式，理論上適用 |

在 Adrenaline 8.1.0 上以日版測試：未修補時過場仍黑屏，修補後顯示正常。

> 本補丁只處理過場黑屏，不宣稱能解決遊戲中的閃爍或 GePatch 的破圖。

### 使用前

- 備份存檔。修正版的遊戲編號不變，會和原版共用存檔。
- 請使用 `.iso` 檔，`.cso` 需先解壓。

### 方法一：PowerShell 腳本（所有版本）

1. 將 `tm4_fmvfix.ps1` 下載到一個資料夾。
2. 在該資料夾開啟 PowerShell，執行：

```powershell
powershell -ExecutionPolicy Bypass -File .\tm4_fmvfix.ps1 -Source "原版.iso" -Output "修正版.iso"
```

3. 出現 `完成 / Done:` 和輸出路徑即完成。
4. 將修正版 ISO 複製到 Vita 的 `ux0:pspemu/ISO/`，在 Adrenaline 中啟動。

`-ExecutionPolicy Bypass` 只讓這一次指令能執行下載的腳本。腳本很短，可以先打開檢查。

腳本會核對遊戲編號和原始指令，不符就停止。

### 方法二：PPF 3.0 差分檔（僅中文版）

用 PPF 工具將 `TM4_CHS_fmvfix.ppf`（簡中）或 `TM4_CHT_fmvfix.ppf`（繁中）套用到 ISO 的**複本**。差分檔不會檢查輸入檔案，套用前請先核對 [SHA-1](#sha-1)。

日版不提供 PPF，因為差分檔會包含解密後的遊戲主程式。

### 技術說明

遊戲把影片緩衝區放在 `0x04374000`。這個位址位於 `0x04200000` 起的 VRAM 鏡像區，硬體在存取時會按深度緩衝的排列方式重排資料。PSP 實機透過同一鏡像寫入再讀回，資料是完整的。推測黑屏是因為 Vita 的 PSP 模擬器沒有用相同方式處理這個鏡像（尚未證實）。

修正方式是改掉主程式位移 `0x55A74` 的一個指令，讓緩衝區改放在一般（線性排列）的 VRAM 位址 `0x04154000`：

```
sll  v0,v0,2     ->     addu v0,zr,zr
```

日版另外需要用你光碟映像內未加密的 `BOOT.BIN` 取代加密的 `EBOOT.BIN`，腳本會自動處理。

### 回報結果

歡迎回報，尤其是英文版。請開 issue 並附上：

- 遊戲版本和原版 ISO 的 SHA-1
- Vita 型號和 Adrenaline 版本
- 過場是否顯示，以及腳本的錯誤訊息

---

## SHA-1

```powershell
Get-FileHash -Algorithm SHA1 "original.iso"
```

| Version ｜ 版本 | Original ｜ 原版 | Patched ｜ 修正版 |
|---|---|---|
| Japanese ｜ 日版 | `c2b88df62da4df3c5c507fbfd5235493801ce577` | `71532ed52c2b34a6f4e84278d7dfc98ed6066aae` |
| Simplified Chinese ｜ 簡中 | `e3a32a7408f0e26e66dd070a5ce9109d67e2f09a` | `e9b36ce11cdbe47b230d23083357b995cd7a1d79` |
| Traditional Chinese ｜ 繁中 | `c14fd902606e854af4d3436a373747ff5dda76ba` | `97de37185607be6fc774991508142a2edd7bf373` |

## Disclaimer ｜ 聲明

This is an unofficial fan patch, not affiliated with or endorsed by the game's rights holders. Use it with a game you own, at your own risk.

本補丁為非官方的玩家自製作品，與遊戲權利人無關。請搭配你自己擁有的遊戲使用，風險自負。

