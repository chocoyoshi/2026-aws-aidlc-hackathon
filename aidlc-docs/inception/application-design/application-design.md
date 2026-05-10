# Application Design — ユルメシ / YuruMeshi

書類審査向けに、コンポーネント / メソッド / サービス / 依存関係 を 1 ページに統合したメインドキュメントです。詳細は別ファイルを参照してください。

- 詳細: [components.md](./components.md), [component-methods.md](./component-methods.md), [services.md](./services.md), [component-dependency.md](./component-dependency.md)

---

## 1. 設計の決定サマリー

Application Design Plan で確定した方針:

| 項目 | 決定 |
|---|---|
| コンポーネント粒度 | **粗め 6 components**（書類審査向きの読みやすさ） |
| API 通信方式 | **REST API Gateway + Lambda** |
| 認証方式 | **Amazon Cognito + Sign in with Apple Federation** |
| データストア | **DynamoDB 一本**（User / History / Cache / TrapState） |
| 写真栄養推定 | **Bedrock マルチモーダル直叩き**（Claude Sonnet 4.6 vision） |
| 事前計算駆動 | **EventBridge スケジューラ + Lambda 定時バッチ** |

「**シンプル × AWS 標準 × Bedrock 中心**」のハッカソン向け設計。実装速度と書類の説得力を両立。

---

## 2. 全体アーキテクチャ

```mermaid
flowchart LR
    subgraph CLIENT["クライアント層"]
        iOS["C1 iOS アプリ<br/>Swift / SwiftUI"]
    end

    subgraph BACKEND["AWS バックエンド"]
        BFF["C2 API Gateway + Lambda BFF<br/>REST"]
        Agent["C3 提案エージェント<br/>Bedrock Agent"]
        Pre["C4 事前計算ジョブ<br/>EventBridge + Lambda"]
        Photo["C5 写真分析ジョブ<br/>Lambda + Bedrock マルチモーダル"]
        DS["C6 データストア + 認証<br/>DynamoDB + Cognito"]
    end

    subgraph EXT["外部 API"]
        GP["Google Places API"]
        WS["Web 検索"]
    end

    iOS -->|REST + Cognito| BFF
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
  C1 iOS アプリ (Swift / SwiftUI)
    ↓ REST + Cognito 認証
AWS バックエンド
  C2 API Gateway + Lambda BFF (REST)
    ├→ C6 データストア + 認証 (DynamoDB + Cognito)
    ├→ C3 提案エージェント (Bedrock Agent)
    │    ├→ C6 データストア
    │    ├→ Google Places API (外部)
    │    └→ Web 検索 (外部)
    └→ C5 写真分析ジョブ (Bedrock マルチモーダル)
         └→ C6 データストア
  C4 事前計算ジョブ (EventBridge + Lambda)
    ├→ C3 提案エージェント
    └→ C6 データストア
```

---

## 3. 6 コンポーネントの責務

| ID | 名前 | 主要責務 | 関連 FR/NFR |
|---|---|---|---|
| C1 | iOS アプリ | 「開けば答えがある」UX、写真撮影、ナビ起動、モード切替 | FR-01 表示, FR-05, FR-09, FR-12〜14 表示, NFR-14 |
| C2 | API Gateway + Lambda BFF | REST 受け口、認証検証、orchestration、外部 API 障害時のフォールバック | FR-01 配信, FR-02, FR-19, NFR-04 |
| C3 | 提案エージェント (Bedrock Agent) | 提案組み立て、罠判定、栄養計算、アレルギー除外フィルタ | FR-01〜04, FR-09〜14, NFR-06, NFR-13 |
| C4 | 事前計算ジョブ | 暫定提案の事前計算、Cache 書き込み | FR-01, NFR-01a |
| C5 | 写真分析ジョブ | 食事写真 → 料理判定 + 栄養推定、写真即削除 | FR-06, FR-07, NFR-02, NFR-08 |
| C6 | データストア + 認証 | DynamoDB (4 テーブル) + Cognito Sign in with Apple | FR-15〜19, NFR-09 |

---

## 4. 7 サービスの論理境界

| ID | サービス | カバーする FR |
|---|---|---|
| S1 ProposalService | 提案組み立て・配信（即時 / パーソナライズ / チャット代替） | FR-01, FR-02, FR-03 |
| S2 HistoryService | 食事履歴の保管・取得・週次集計・訪問推定 | FR-06, FR-07, FR-08 |
| S3 ProfileService | プロフィール / モード / 全データ削除 | FR-15, FR-16, FR-09, FR-10, FR-19 |
| S4 TrapService | 罠発動判定 / チートデー枠管理 / 透明性データ | FR-12, FR-13, FR-14, NFR-07 |
| S5 NutritionService | 栄養計算 / モード閾値（PBT 適用対象） | FR-11, NFR-10, NFR-11 |
| S6 PrecomputeService | 暫定提案の事前計算（NFR-01a 達成） | FR-01, NFR-01a |
| S7 AuthService | Sign in with Apple Federation / トークン検証 | FR-17, FR-18 |

