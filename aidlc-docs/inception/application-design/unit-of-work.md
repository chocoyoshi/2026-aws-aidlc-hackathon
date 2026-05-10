# Unit of Work — ユルメシ / YuruMeshi

## 0. 決定サマリー

Unit of Work Plan で確定した方針:

| 項目 | 決定 |
|---|---|
| Unit 分解戦略 | **A: コンポーネント駆動**（C1〜C6 を 5 Unit に再編） |
| Unit 数 | **A: 5 Units** |
| Inter-Unit Communication | **C: ハイブリッド**（同期基本、写真分析と事前計算は非同期） |
| Code Organization | **A: Monorepo**（packages/ 以下に Unit を配置） |
| Team Ownership Pattern | **C: フリースタイル**（Unit 所有権を固定せず、タスクベースで取り合う） |

---

## 1. Unit 一覧（5 Units）

| ID | Unit 名 | 含むコンポーネント | 含むサービス | デプロイ単位 |
|---|---|---|---|---|
| **U1** | iOS フロントエンド | C1 | （UI、サービス層は持たない） | iOS App Bundle |
| **U2** | BFF / API ゲートウェイ | C2 | S1, S2, S3 のエッジ層 | Lambda + API Gateway |
| **U3** | 提案エージェント + ツール群 | C3 | S1 中核, S4, S5 | Bedrock Agent + Lambda Action Groups |
| **U4** | バックグラウンドワーカー | C4, C5 | S6 全体, S2 (写真) | EventBridge + Lambda |
| **U5** | データ・認証基盤 | C6 | S7 全体, 永続化 | DynamoDB + Cognito (CDK or Terraform で IaC 管理) |

---

## 2. 各 Unit の詳細

### U1: iOS フロントエンド

#### 範囲
- C1 iOS アプリ全体
- ユーザーが触れる唯一の UI
- 認証 SDK（AWS Amplify Auth）統合

#### 主要責務
- 0 秒提案表示（NFR-01a 達成のクライアント側）
- AI 追加提案の受信表示（暫定提案を残したまま追加カード）
- 追加チャット入力 UI
- モード切替 UI
- 写真撮影 UI とアップロード
- ナビアプリ起動
- 週次バランス可視化
- オンボーディング UI（最小限：アレルゲン + モード）
- プロフィール画面（後付け編集可能）

#### 主要技術
- Swift 5.x / SwiftUI
- AWS Amplify Auth（Cognito 連携）
- CoreLocation（位置情報、使用中のみ取得）
- AVFoundation（カメラ）
- URLSession（REST API クライアント）

#### 担当ストーリー
US-01, US-02, US-03（クライアント側）, US-05（UI）, US-06（UI）, US-08, US-11（UI）, US-12（UI）, US-13（UI）

#### 外部依存
- U2 BFF への REST 呼び出し
- U5 経由の Cognito（Amplify SDK 経由）

---

### U2: BFF / API ゲートウェイ

#### 範囲
- C2 API Gateway + Lambda BFF
- 各 REST エンドポイントの実装
- 認証検証（Cognito Authorizer 構成）
- 外部 API 障害時のフォールバック

#### 主要責務
- REST 受け口（提案 / プロフィール / 履歴 / 写真 / モード / 削除）
- Cognito トークン検証
- リクエスト振り分け（即時提案 / パーソナライズ提案 / 写真分析）
- DynamoDB CRUD（プロフィール / 履歴 / モード / Cache）
- エラーハンドリングとフォールバック（NFR-04）

#### 主要技術
- API Gateway（REST API、Cognito Authorizer）
- Lambda（Node.js 20.x または Python 3.12）
- AWS SDK for JavaScript / Python

#### 担当ストーリー（API 側）
US-01（オンボーディング書き込み）, US-02, US-03, US-05, US-06, US-08（提案確定）, US-12（写真受け）, US-13

#### 外部依存
- U3 提案エージェント（Bedrock Invoke）
- U4 写真分析（Lambda Invoke）
- U5 DynamoDB / Cognito

---

### U3: 提案エージェント + ツール群

#### 範囲
- C3 Bedrock Agent 本体
- Action Groups（PlaceSearch / WebSearch / UserContext / NutritionCalc / TrapJudge）
- アレルギー除外フィルタ（後段ルールベース）
- 選定理由生成（30 字以内）

#### 主要責務
- 提案組み立てオーケストレーション
- 罠判定（連続ヘルシー検知 + イベント連動 + チートデー枠）
- 栄養計算（モード閾値考慮）
- アレルギー除外 100% 保証（NFR-06）
- 透明性データ生成（forecastBalanceImpact）

