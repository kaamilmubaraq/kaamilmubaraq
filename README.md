# Kaamil カーミル

Computer Engineering student in Japan.　(Kyushu Univeristy EECS CO28)


📍 Japan  
🌐 English · Japanese (JLPT N2)  
💼 [LinkedIn](https://www.linkedin.com/in/kaamil-hassan-216561265)

## Selected projects

### [Setload](https://setload.app): local-first workout tracker · [App Store](https://apps.apple.com/app/id6816620446)

A bilingual (EN/JA) iOS app, designed, built and shipped end to end. The source is private.

- **Mobile:** React Native (New Architecture), Expo, TypeScript, Reanimated, Skia
- **Data:** SQLite, Drizzle ORM, Zustand, local-first sync and backup
- **Backend:** FastAPI, SQLModel, PostgreSQL, Redis, Docker
- **Infra:** Cloudflare (Tunnel, Access, R2, Pages), VPS, Astro
- **Services:** Sign in with Apple, RevenueCat, StoreKit, Resend, Sentry
- **Testing and release:** Vitest, pytest, Maestro, EAS, App Store Connect API
- **i18n:** i18next (English and Japanese)

### [kitdino](https://kitdino.com): free tools that never upload your files · [Engines (open source)](https://github.com/kaamilmubaraq/kitdino-tools) · [Desktop app](https://github.com/kaamilmubaraq/kitdino-desktop)

280+ free browser tools for PDF, images, video, audio, LaTeX, developers and students, in 17 languages. Every tool
runs on the user's device, so files never leave it. Designed, built and shipped end to end.

- **Web:** Astro, React 19, TypeScript, Tailwind CSS, WebGL liquid-glass UI, installable PWA with offline support
- **In the browser:** WebAssembly (ffmpeg.wasm, a full TeX Live LaTeX compiler, OCR), pdf.js, pdf-lib, Web Workers
- **Desktop:** Tauri 2 (Rust) app for Windows and Mac, signed and notarized
- **Infra:** Cloudflare Workers and R2, GitHub Actions releases
- **Testing:** Vitest (1,100+ engine tests), Biome, browser checks on phone and desktop sizes
- **Open source:** the tool engines are public in [kitdino-tools](https://github.com/kaamilmubaraq/kitdino-tools)

### [kitdino code](https://code.kitdino.com): a free coding-interview roadmap · [Open source](https://github.com/kaamilmubaraq/kitdino-code) · [Windows and Mac app](https://github.com/kaamilmubaraq/kitdino-code/releases/latest)

A free roadmap for coding-interview practice: 450 problems across Blind 75, Core 150 and Extended 250, each with an
original write-up, hints, an explanation and solutions, plus a code runner in the browser. No accounts; progress stays
on the device. Designed, built and shipped end to end.

- **Web:** Astro, React 19, TypeScript, Tailwind CSS, React Flow roadmap, CodeMirror editor
- **In the browser:** Python (Pyodide, WebAssembly) and JavaScript run in Web Workers and are checked against each problem's examples
- **Desktop:** Tauri 2 (Rust) app for Windows and Mac, Mac build signed and notarized on GitHub Actions
- **Infra:** Cloudflare Workers static assets
- **Open source:** the roadmap engine, problem statements and runner harness are in [kitdino-tools](https://github.com/kaamilmubaraq/kitdino-tools)
- **Coming soon:** the remaining problems and company-tagged question lists

### [GoTranslate](https://github.com/kaamilmubaraq/GoTranslate)

An open-source Japanese document OCR, translation and vocabulary workspace. The base version was first built in 2022.

- **Pipeline:** PDF/image upload → embedded text (PyMuPDF) or OCR (PaddleOCR, YomiToku, OpenCV) → tokenisation (fugashi/UniDic, jaconv) → dictionary and JLPT tags (JMdict via jamdict) → translation into 6 languages (deep-translator) → side-by-side review and Word export
- **Stack:** React 19, FastAPI, Python 3.11, Docker
- **Testing:** pytest, Jest
- Deployed on [Hugging Face Spaces](https://huggingface.co/spaces/codekmh/GoTranslate)


## Experience

### Software engineering internship

- Developed an internal feature using an open-source local LLM.
- Built an end-to-end RFID tracking system with .NET, SQL Server, and a web interface.
- Implemented session-based deduplication, automatic reconnection, graceful shutdown,
  and continuous operation.
- Created a WinForms RFID simulator for reproducible testing.
- Contributed search and history features using ASP.NET Core Razor Pages and JavaScript.

### Infrastructure engineering internship

- Benchmarked virtualization environments using QEMU, KVM, and virtio.

### Hackathon · First place

- Built a career-support product in a four-day team hackathon.
- Used React, FastAPI, and PostgreSQL.
- Received first place and the grand prize.

## Education

**Computer Engineering** (B.Eng., in progress), after a degree in Information Engineering

## Technical skills

**Languages:** Python, TypeScript, JavaScript, Dart, C, C++, C#  
**Frontend:** React, React Native, Expo, Flutter, HTML, CSS  
**Backend:** FastAPI, ASP.NET Core, SQLModel  
**Data:** PostgreSQL, Redis, SQL Server, SQLite, NumPy, Jupyter  
**Infrastructure:** Docker, Docker Compose, Caddy, GitHub Actions, Linux  
**Other:** OCR, time-series forecasting, WebSockets, REST APIs

## Languages and certifications

- TOEIC: 980/990
- Japanese Language Proficiency Test: N2
- English and Japanese
- DL Basic — Matsuo Lab
- CS50x and CS50AI — Harvard University

---

# 日本語

日本の大学で計算機工学を学びながら、フルスタックおよびAI応用
プロダクトを開発しています。

バックエンド開発、機械学習の応用、開発者向けツール、安定したシステム設計に
関心があります。アイデアの整理から実装、テスト、ドキュメント作成、
デプロイまで一貫して取り組んでいます。

📍 日本  
🌐 英語・日本語（JLPT N2）  
💼 [LinkedIn](https://www.linkedin.com/in/kaamil-hassan-216561265)

## 主なプロジェクト

### [Setload](https://setload.app)：ローカルファーストの筋トレ記録アプリ · [App Store](https://apps.apple.com/app/id6816620446)

英語・日本語対応のiOSアプリ。設計から開発、App Storeでのリリースまで一貫して担当。ソースコードは非公開。

- **モバイル：** React Native（New Architecture）、Expo、TypeScript、Reanimated、Skia
- **データ：** SQLite、Drizzle ORM、Zustand、ローカルファーストの同期・バックアップ
- **バックエンド：** FastAPI、SQLModel、PostgreSQL、Redis、Docker
- **インフラ：** Cloudflare（Tunnel、Access、R2、Pages）、VPS、Astro
- **サービス：** Sign in with Apple、RevenueCat、StoreKit、Resend、Sentry
- **テスト・リリース：** Vitest、pytest、Maestro、EAS、App Store Connect API
- **多言語対応：** i18next（英語・日本語）

### [kitdino](https://kitdino.com)：ファイルをアップロードしない無料ツール集 · [エンジン（オープンソース）](https://github.com/kaamilmubaraq/kitdino-tools) · [デスクトップアプリ](https://github.com/kaamilmubaraq/kitdino-desktop)

PDF・画像・動画・音声・LaTeX・開発者向け・学生向けなど、280以上の無料ブラウザツールを17言語で提供。すべての処理が
端末内で完結し、ファイルが外部に送信されることはありません。設計から開発、公開まで一貫して担当。

- **Web：** Astro、React 19、TypeScript、Tailwind CSS、WebGLのリキッドグラスUI、オフライン対応のPWA
- **ブラウザ内処理：** WebAssembly（ffmpeg.wasm、TeX LiveによるLaTeXコンパイラ、OCR）、pdf.js、pdf-lib、Web Worker
- **デスクトップ：** Tauri 2（Rust）によるWindows・Mac版（署名・公証済み）
- **インフラ：** Cloudflare Workers・R2、GitHub Actionsによるリリース
- **テスト：** Vitest（1,100件以上のエンジンテスト）、Biome、スマートフォン・PCサイズでのブラウザ確認
- **オープンソース：** ツールのエンジンを[kitdino-tools](https://github.com/kaamilmubaraq/kitdino-tools)で公開

### [kitdino code](https://code.kitdino.com)：無料のコーディング面接対策ロードマップ · [オープンソース](https://github.com/kaamilmubaraq/kitdino-code) · [Windows・Macアプリ](https://github.com/kaamilmubaraq/kitdino-code/releases/latest)

Blind 75・Core 150・Extended 250の450問を、独自に書いた問題文・ヒント・解説・解答とブラウザ上のコード実行環境つきで
提供する無料の学習ロードマップ。アカウント不要で、進捗は端末内にだけ保存されます。設計から開発、公開まで一貫して担当。

- **Web：** Astro、React 19、TypeScript、Tailwind CSS、React Flowによるロードマップ、CodeMirrorエディタ
- **ブラウザ内実行：** Python（Pyodide、WebAssembly）とJavaScriptをWeb Workerで実行し、各問題の例で判定
- **デスクトップ：** Tauri 2（Rust）によるWindows・Macアプリ。MacはGitHub Actionsで署名・公証
- **インフラ：** Cloudflare Workers（静的アセット）
- **オープンソース：** ロードマップエンジン・問題文・実行ハーネスは[kitdino-tools](https://github.com/kaamilmubaraq/kitdino-tools)で公開
- **近日公開：** 残りの問題と企業別の出題リスト

### [GoTranslate](https://github.com/kaamilmubaraq/GoTranslate)

日本語文書のOCR・翻訳・語彙分析を行うオープンソースWebアプリです。2022年に基礎部分を開発しました。

- **処理の流れ：** PDF・画像のアップロード → 埋め込みテキスト抽出（PyMuPDF）またはOCR（PaddleOCR、YomiToku、OpenCV）→ 形態素解析（fugashi/UniDic、jaconv）→ 辞書・JLPTレベル付与（jamdict/JMdict）→ 6言語への翻訳（deep-translator）→ 原文・翻訳文の比較表示とWord出力
- **技術スタック：** React 19、FastAPI、Python 3.11、Docker
- **テスト：** pytest、Jest
- [Hugging Face Spaces](https://huggingface.co/spaces/codekmh/GoTranslate)で公開中。


## 経験

### ソフトウェアエンジニア インターン

- オープンソースのローカルLLMを用いた社内向け機能を開発。
- .NET、SQL Server、Web UIによるRFID追跡システムを構築。
- 重複排除、自動再接続、正常終了処理、継続運用の仕組みを実装。
- 再現性の高いテストを行うためのWinForms RFIDシミュレータを開発。
- ASP.NET Core Razor PagesとJavaScriptによる検索機能を実装。

### インフラエンジニア インターン

- QEMU、KVM、virtioを使用した仮想化環境の性能測定を実施。

### ハッカソン・最優秀賞

- 4日間のチーム開発でキャリア支援プロダクトを開発。
- React、FastAPI、PostgreSQLを使用。
- 最優秀賞・1位を受賞。

## 学歴

**計算機工学**（学士課程在学中）、情報工学を修了

## 技術

**言語：** Python、TypeScript、JavaScript、Dart、C、C++、C#  
**フロントエンド：** React、React Native、Expo、Flutter、HTML、CSS  
**バックエンド：** FastAPI、ASP.NET Core、SQLModel  
**データ：** PostgreSQL、Redis、SQL Server、SQLite、NumPy、Jupyter  
**インフラ：** Docker、Docker Compose、Caddy、GitHub Actions、Linux  
**その他：** OCR、時系列予測、WebSocket、REST API

## 語学・資格

- TOEIC：980/990
- 日本語能力試験：N2
- 使用言語：英語、日本語
- DL Basic — 松尾研究室
- CS50x・CS50AI — Harvard University
