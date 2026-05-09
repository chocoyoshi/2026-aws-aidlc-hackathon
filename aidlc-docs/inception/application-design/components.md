# Components — ユルメシ / YuruMeshi

## 0. コンポーネント一覧（粗め粒度: 6 コンポーネント）

| ID | コンポーネント | 層 | 主要責務 |
|---|---|---|---|
| C1 | iOS アプリ | クライアント | ユーザーインターフェース、提案表示、写真撮影、ナビ起動 |
| C2 | API Gateway + Lambda BFF | バックエンドエッジ | REST 受け口、認証検証、リクエスト orchestration |
| C3 | 提案エージェント (Bedrock Agent) | AI オーケストレーション | 提案生成、罠判定、栄養計算をツールで束ねる |
| C4 | 事前計算ジョブ | バッチ処理 | EventBridge 起動で暫定提案をユーザーごとに事前計算 |
| C5 | 写真分析ジョブ | バッチ / 同期処理 | 食事写真からの料理判定 + 栄養推定 |
| C6 | データストア + 認証基盤 | 永続化 + 認証 | DynamoDB に全データ、Cognito で Sign in with Apple |

---

## 1. C1: iOS アプリ（フロントエンド）

### 目的
ユーザーが直接触れる唯一のチャネル。「アプリを開けば、もう答えがある」のコア体験を実装する。

### 主要責務
- **0 秒提案表示**: API から取得した暫定提案カードを 1 秒以内に表示（NFR-01a 対応）
- **AI 追加提案の表示**: バックグラウンドで取得した最終提案を、暫定提案を残したまま追加カードとして表示（US-03 対応）
- **追加チャット入力**: ユーザーの再提案要求を BFF へ送信（US-05 対応）
- **モード切替 UI**: 修行 / そこそこ / やさしめ のワンタップ切替（US-06 対応）
- **写真撮影 UI**: カメラを起動して撮影、BFF へ送信（US-12 対応）
- **ナビ起動**: 既定マップアプリ（Apple Maps / Google Maps）を起動（US-08 対応）
- **週次バランス可視化**: PFC バランス・カロリー・ジャンル偏りを表示（US-13 対応）
- **オンボーディング**: アレルゲンとモードのみ最小限の入力（US-01 対応）
- **プロフィール編集**: 詳細プロフィールを後から追加・編集（US-01 AC-3 対応）

### インターフェース
- **REST API クライアント**: `https://api.yurumeshi.example/v1/*` （HTTPS）
- **認証トークン**: Cognito Identity Token を Authorization Header で送信
- **位置情報**: CoreLocation（使用中のみ取得、NFR-09 対応）
- **カメラ**: AVFoundation
- **マップ起動**: UIApplication.shared.open(URL) で外部アプリ呼び出し

### 技術スタック
- 言語: Swift 5.x
- UI: SwiftUI
- iOS バージョン: iOS 17 以上を想定
- 認証 SDK: AWS Amplify Auth (Cognito)

---

## 2. C2: API Gateway + Lambda BFF

### 目的
iOS と AWS バックエンドのエッジ層。認証検証とリクエスト orchestration を担う。

### 主要責務
- **REST エンドポイント提供**: 提案 / プロフィール / 履歴 / 写真 / モード の各 API
- **Cognito トークン検証**: API Gateway の Cognito Authorizer で自動検証
- **リクエスト振り分け**: 即時提案はキャッシュ参照、パーソナライズ提案は Bedrock Agent 呼び出し、写真は写真分析ジョブへ
- **DynamoDB CRUD**: プロフィール / 履歴 / モード / キャッシュ の読み書き
- **エラーハンドリング**: 外部 API 障害時のフォールバック（NFR-04 対応）

### インターフェース
- **REST 受け口**: `/v1/proposal/instant`, `/v1/proposal/personalized`, `/v1/proposal/chat`, `/v1/profile`, `/v1/history/photo`, `/v1/history/weekly`, `/v1/mode`
- **下流呼び出し**: Bedrock Agent Runtime API、DynamoDB AWS SDK、Lambda Invoke API（写真分析ジョブ）