#### 業務不変条件（PBT 主要適用箇所）
- アレルゲン除外: False Negative ゼロ（NFR-06）
- モード閾値: 修行 < やさしめ（FR-11）
- 栄養計算: 線形性 / 範囲制約（NFR-10, NFR-11）
- 罠発動条件: チートデー枠を超えない（FR-14）

#### 主要技術
- Bedrock Agent（Claude Sonnet 4.6 ベース）
- Action Groups（OpenAPI Schema 定義）
- 各ツール: Lambda（Python 3.12 推奨）
- PBT フレームワーク: Hypothesis（Python）

#### 担当ストーリー
US-04 中核, US-05, US-06（栄養 + 提案側）, US-07, US-09, US-10, US-11

---

### U4: バックグラウンドワーカー

#### 範囲
- C4 事前計算ジョブ（EventBridge + Lambda）
- C5 写真分析ジョブ（Lambda + Bedrock マルチモーダル）

#### 主要責務
- **事前計算 (S6)**: 定時バッチ（前夜 22:00 / 朝 7:00 / 昼直前 11:00 / 夕方 17:00）で全アクティブユーザーの暫定提案を計算、Cache に書き込み（NFR-01a 達成の立役者）
- **写真分析 (S2 一部)**: 同期呼び出しで食事写真 → Bedrock マルチモーダル → 推定栄養 → 履歴書き込み（NFR-02 = 5 秒以内）
- **コールドスタート対応**: 新規ユーザーのシード提案ロジック
- **写真の即削除**: 推論完了直後にメモリから明示削除（NFR-08）

#### 主要技術
- EventBridge Scheduler
- Lambda（並列実行、Reserved Concurrency で制限）
- Bedrock Runtime（マルチモーダル呼び出し）

#### 担当ストーリー
US-02（事前計算側）, US-12（写真分析側）

#### 外部依存
- U3 提案エージェント（Bedrock Agent Invoke for 事前計算）
- U5 DynamoDB

---

### U5: データ・認証基盤

#### 範囲
- C6 DynamoDB + Cognito の全構成
- IaC（CDK または Terraform）でインフラ管理
- IAM ポリシー定義（最小権限）

#### 主要責務
- DynamoDB テーブル定義: User / History / Cache / TrapState
- Cognito User Pool 構成: Sign in with Apple Federation
- IAM Role / Policy: Lambda 実行ロール、API Gateway 実行ロール
- 全データ削除エンドポイント実装支援（FR-19）

#### 主要技術
- DynamoDB（On-Demand キャパシティ、TTL 設定）
- Cognito User Pool（Apple ID Provider）
- AWS CDK（TypeScript）または Terraform
- IAM

#### 担当ストーリー（基盤として全 Unit に貢献）
US-01（認証）, US-13（履歴集計）, FR-19（データ削除）

#### 横断的提供
- 全 Unit がこの Unit のリソースに依存する基盤層

---

## 3. Code Organization（Monorepo 構成）

### ディレクトリ構造（Q4=A Monorepo）

```
yurumeshi/                          # GitHub 公開リポジトリ
├── README.md                       # 書類審査用のエントリポイント
├── aidlc-docs/                     # AI-DLC 成果物（既存）
│   ├── inception/
│   ├── construction/               # （Construction 開始後）
│   ├── aidlc-state.md
│   └── audit.md
├── packages/                       # Unit ごとのコード
│   ├── ios/                        # U1: iOS フロントエンド
│   │   ├── YuruMeshi.xcodeproj/
│   │   ├── YuruMeshi/              # Swift / SwiftUI コード
│   │   ├── YuruMeshiTests/
│   │   └── README.md
│   ├── bff/                        # U2: BFF / API
│   │   ├── src/
│   │   │   ├── handlers/           # 各エンドポイント Lambda
│   │   │   ├── services/           # 内部サービス層
│   │   │   └── lib/
│   │   ├── tests/
│   │   ├── package.json
│   │   └── README.md
│   ├── agent/                      # U3: 提案エージェント + ツール群
│   │   ├── action-groups/
│   │   │   ├── place-search/       # PlaceSearch ツール
│   │   │   ├── web-search/
│   │   │   ├── user-context/
│   │   │   ├── nutrition-calc/    # PBT 適用対象
│   │   │   └── trap-judge/        # PBT 適用対象
│   │   ├── agent-config/           # Bedrock Agent 設定 (OpenAPI Schema 等)
│   │   ├── tests/
│   │   │   ├── property-based/    # PBT スイート
│   │   │   └── example-based/
│   │   └── README.md
│   ├── workers/                    # U4: バックグラウンドワーカー
│   │   ├── precompute/             # 事前計算 Lambda
│   │   ├── photo-analyze/          # 写真分析 Lambda
│   │   ├── tests/
│   │   └── README.md
│   └── infra/                      # U5: データ・認証基盤
│       ├── lib/                    # CDK スタック定義
│       │   ├── data-stack.ts       # DynamoDB
│       │   ├── auth-stack.ts       # Cognito
│       │   ├── compute-stack.ts    # Lambda + API GW
│       │   └── eventbridge-stack.ts
│       ├── bin/
│       ├── tests/
│       └── README.md
├── shared/                         # 共有型定義 / 共有ユーティリティ
│   ├── types/                      # OpenAPI / TypeScript 型
│   └── README.md
└── .github/
    └── workflows/                  # GitHub Actions CI（型チェック / テスト）
```

