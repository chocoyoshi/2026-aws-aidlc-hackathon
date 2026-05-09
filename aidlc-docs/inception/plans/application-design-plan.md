# Application Design Plan — ユルメシ / YuruMeshi

## 0. Overview

本プランは Application Design ステージの作業手順書です。Part 1（Planning）として §1 の質問に回答頂き、確定後に §2 のアーティファクト生成（Part 2）を実行します。

### 前提（要件文書 / ストーリー / 実行プランから既に確定済み）
- フロントエンド: **iOS のみ**（Swift / SwiftUI）
- バックエンド: **AWS** 上で稼働（NFR-12）
- AI オーケストレーション: **Amazon Bedrock Agents** 中心（NFR-13）
- データソース: Bedrock Agents が **Google Places API** と **Web 検索** をツールとして両方持つハイブリッド構成（NFR-13）
- セキュリティ: PoC 性質に合わせ最小限（プライバシー要件は NFR-08, NFR-09 で確保）
- 主要ユースケース: 13 ユーザーストーリー（5 ジャーニー章）

---

## 1. Methodology — 設計の方針

各 `[Answer]:` タグの後に英字（A〜X）で回答してください。

### Question 1: コンポーネント粒度

書類審査向けに、Application Design でいくつのコンポーネントに分けるかが Unit 数に直結します。

A) **粗め（5〜7 components）**: 提案エンジン / 罠エンジン / 履歴 / プロフィール / 認証 など機能群レベル。書類が読みやすい (Recommended)
B) **標準（8〜12 components）**: 機能群を細分化、各責務が明確
C) **細かめ（13〜17 components）**: 各サブ機能を独立コンポーネント化、Unit との対応が緻密だが書類は重くなる
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 2: API 通信方式（iOS ↔ バックエンド）

A) **REST API Gateway + Lambda**: AWS で最も標準的、実装コストが低い (Recommended)
B) **AppSync（GraphQL）**: クエリ柔軟性が高い、リアルタイム購読も可能。ただし学習コストやや高
C) **Lambda Function URL（直接呼び出し）**: API Gateway なしで Lambda にアクセス。最もシンプルだが拡張性に乏しい
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 3: 認証方式

A) **Amazon Cognito（Sign in with Apple Federation）**: 標準的、トークン管理を AWS にまかせられる (Recommended)
B) **Apple Sign In + 自前 JWT 発行（Lambda）**: Cognito を使わず軽量化、ただし JWT 管理を自分で書く
C) **匿名認証（デモ用、認証なし）**: ハッカソン MVP 限定の超簡易構成
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 4: データストア戦略

A) **DynamoDB 一本**: ユーザー / プロフィール / 履歴 / 提案キャッシュ / 罠状態 すべて DDB に集約。実装速度が最速 (Recommended)
B) **DynamoDB + S3 ハイブリッド**: hot data は DDB、写真メタや週次集計のような cold data は S3
C) **Aurora Serverless v2（PostgreSQL）+ DDB（キャッシュのみ）**: リレーショナルで Joins しやすい、ただし運用コスト増
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 5: 写真からの栄養推定の実装

A) **Bedrock マルチモーダル モデル直叩き（例: Claude Sonnet 4.6 vision）**: 写真を直接モデルに渡し、料理判定 + 栄養推定を 1 回の推論で行う。実装最軽量 (Recommended)
B) **Amazon Rekognition で料理ラベル検出 → Bedrock で栄養推定**: 2 段階だが各段で精度を制御できる
C) **専用ファインチューンモデル + Bedrock 補正**: 精度最高、ただしハッカソン期間では不可能
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 6: 事前計算（Pre-compute）の駆動方式

NFR-01a（1 秒以内の初期表示）を実現する事前計算の起動方式です。

A) **EventBridge スケジューラ + Lambda（前夜・朝の定時バッチ）**: 安定、シンプル、コスト計算しやすい (Recommended)
B) **iOS バックグラウンドリフレッシュ → API Gateway → Lambda**: ユーザー固有のタイミングで起動可能、ただし iOS 側実装が必要
C) **両方ハイブリッド**: 定時バッチを基盤に、必要時に iOS 側からも起動可能
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## 2. Generation Steps — Part 2 で実行するチェックリスト

承認後に Part 2 で実行する作業です。

### 2.1 Components 定義
- [x] `aidlc-docs/inception/application-design/components.md` を作成
- [x] 確定したコンポーネント粒度（Q1 回答）に基づき、各コンポーネントの「名前 / 目的 / 主要責務 / インターフェース」を定義
- [x] iOS フロントエンドの主要 View / Module も含める
- [x] AWS バックエンドの Lambda / Bedrock Agent / DDB / 外部 API 連携を明示

### 2.2 Component Methods
- [x] `aidlc-docs/inception/application-design/component-methods.md` を作成
- [x] 各コンポーネントの主要メソッド署名（input / output 型）
- [x] 詳細な業務ロジックは Functional Design（Construction Phase）で書くため、ここでは契約レベルにとどめる

### 2.3 Services 定義
- [x] `aidlc-docs/inception/application-design/services.md` を作成
- [x] サービス境界（提案サービス / 履歴サービス / プロフィールサービス / 罠サービス etc.）
- [x] サービス間の orchestration パターン（Bedrock Agent がどう各サービスを呼び分けるか）

### 2.4 Component Dependency
- [x] `aidlc-docs/inception/application-design/component-dependency.md` を作成
- [x] 依存関係マトリクスと Mermaid 図
- [x] データフロー図（リクエスト時、事前計算時、写真記録時）
- [x] 通信パターン（同期 / 非同期 / イベント駆動）

### 2.5 統合ドキュメント
- [x] `aidlc-docs/inception/application-design/application-design.md` を作成
- [x] 上記 4 ファイルを 1 つに統合した、書類審査用のメインドキュメント
- [x] 評価軸 3 軸（ビジネス意図 / Unit分解 / 創造性とテーマ適合性）への貢献マッピングを末尾に追記

### 2.6 整合性チェック
- [x] 要件文書 §4〜§5（FR / NFR）すべてのコンポーネントへのマッピング
- [x] User Stories（13 件）すべてのコンポーネントへのマッピング
- [x] aidlc-state.md の Stage Progress を更新

---

## 3. Decision Records (Part 1 で確定する内容)

| 項目 | 確定内容 |
|---|---|
| コンポーネント粒度 | **A: 粗め 5〜7 components**（実際は 6 components として確定） |
| API 通信方式 | **A: REST API Gateway + Lambda** |
| 認証方式 | **A: Amazon Cognito + Sign in with Apple Federation** |
| データストア戦略 | **A: DynamoDB 一本**（User / History / Cache / TrapState の 4 テーブル） |
| 写真栄養推定の実装 | **A: Bedrock マルチモーダル直叩き**（Claude Sonnet 4.6 vision） |
| 事前計算駆動 | **A: EventBridge スケジューラ + Lambda 定時バッチ**（前夜 22:00 / 朝 7:00 / 昼直前 11:00 / 夕方 17:00） |

---

**回答お願いします**: Q1〜Q6 すべての `[Answer]:` タグに記入してください。完了したら「done」と教えてください。回答を確認次第、矛盾・曖昧さがあれば追加質問、なければ Part 2 Generation の承認待ちに移ります。
