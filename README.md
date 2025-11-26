✅ YTTOOL — YouTube → SRT 自動字幕工具

Version: v4.0.0

一款免安裝、免 Python、開箱即可用的自動化字幕工具。
支援 YouTube 影片下載、Whisper 語音辨識、Argos 翻譯、自動更新與模型自動下載。

🔧 功能 Features

Whisper 模型自動下載（small model）

Argos Translate 自動安裝

YouTube 影片音訊下載

自動更新系統

同時輸出三種字幕：

output_original.srt：原始語音字幕

output_zh.srt：中文翻譯字幕

output_dual.srt：雙語字幕（原文 + 中文）

📌 使用方式（How to Use）

貼上 YouTube 影片網址（例如：https://www.youtube.com/watch?v=xxxx）

工具自動下載音訊

自動進行語音辨識

自動翻譯（可選）

輸出 SRT 字幕檔

🌐 支援語言（Whisper）

英文

中文（含台灣繁體）

更多語言依 Whisper 模型支援

🌐 支援語言（翻譯 Argos Translate）

English → Chinese

Chinese → English

可安裝更多語言包

🏗️ 系統架構（簡述）

YTTOOL.exe — 主程式

/models/ — Whisper 語音模型

whisper-small.bin — 自動下載

auto_model_downloader.py — 模型下載器

auto_update.py — 自動更新模組

main.py — 主邏輯

VERSION — 版本管理

requirements.txt — 附加依賴（僅開發者用）

🔄 自動更新機制

YTTOOL 會：

連線 GitHub Release

檢查最新版 tag

自動比對本地版本（VERSION）

自動下載最新版 EXE（若有更新）

自動取代舊版

自動重新啟動

使用者無需手動更新！

📁 程式結構（目錄）
## 📁 程式結構（目錄）

```
YTTOOL/
├── YTTOOL.exe                 # 主程式（給使用者）
├── models/                    # Whisper 模型資料夾
│   └── whisper-small.bin      # 模型（自動下載）
├── VERSION                    # 本地版本號
├── auto_update.py             # 自動更新模組
├── auto_model_downloader.py   # 模型下載器
├── main.py                    # 主程式邏輯（EXE 用）
├── requirements.txt           # 依賴（開發者用）
└── ...
```

✔️ 備註

EXE 會在第一次啟動時自動下載模型（約 150MB）

下載速度取決於 GitHub CDN

免安裝、免 Python、完全可攜帶（portable）