### Monorepo 管理方針
- **ツール**: npm workspaces または pnpm workspaces（TypeScript 系）+ Swift Package Manager（iOS 単独）
- **共有型**: `shared/types/` に OpenAPI Schema を置き、TypeScript と Swift で生成して使う
- **CI**: GitHub Actions で各 packages/ の lint / test を並列実行
- **デプロイ**: `packages/infra/` の CDK でバックエンド全体、iOS はローカルから Xcode 経由で TestFlight

---

## 4. Team Ownership Pattern（Q5=C フリースタイル）

### 基本方針
- **固定の Unit Owner は置かない**
- タスクボード（GitHub Projects または同等）からタスクを取り合う
- ただし「初期セットアップ責任者」は決めて、リポジトリ初期化と CI 構築をスムーズに

### 暗黙のスペシャライゼーション
- iOS 経験者がいれば U1 を中心にプル
- AWS / Bedrock 経験者は U3, U4, U5 を中心
- フロント / バックエンド両方できる人は柔軟に
- レビューは必ず別の人がやる（最低 1 人レビュー後マージ）

### コミュニケーション
- 朝会 / 夕会で進捗共有（短時間）
- ブロッカーは即 Slack / Discord へ
- 決定事項は audit.md 相当で記録（aidlc-docs/audit.md を継続使用）

---

## 5. Inter-Unit Communication（Q3=C ハイブリッド）

### 同期パターン（基本）

| 経路 | 方式 |
|---|---|
| U1 → U2 | HTTPS REST + Cognito Authorizer |
| U2 → U3 | Bedrock Agent Runtime API（同期 Invoke） |
| U2 → U5 | DynamoDB AWS SDK（同期） |
| U3 → U5 | DynamoDB AWS SDK（同期、ツール経由） |
| U3 → 外部 API | Google Places / Web 検索（同期 HTTP） |

### 非同期 / イベント駆動パターン

| 経路 | 方式 | 理由 |
|---|---|---|
| EventBridge → U4（事前計算） | EventBridge Scheduler | 定時バッチに最適 |
| U2 → U4（写真分析） | Lambda Invoke 同期（5秒 SLA）or 非同期 + ポーリング | 同期で十分（NFR-02）。負荷増時は非同期化検討 |
| U4（事前計算）→ U5 | DynamoDB 直書き | バッチ書き込み |

### MVP 期間中の方針
- 写真分析は **同期** で開始（NFR-02 の 5 秒で十分間に合うため）
- 必要があれば予選会フェーズで非同期化を検討

---

## 6. 整合性チェック

### コンポーネント → Unit マッピング（全 6 → 5 Units にマッピング）

| Component | Unit |
|---|---|
| C1 iOS アプリ | U1 |
| C2 BFF | U2 |
| C3 提案エージェント | U3 |
| C4 事前計算ジョブ | U4 |
| C5 写真分析ジョブ | U4 |
| C6 データストア + Cognito | U5 |

→ 全コンポーネントが Unit に属する ✅（C4 と C5 が U4 にまとめられている）

### サービス → Unit マッピング（全 7 → 5 Units にマッピング）

| Service | 主担当 Unit |
|---|---|
| S1 ProposalService | U2（エッジ）+ U3（中核） |
| S2 HistoryService | U2（API）+ U4（写真分析側） |
| S3 ProfileService | U2 |
| S4 TrapService | U3 |
| S5 NutritionService | U3 |
| S6 PrecomputeService | U4 |
| S7 AuthService | U5 |

→ 全サービスが Unit に属する ✅
