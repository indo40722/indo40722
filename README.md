# こんにちは、印藤旭弘（Akihiro Indo）です 👋

HAL大阪 Web開発専攻｜2028年卒予定｜Webエンジニア志望

使う人から考え、動くものをつくる。
Webアプリケーションを中心に、3D表現・画像認識・リアルタイム通信・物理出力を組み合わせたプロダクトの企画、設計、開発、検証に取り組んでいます。

[![Portfolio](https://img.shields.io/badge/Portfolio-制作作品を見る-2563EB?style=for-the-badge)](https://indo40722.github.io/portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-indo40722-181717?style=for-the-badge&logo=github)](https://github.com/indo40722)

## 🙋 About

高校時代の演劇部での経験をきっかけに、舞台の準備や運営で感じた不便をデジタルで解決したいと考え、Web開発を学び始めました。

技術を使うこと自体ではなく、何を解決するための技術かを考え、複数の実現方法を比較しながら、利用者に伝わる体験を形にすることを大切にしています。

## 🛠 Technologies

制作・検証で使用した技術を用途別に整理しています。チーム全体で使用した技術も含みます。本人の担当範囲は各作品に記載しています。

| 分野 | 使用技術・経験 |
| --- | --- |
| フロントエンド | HTML / CSS / JavaScript / TypeScript / React / Next.js / Vite / Tailwind CSS |
| バックエンド・API | Python / Flask / FastAPI / Pydantic / Node.js / Socket.IO / Google Places API |
| データベース・認証 | SQL / MySQL / MariaDB / Supabase / RLS / DB設計 |
| 3D・物理出力 | Three.js / Manifold / PDF.js / STL / 3MF / 2D Canvas |
| 画像処理・認識 | OpenCV / MediaPipe / Pillow / NumPy |
| 設計・品質管理 | Git / GitHub / Playwright / GitHub Actions / 仕様書 / テスト設計 |

## 🚀 制作物

### Perspective Ads — 技育展2026

**🏆 SHIFT賞（スポンサー賞）｜個人制作**

見る人が少し横に動くと、広告の奥に隠れた情報を発見できるインタラクティブ広告のプロトタイプ。

Webカメラによる視点推定とOff-Axis Projectionを用いて、Three.js上の仮想空間の見え方をリアルタイムに変化させます。QRコードを発見してデモ特典を受け取り、店側で利用確認できる仕組みも試作しています。

- **担当：** 企画・設計・実装・発表まで一人で担当
- **技術：** Python / OpenCV / MediaPipe / FastAPI / Socket.IO / Three.js

[GitHub](https://github.com/indo40722/Perspective-Ads) ｜ [作品詳細](https://indo40722.github.io/portfolio/#/works/perspective-ads)

### omoi — Tornado 2026

**🏆 NTTレゾナントテクノロジー賞｜チーム制作**

複数の写真に残った一つの思い出を、日常に飾れる立体レイヤーアートへ再構成するプロダクト。画面上で3Dプレビューや調整を行い、物理作品として出力します。

- **担当：** 物理出力エンジン、3Dプリント用データ変換
- **実装：** 画像の透明度から輪郭を抽出し、支持部品・番号付き台座のSTLと、写真印刷用PDF・JPEGを生成
- **担当技術：** Python / FastAPI / Pydantic / Pillow / NumPy / STL
- **チーム構成：** React / TypeScript / Three.js / Firebase など

[Live Demo](https://omoi-506412.web.app/) ｜ [作品詳細](https://indo40722.github.io/portfolio/#/works/omoi)

### 舞台模型ビルダー — 技育博2026 Vol.2

**技育博2026 Vol.2 出展｜個人制作**

平台・階段・手すりなどの舞台部材をブラウザで組み合わせ、3D配置、平面図、3Dプリント用データへつなぐツール。

35種類の定型部品を実寸mmで管理し、3D表示・2D平面図・物理出力が共通の配置データを参照する構成を採用しています。STL / 3MF / A3平面図PDFの出力、クラウド保存、配置チェックなどに対応します。

- **担当：** 個人開発・企画・設計・実装
- **技術：** JavaScript / HTML/CSS / Vite / Three.js / Python / Supabase / PDF.js / Manifold / Playwright

[Live Demo](https://butai-model-builder-2026.vercel.app) ｜ [作品詳細](https://indo40722.github.io/portfolio/#/works/stage-builder)

### VCL / Virtual Chemistry Lab

**🏆 HAL EVENT WEEK 金賞｜4人チーム・リーダー**

実際の薬品を使わず、注ぐ・混ぜる・反応を見るといった化学実験の流れをWeb上で体験できる学習システム。

画像認識、マーカー、マイコンなどの入力方式を検証し、操作感・安定性・実装可能性を比較してJoy-Conを採用しました。Node.jsからSocket.IOを通じて3D実験画面へ入力を連携します。

- **担当：** チーム進行、仕様整理、技術選定、入力方式の検証、画面体験・フロントエンド、Joy-Con連携
- **技術：** JavaScript / Node.js / Socket.IO / Three.js / Joy-Con
- **成果：** 展示では150名弱が投票・評価し、学内コンテストで金賞を受賞

[公開ケーススタディ](https://github.com/indo40722/vcl-case-study) ｜ [Joy-Con入力の検証資料](https://github.com/indo40722/joycon-web-input-demo) ｜ [作品詳細](https://indo40722.github.io/portfolio/#/works/vcl)

<details>
<summary>作品画像を見る</summary>

![VCLの概要画像](assets/vcl-overview.png)

</details>

### Hoppy

**🏆 Webシステム学内コンペ 銀賞｜4人チーム・7か月**

カメラやアウトドア用品、楽器などの趣味道具を貸し借りできるWebサービス。レンタルだけでなく、投稿やQ&A、サポートを通じて趣味を始める前の不安を減らすことを目指しました。

- **担当：** 企画立案・資料作成・発表、投稿・画像投稿・いいね・コメント・Q&A・フォロー・お問い合わせ・FAQ・利用ガイドの実装
- **技術：** Python / Flask / HTML / CSS / JavaScript / MySQL / MariaDB
- **制作規模：** チーム合計1044時間

[作品詳細・発表資料](https://indo40722.github.io/portfolio/#/works/hoppy)

<details>
<summary>作品画像を見る</summary>

![Hoppyの概要画像](assets/hoppy-overview.png)

</details>

### Tea Bridge / T3 — テラッカソン10th

**🏆 個人賞・チーム賞｜チーム制作**

日本茶農家と海外の買い手をつなぐWebプロトタイプ。抹茶の試飲、品質評価、サンプル依頼、商談までの流れを画面上で扱います。

個人発表後に採択されたチーム案へ合流し、茶の流通・輸出支援・競合の調査から、営業候補の整理とWebプロトタイプ制作まで取り組みました。

- **担当：** 流通・競合調査、営業先候補整理、商談管理画面の制作
- **技術・ツール：** Next.js / React / TypeScript / Tailwind CSS / Google Places API / Codex

[作品詳細](https://indo40722.github.io/portfolio/#/works/t3-tea-bridge)

### 学生データ分析AWARD 2025

**🏆 準優勝｜初対面の3人チーム**

1泊2日の合宿型コンテストで、豊島区の2040年問題を分析し、防災と定住に関する提案をまとめました。

- **担当：** 資料・オープンデータの読み込み、論点整理、解決策の方向性、発表構成
- **使用ツール：** ChatGPT / Claude Code / NotebookLM
- **成果：** 準優勝、TECH PLAYインタビュー掲載

[インタビュー記事](https://techplay.jp/column/2101) ｜ [作品詳細](https://indo40722.github.io/portfolio/#/works/data-award)

## 🌐 その他の公開リポジトリ

| プロジェクト | 概要 | 技術 |
| --- | --- | --- |
| [Portfolio](https://github.com/indo40722/portfolio) | 自作ポートフォリオサイト、GitHub Pagesへの自動デプロイ | React / TypeScript / Vite / GitHub Actions |
| [Joy-Con Web Input Demo](https://github.com/indo40722/joycon-web-input-demo) | VCLのJoy-Con入力とWeb実験画面の公開用仕様・検証資料 | JavaScript / Node.js / Socket.IO / Three.js |

## 🏆 Awards

| 日付 | コンテスト・イベント | 受賞 | 作品 |
| --- | --- | --- | --- |
| 2026.11.28 | 技育展2026 決勝大会 | SHIFT賞（スポンサー賞） | Perspective Ads |
| 2026.09 | Tornado 2026 | NTTレゾナントテクノロジー賞（チーム） | omoi |
| 2026.08.26–28 | メディアリンク株式会社 3daysインターンシップ内ハッカソン | チーム1位 | Voice × AI 音声要約アプリ |
| 2026.05.30–31 | テラッカソン10th / kakeruXテーマ | 個人賞 | Tea Bridge |
| 2026.05.30–31 | テラッカソン10th / kakeruXテーマ | チーム賞 | Tea Bridge / T3 |
| 2026.03.16 | Webシステム学内コンペ | 銀賞 | Hoppy |
| 2026.03.10 | HAL EVENT WEEK | 金賞 | VCL |
| 2026.03.07–08 | 学生データ分析AWARD 2025 | 準優勝 | 豊島区の2040年問題 |
| 2025.10.15 | プロトタイプ開発 | 銅賞 | VCL プロトタイプ |
| 2025.03.10 | HAL EVENT WEEK | 技術力賞 | Halter |
| 2024.10.07 | アーティストサイトデザイン学内コンペ | 独創力賞 | アーティストサイトデザイン |

## 📚 資格・検定

主な資格・検定：

- AWS Certified AI Practitioner
- Google Cloud Digital Leader
- AZ-900: Microsoft Azure Fundamentals
- ウェブデザイン技能検定 3級
- Webデザイナー検定 エキスパート / ベーシック
- Python3エンジニア認定基礎試験
- 基本情報技術者試験 科目A免除試験 合格

[資格・検定の一覧](https://indo40722.github.io/portfolio/#certifications)

## 💡 Focus

- 使う人の迷いから考え、目的に合う技術を選ぶ
- 複数の案を検証し、選定理由を言語化する
- チームで判断理由を共有し、進め方を整える
- ただ動くだけでなく、ユーザーに伝わる体験にする

詳しい制作背景、設計判断、画面、実績は[ポートフォリオ](https://indo40722.github.io/portfolio/)にまとめています。
