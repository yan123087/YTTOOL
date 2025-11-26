📘 YTTOOL – YouTube → SRT 自動生成工具

🎧 Whisper / Argos / Auto-Update / Fully Portable EXE

🌟 功能特色（Features）

YTTOOL 是一款全自動 YouTube 語音轉字幕工具，可將 YouTube 影片的語音下載、轉文字、翻譯、輸出 SRT 字幕，全流程自動化，無需額外安裝環境或 Python。

✔ 直接下載 YouTube 聲音並自動轉文字（Whisper）
✔ Zero-setup：第一次啟動自動下載 Whisper 模型
✔ 支援 small 模型 → 高速 / 高準確率
✔ Argos Translate 自動安裝（中翻英 / 英翻中）
✔ 自動偵測更新版本，支援 EXE 自動更新功能
✔ 支援多語字幕輸出：原文 + 繁體中文（雙語 SRT）
✔ 全部功能皆 Portable，無需安裝、無需命令列、即開即用

🚀 快速開始（Quick Start）
1️⃣ 下載最新版本

👉 https://github.com/yan123087/YTTOOL/releases/latest

下載：YTTOOL.exe

2️⃣ 執行 EXE

首次執行時會自動進行：

自動建立設定資料夾

自動下載 Whisper small 模型

自動安裝 Argos 翻譯模型

自動建立更新資訊（VERSION）

整個過程自動完成，不需任何指令或操作。

🎯 使用方式（How to Use）
1. 貼上 YouTube 影片連結

支援格式：

https://www.youtube.com/watch?v=xxxx
https://youtu.be/xxxx

2. 選擇處理模式

Whisper 聲音辨識

Argos 翻譯（可選）

輸出雙語字幕（可選）

3. 生成 SRT 字幕

輸出：

output_original.srt → 原文字幕

output_zh.srt → 翻譯後字幕

output_dual.srt → 雙語字幕（原文 + 中文）

🧠 系統架構（Architecture Overview）
📦 YTTOOL.exe
 ┣ 📁 models/
 ┃   ┗ whisper-small.bin  ← 自動下載
 ┣ auto_model_downloader.py
 ┣ auto_update.py
 ┣ main.py
 ┣ VERSION
 ┗ requirements.txt

核心模組說明
模組	功能
Whisper	語音辨識、文字輸出
Argos Translate	自動翻譯模組
Auto-Update	偵測 GitHub 最新 Release，自動更新
Model Downloader	Whisper 模型自動下載器
Video Downloader	下載 YouTube 聲音串流
🔄 自動更新機制（Auto-Update System）

YTTOOL 在啟動時會做：

向 GitHub API 查詢最新版本（tag）

與本地 VERSION 檔案比對

若有新版本：

自動下載新版 EXE

自動覆蓋舊版

自動重新啟動

使用者完全無需操作！

💬 支援語言（Language Support）
Whisper（辨識）

✔ English
✔ 中文（含台灣腔）
✔ 日文
✔ 韓文
✔ 多國語音

Argos（翻譯）

✔ English ↔ Chinese
✔ 可自行擴充更多語言包

🖥️ 系統需求（Requirements）
項目	需求
作業系統	Windows 10 / 11
記憶體	建議 8 GB 以上
網路	需能下載模型與更新
執行環境	無需 Python、完全 Portable
📦 下載 EXE（Releases）

👉 https://github.com/yan123087/YTTOOL/releases/latest

📝 Roadmap

 GUI 圖形介面

 Batch 多影片處理

 自動語言偵測

 ASS 特效字幕輸出

 Whisper medium / large 支援

📜 License

MIT License
