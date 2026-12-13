# TechCat

Python / Django で Web アプリケーションを開発しています。

大手ゲームメーカーで **Python によるテスト自動化ツールの開発** に従事するなかで、
利用者に直接価値を届けられる Web 開発に取り組みたいと考えるようになりました。
現在は Django を中心に、設計の意図を説明できるアプリケーション作りを続けています。
理系修士で培った知見を活かした **データ可視化・業務効率化ツールの開発** も経験しています。

🔗 **ポートフォリオサイト: https://portfolio-site-ebvx.onrender.com**

---

## 制作した Web アプリケーション

| アプリ | 概要 | 主な技術 | リンク |
|---|---|---|---|
| **TaskSync** | 複数ユーザーの操作を WebSocket で即時同期するチーム向けタスク管理アプリ。AWS 上で運用 | Django REST Framework / Django Channels / React / PostgreSQL / AWS (CloudFront・S3・ALB・EC2・RDS) / Docker | [デモ](https://task-sync.com) ・ [コード](https://github.com/TechCat-Hello/realtime-task-app) |
| **Inventory Manager** | 備品の貸出・返却と履歴を管理する業務支援アプリ。1個ずつの部分返却に対応 | Django / PostgreSQL / Chart.js / WeasyPrint / Docker | [デモ](https://inventory-app-x0qh.onrender.com) ・ [コード](https://github.com/TechCat-Hello/inventory-app) |
| **quake_viz** | USGS の API から取得した地震データを、都道府県・年・マグニチュードで絞り込んで地図に表示 | Django / PostgreSQL / Leaflet.js | [デモ](https://quake-viz.onrender.com/login/) ・ [コード](https://github.com/TechCat-Hello/quake_viz) |
| **co2_viz** | World Bank の公開データから国別の CO₂ 排出量を可視化 | Django / pandas / matplotlib / PostgreSQL | [デモ](https://co2-viz-b6d8014c247d.herokuapp.com) ・ [コード](https://github.com/TechCat-Hello/co2_viz) |
| **ポートフォリオサイト** | 上記4本をまとめた紹介サイト | Django / Bootstrap / WhiteNoise | [デモ](https://portfolio-site-ebvx.onrender.com) ・ [コード](https://github.com/TechCat-Hello/portfolio-site) |
| **python-selenium-portfolio** | Selenium によるテスト自動化の実装例。CSV / Excel / JSON のデータ駆動テストと HTML レポート出力 | Python / Selenium / pytest | [コード](https://github.com/TechCat-Hello/python-selenium-portfolio) |

デモ用のログイン情報は、各リポジトリの README に記載しています。

## 取り組んでいること

- **設計の理由を説明できること**: 在庫数を保存せず貸出・返却のイベントから計算する、地震の都道府県判定を矩形から境界ポリゴンに置き換えるなど、選んだ理由を各リポジトリの README に記録しています
- **自動テストと CI**: 全アプリで GitHub Actions を使い、push と Pull Request のたびにテストを実行しています。排他制御のテストなど、本番と同じ PostgreSQL 上で動かす必要があるものはその環境で検証しています
- **公開前提の運用**: 本番設定のセキュリティ確認、依存パッケージの更新、デモアカウントの範囲を限定した公開を継続しています

## 技術スタック

| 分類 | 内容 |
|---|---|
| 言語 | Python / JavaScript / HTML / CSS / Fortran / VBA |
| フレームワーク | Django / Django REST Framework / Django Channels / React |
| フロントエンド | Bootstrap / Material-UI / Leaflet.js / Chart.js |
| データベース | PostgreSQL / SQLite |
| インフラ・クラウド | AWS (CloudFront・S3・ALB・EC2・RDS) / Render / Heroku / Docker |
| テスト・CI | pytest / Django テストフレームワーク / GitHub Actions / Selenium / Jenkins |
| データ処理・可視化 | pandas / numpy / matplotlib / GMT |
| その他 | Git / Linux (Ubuntu) / Bash / Markdown |

## 保有資格

- **Python**: Python3エンジニア認定基礎試験 / データ分析試験 / 実践試験、PythonZen&PEP8検定試験、Pythonとネットワークの自動化基礎検定
- **AWS**: Cloud Practitioner (CCP) / Solutions Architect – Associate (SAA) / Developer – Associate (DVA) / CloudOps Engineer – Associate (SOA)
- **情報処理・インフラ**: 基本情報技術者 / LPIC1

## お問い合わせ

ポートフォリオサイトの [お問い合わせフォーム](https://portfolio-site-ebvx.onrender.com/contact/) からご連絡いただけます。