### 技術スタック
- API Gateway: REST API、Cognito Authorizer
- Lambda: Node.js 20.x または Python 3.12
- 認証: Cognito User Pool

---

## 3. C3: 提案エージェント (Bedrock Agent)

### 目的
ユルメシの「考える脳」。複数のツールを束ねて、最終的な提案を組み立てる。

### 主要責務
- **提案生成オーケストレーション**: 入力（ユーザーID / 場所 / 時刻 / モード / チャット文）から、複数ツールを呼び出して提案を返す
- **ツール呼び出し**:
  - **searchPlaces**: Google Places API で近隣店舗を取得
  - **searchWeb**: メニュー詳細を Web 検索（任意で）
  - **getHistory**: ユーザーの過去 7 日履歴を DynamoDB から取得
  - **getProfile**: アレルゲン・嗜好・モードを DynamoDB から取得
  - **calculateNutrition**: メニュー名から栄養を推定（純粋関数、PBT 適用対象）
  - **judgeTrap**: 連続ヘルシー検知 + イベント連動で罠候補を判定
- **アレルギー除外フィルタ**: ツール出力後、ルールベースで二重チェック（NFR-06 対応 / FR-04 対応）
- **選定理由生成**: 提案カードに表示する一言（30 字以内、FR-03 対応）

### インターフェース
- **Agent 呼び出しエントリ**: Bedrock Agent Runtime API `InvokeAgent`
- **入力**: `{ userId, location, mealtime, mode, chatText? }`
- **出力**: `{ proposal: { storeId, storeName, menuName, nutrition, distance, walkingTime, reason }, isTrap: bool }`

### 技術スタック
- Bedrock Agent: Claude Sonnet 4.6 (基盤モデル)
- ツール定義: Action Groups（OpenAPI Schema で定義）
- ツール実装: 各ツールは Lambda として実装

---

## 4. C4: 事前計算ジョブ

### 目的
NFR-01a「1 秒以内の初期表示」を実現するため、ユーザーごとの暫定提案を事前計算してキャッシュする。

### 主要責務
- **定時バッチ実行**: EventBridge スケジューラで前夜（22:00）/ 朝（7:00）/ 昼直前（11:00）/ 夕方（17:00）に起動
- **全ユーザー処理**: 登録ユーザー全員の次の食事タイミング向けに暫定提案を計算
- **提案エージェント呼び出し**: C3 にユーザー文脈を渡して提案を生成
- **キャッシュ書き込み**: 結果を DynamoDB の Cache テーブルに格納（TTL 設定）
- **コールドスタート保護**: 新規ユーザーには初回起動時にシード提案ロジックで即時生成（要件文書 §9 R-02 対応）

### インターフェース
- **トリガー**: EventBridge Rule（cron スケジュール）
- **下流呼び出し**: Bedrock Agent Runtime API、DynamoDB

### 技術スタック
- EventBridge: スケジューラ
- Lambda: 並列実行（reserved concurrency で制限）
- DynamoDB: Cache テーブル（TTL 利用）

---

## 5. C5: 写真分析ジョブ

### 目的
食事写真から料理判定と栄養推定を 1 回の推論で完結させ、履歴に自動記録する。

### 主要責務
- **写真受信**: BFF から渡された画像データを受け取る
- **マルチモーダル推論**: Bedrock の Claude Sonnet 4.6 vision 等に画像 + プロンプトを送信、料理名・カロリー・PFC・主要食材を返してもらう
- **信頼度判定**: 推論信頼度が閾値未満なら、ユーザー確認フローに振る（要件文書 §9 R-03 対応）
- **写真即削除**: 推論完了直後に画像データを削除（NFR-08 対応）
- **履歴書き込み**: 推定栄養を DynamoDB History テーブルへ書き込み
- **訪問判定**: 撮影位置 + 撮影時刻 + 推定料理 + 直近の提案 + GPS 履歴 から「提案した店舗で食べた」を推定（FR-07 対応）

