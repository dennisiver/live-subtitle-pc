# 即時繁中字幕 Mac 版（非官方移植）

從 [live-subtitle-pc](https://github.com/steve19860004/live-subtitle-pc) v1.6.0 移植。GPL-3.0。

## 需求
- Apple Silicon Mac，macOS 14.2 以上
- Xcode Command Line Tools（編譯 `maccap`）、[uv](https://docs.astral.sh/uv/)

## 打包
```bash
uv venv -p 3.12 .venv && uv pip install -p .venv -r requirements.txt
./build_mac.sh
```
產出 `dist/即時繁中字幕.app`。

## 第一次使用
1. 打開 app，在 ② 按「下載模型」（約 860MB，存在 `~/Library/Application Support/LiveSubtitleMac/models`）。
2. 按「開始上字幕」或 ⌃⌥Z（Control＋Option＋Z）。
3. macOS 詢問「系統錄音」時按「允許」。之後可到「系統設定 → 隱私權與安全性 → 螢幕與系統錄音」調整。
4. 「讀畫面字幕」模式需要另外允許「螢幕錄製」。

## 和 Windows 版的差異
| 項目 | Windows | Mac |
|---|---|---|
| 錄系統聲音 | WASAPI loopback | `maccap`（Core Audio process tap） |
| 只聽某程式 | `proccap.exe` | `maccap app <bundleID>`，瀏覽器分頁等子程式自動歸到主程式 |
| 快捷鍵 | Ctrl+Alt+Z | ⌃⌥Z（Carbon，不需輔助使用權限） |
| 字型 | 微軟正黑體／新細明體 | 蘋方／宋體／蘭亭黑 |
| 圖示位置 | 工作列 | 選單列 |