---

## 5. 主要シーケンス図（NFR 達成パターン）

### 5.1 NFR-01a: 1 秒以内の初期表示

```mermaid
sequenceDiagram
    participant iOS as C1 iOS
    participant BFF as C2 BFF
    participant DDB as C6 Cache

    iOS->>BFF: GET /v1/proposal/instant
    BFF->>DDB: getCache
    DDB-->>BFF: cached InstantProposal
    BFF-->>iOS: 1秒以内
```

### 5.2 NFR-01b: 8 秒以内の AI 追加提案

```mermaid
sequenceDiagram
    participant iOS as C1 iOS
    participant BFF as C2 BFF
    participant Agent as C3 Bedrock Agent
    participant Tools as ツール群

    iOS->>BFF: GET /v1/proposal/personalized
    BFF->>Agent: InvokeAgent
    Agent->>Tools: 並列ツール呼び出し
    Tools-->>Agent: 各ツール結果
    Agent-->>BFF: PersonalizedProposal
    BFF-->>iOS: 8秒以内 追加カード
```

### 5.3 NFR-02: 5 秒以内の写真栄養推定

```mermaid
sequenceDiagram
    participant iOS as C1 iOS
    participant BFF as C2 BFF
    participant Photo as C5 PhotoAnalyze
    participant DDB as C6 History

    iOS->>BFF: POST /v1/history/photo
    BFF->>Photo: invoke
    Photo->>Photo: Bedrock 推論 + 即削除
    Photo->>DDB: 履歴書き込み
    Photo-->>BFF: MealLog
    BFF-->>iOS: 5秒以内
```

詳細は [component-dependency.md](./component-dependency.md) §2 を参照。

---

## 6. 業務不変条件と Safety 設計

書類審査の評価軸「Unit分解の適切さ」と「ビジネス意図の明確さ」に直結する、本サービスの**安全に関わる設計選択**:

### 6.1 アレルギー除外: 多重防御（NFR-06 False Negative ゼロ）

```
[Bedrock Agent] → [候補メニュー一覧]
       ↓
[ツール内 prompt でアレルゲン除外を指示]
       ↓
[Agent 出力後、BFF 側でルールベースの後段フィルタ]
       ↓ (アレルゲン候補ありの場合)
   候補から除外、提案なし
```

二段階で False Negative を防ぐ。LLM のみに頼らない。NFR-06「**0件の漏れ**」を業務不変条件として PBT で検証する。

### 6.2 罠の透明性（NFR-07）

罠提案には常に `forecastBalanceImpact` の出力（before/after の PFC 図）を添付。ユーザーは「乗っかる」前に週次の影響を視覚化できる。**AI が黙って堕落させない**設計。

### 6.3 写真の即時削除（NFR-08）

`PhotoAnalyzeJob` は推論完了直後に画像データを明示的に削除する責務を持つ。永続化は栄養データのみ。

---

## 7. ハッカソン評価軸への貢献マッピング

| 評価軸 | 貢献するコンポーネント / サービス | 強み |
|---|---|---|
| **ビジネス意図の明確さ** | C3 提案エージェント / S1 ProposalService / S4 TrapService | 「許し」「罠」「選ばないでよい」の三層構造が、Bedrock Agent + 罠ツール + 透明性データ という具体的な設計実体に落ちている |
| **Unit分解の適切さ** | 6 コンポーネント × 7 サービス | 粗め粒度で書類が読みやすく、後続 Units Generation での分解（U1〜U7 候補）が自然 |
| **創造性とテーマ適合性** | C4 事前計算 + S5 NutritionService + S4 TrapService | 「事前計算 + 段階的エンハンスメント」という UX 設計、PBT 適用の Safety 設計、罠の透明性が他チームと被りにくいオリジナリティ |

---

## 8. 次ステージへの申し送り

- **Units Generation**: 本ドキュメント §3 (6 コンポーネント) と [component-dependency.md §5 (Unit 候補 U1〜U7)] を起点に、並行実装可能な Unit に分解する
- **Functional Design (per unit)**: 各 Unit の詳細業務ロジック。特に C3 内の S4 TrapService と S5 NutritionService は Comprehensive depth で書く
- **Infrastructure Design (per unit)**: AWS リソースのマッピング（Lambda 設定、DDB スキーマ、IAM、EventBridge ルール、Cognito 設定 etc.）

---

## 9. 関連ドキュメント

| 種別 | パス |
|---|---|
| Components 詳細 | [components.md](./components.md) |
| Component Methods 詳細 | [component-methods.md](./component-methods.md) |
| Services 詳細 | [services.md](./services.md) |
| Component Dependency 詳細 | [component-dependency.md](./component-dependency.md) |
| Application Design Plan（決定経緯） | [../plans/application-design-plan.md](../plans/application-design-plan.md) |
| 要件文書 | [../requirements/requirements.md](../requirements/requirements.md) |
| ユーザーストーリー | [../user-stories/stories.md](../user-stories/stories.md) |
| ペルソナ | [../user-stories/personas.md](../user-stories/personas.md) |