### インターフェース
- **同期呼び出し**: BFF Lambda → 写真分析 Lambda（5 秒以内に応答、NFR-02 対応）
- **入力**: `{ userId, imageBase64, location?, timestamp }`
- **出力**: `{ mealLog: { date, mealtime, dish, calories, pfc, ingredients }, confidence, visitedSuggestion: bool }`

### 技術スタック
- Lambda: Python 3.12
- Bedrock マルチモーダル: Claude Sonnet 4.6 vision
- DynamoDB: History テーブル

---

## 6. C6: データストア + 認証基盤

### 目的
ユルメシの全永続データを保管し、認証を担う。

### 主要責務
- **DynamoDB テーブル管理**:
  - `User`: PK=userId, プロフィール / アレルゲン / モード / 嗜好
  - `History`: PK=userId, SK=timestamp, 食事ログ
  - `Cache`: PK=userId, SK=mealtime, 暫定提案 + TTL
  - `TrapState`: PK=userId, 連続ヘルシー日数 / 直近罠採用日 / チートデー枠
- **Cognito User Pool**: Sign in with Apple Federation で認証
- **アクセス制御**: IAM ポリシーで Lambda からのみアクセス可
- **データ削除要求**: ユーザーからの全データ削除要求を受けて、テーブルからレコードを削除（FR-19 対応）

### インターフェース
- **DynamoDB AWS SDK**: 各 Lambda から呼び出し
- **Cognito Identity Token**: API Gateway Authorizer で検証

### 技術スタック
- DynamoDB: On-Demand キャパシティ
- Cognito User Pool: Sign in with Apple Federation
- IAM: 最小権限ポリシー

---

## 7. コンポーネント概観図

```mermaid
flowchart LR
    subgraph CLIENT["クライアント層"]
        iOS["C1 iOS アプリ"]
    end

    subgraph BACKEND["AWS バックエンド"]
        BFF["C2 API Gateway + Lambda BFF"]
        Agent["C3 提案エージェント Bedrock Agent"]
        Pre["C4 事前計算ジョブ"]
        Photo["C5 写真分析ジョブ"]
        DS["C6 データストア + Cognito"]
    end

    subgraph EXT["外部 API"]
        GP["Google Places API"]
        WS["Web 検索"]
    end

    iOS -->|REST + 認証| BFF
    BFF --> DS
    BFF --> Agent
    BFF --> Photo
    Agent --> DS
    Agent --> GP
    Agent --> WS
    Pre --> Agent
    Pre --> DS
    Photo --> DS

    style iOS fill:#FFE0B2,stroke:#E65100,stroke-width:2px,color:#000
    style BFF fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style Agent fill:#BBDEFB,stroke:#1565C0,stroke-width:2px,color:#000
    style Pre fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style Photo fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style DS fill:#F8BBD0,stroke:#AD1457,stroke-width:2px,color:#000
    style GP fill:#E1BEE7,stroke:#6A1B9A,stroke-width:2px,color:#000
    style WS fill:#E1BEE7,stroke:#6A1B9A,stroke-width:2px,color:#000
    style CLIENT fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#000
    style BACKEND fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#000
    style EXT fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### テキスト版（フォールバック）

```
クライアント層
  C1 iOS アプリ
    ↓ REST + 認証
AWS バックエンド
  C2 API Gateway + Lambda BFF
    ├─→ C6 データストア + Cognito
    ├─→ C3 提案エージェント (Bedrock Agent)
    │      ├─→ C6 データストア
    │      ├─→ Google Places API (外部)
    │      └─→ Web 検索 (外部)
    └─→ C5 写真分析ジョブ
           └─→ C6 データストア
  C4 事前計算ジョブ
    ├─→ C3 提案エージェント
    └─→ C6 データストア
```
