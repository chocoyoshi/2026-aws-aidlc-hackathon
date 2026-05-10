# Unit of Work Dependency — ユルメシ / YuruMeshi

## 0. 依存関係マトリクス

「From Unit が To Unit に依存している」を ✅ で表記。空欄は依存なし。

| From ↓ \ To → | U1 iOS | U2 BFF | U3 Agent | U4 Workers | U5 基盤 |
|---|---|---|---|---|---|
| **U1 iOS** | — | ✅ REST | | | ✅ Cognito SDK |
| **U2 BFF** | | — | ✅ Bedrock Invoke | ✅ Lambda Invoke (写真) | ✅ DDB / Cognito |
| **U3 Agent** | | | — | | ✅ DDB (履歴・プロフィール・罠状態) |
| **U4 Workers** | | | ✅ Bedrock Invoke (事前計算) | — | ✅ DDB |
| **U5 基盤** | | | | | — |
| **EventBridge** | | | | ✅ Schedule Trigger | |

---

## 1. 依存図（Mermaid）

```mermaid
flowchart LR
    EB["EventBridge<br/>Scheduler"]

    subgraph CLIENT["クライアント"]
        U1["U1 iOS"]
    end

    subgraph BACKEND["AWS バックエンド"]
        U2["U2 BFF / API"]
        U3["U3 提案エージェント"]
        U4["U4 ワーカー<br/>事前計算 + 写真分析"]
        U5["U5 データ・認証基盤<br/>DDB + Cognito"]
    end

    subgraph EXT["外部 API"]
        GP["Google Places"]
        WS["Web 検索"]
    end

    U1 -->|REST| U2
    U1 -->|Cognito SDK| U5
    U2 -->|Bedrock Invoke| U3
    U2 -->|Lambda Invoke| U4
    U2 -->|DDB CRUD| U5
    U3 -->|DDB Read| U5
    U3 -->|HTTP| GP
    U3 -->|HTTP| WS
    U4 -->|Bedrock Invoke| U3
    U4 -->|DDB Write| U5
    EB -->|Schedule Trigger| U4

    style U1 fill:#FFE0B2,stroke:#E65100,stroke-width:2px,color:#000
    style U2 fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style U3 fill:#BBDEFB,stroke:#1565C0,stroke-width:2px,color:#000
    style U4 fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style U5 fill:#F8BBD0,stroke:#AD1457,stroke-width:2px,color:#000
    style GP fill:#E1BEE7,stroke:#6A1B9A,stroke-width:2px,color:#000
    style WS fill:#E1BEE7,stroke:#6A1B9A,stroke-width:2px,color:#000
    style EB fill:#FFF59D,stroke:#F57F17,stroke-width:2px,color:#000
    style CLIENT fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#000
    style BACKEND fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#000
    style EXT fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### テキスト版（フォールバック）

```
EventBridge Scheduler ─→ U4 ワーカー
                              ↓ Bedrock Invoke
クライアント                  U3 提案エージェント
  U1 iOS                       ↓ DDB Read         ↓ HTTP
    ↓ REST                    U5 データ・認証基盤  Google Places / Web 検索
  U2 BFF / API
    ├→ U3 (Bedrock Invoke)
    ├→ U4 (Lambda Invoke for 写真)
    └→ U5 (DDB CRUD)
  U1 → U5 (Cognito SDK)
```

---

## 2. 依存に基づく実装順序（Critical Path）

### Phase A: 基盤確立（最優先・着手の起点）

| 順序 | Unit | タスク | ブロッカー |
|---|---|---|---|
| 1 | **U5 データ・認証基盤** | DynamoDB スキーマ確定 / Cognito User Pool 構成 / IAM ロール定義 | なし |

→ U5 が他のすべての Unit のブロッカーになる。**まず U5 を最優先で着手**。最低限のスキーマと認証が揃わないと U2 / U3 / U4 が API/データ部分の実装に入れない。

### Phase B: 並列開発（U5 完成後）

U5 がある程度（DDB スキーマ + Cognito 構成）固まったら、以下を**並列で実装可能**:

| Unit | 並列に着手可能なタスク |
|---|---|
| U1 iOS | UI スケルトン、Cognito 認証フロー、モックデータでの画面構築 |
| U2 BFF | 各エンドポイントの実装（モック Bedrock Agent / モック Photo Analyze で開始） |
| U3 Agent | Bedrock Agent 構成、各 Action Group ツール実装 |
| U4 Workers | 事前計算 Lambda、写真分析 Lambda（U3 完成前はモック呼び出し） |

### Phase C: 統合（各 Unit が ある程度動いた後）

- U2 ↔ U3 の Bedrock Agent 結合
- U2 ↔ U4 の写真分析結合
- U4 → U3 の事前計算結合
- U1 ↔ U2 のエンドツーエンド結合（モバイル経由のフルパス検証）

### Phase D: 仕上げ（予選会 MVP 提出前）

- 統合テスト
- アレルギー除外の PBT 仕上げ（業務不変条件）
- 罠発動条件の PBT 仕上げ
- パフォーマンス測定（NFR-01a / NFR-01b / NFR-02）

---

## 3. 並列化可能性

### 100% 並列実行可能な組み合わせ

| Unit ペア | 理由 |
|---|---|
| U1 (iOS) ↔ U3 (Agent) | 直接依存なし、U2 を介在するのみ |
| U1 (iOS) ↔ U4 (Workers) | 直接依存なし |
| U3 (Agent) ↔ U4 (Workers) の Photo Analyze 部分 | 直接依存なし（U4 内で別 Lambda） |

### ペアで進めると効率的な組み合わせ

| Unit ペア | 理由 |
|---|---|
| U1 + U2 | API 仕様の整合性確認、モック → 実 API への切替 |
| U2 + U3 | Bedrock Agent の入出力 contract |
| U3 + U5 | DDB スキーマと Agent ツールが密 |

---

## 4. 共通スキーマと契約

Unit 間の境界を安定させるための「共通の型」が `shared/types/` に集約される。

### 主要な共通型

```typescript
// shared/types/proposal.ts
type InstantProposal = { ... }
type PersonalizedProposal = { ... }
type AlternativeProposal = { ... }

// shared/types/profile.ts
type Profile = { ... }
type Mode = 'shugyo' | 'sokoSoko' | 'yasashime'
type Allergen = { ... }

// shared/types/history.ts
type MealLog = { ... }
type WeeklyBalance = { ... }

// shared/types/trap.ts
type TrapState = { ... }
type TrapDecision = { ... }
type BalanceImpact = { ... }
```

### スキーマ進化のルール
- スキーマ変更は **PR で全 Unit にレビュー依頼**
- 後方互換性のないスキーマ変更は禁止（MVP 期間中）
- フィールド追加は OK、削除・型変更は要協議

---

## 5. ロールバック戦略

| 障害シナリオ | ロールバック手段 |
|---|---|
| 個別 Unit のデプロイ失敗 | 直前バージョンに戻す（Lambda エイリアス、CDK 直前デプロイ） |
| DynamoDB スキーマ後方非互換変更 | 別テーブル新設 → 並行運用 → 切替 |
| Bedrock Agent ツール変更失敗 | Agent バージョンを直前に戻す |
| 全体障害（決勝デモ中など） | バックアップ環境（同 CDK で別環境名）に切替 |

---

## 6. 開発順序の推奨タイムライン（参考）

予選会（5/30）までの 3 週間想定:

| 週 | フォーカス |
|---|---|
| 第1週 (5/12〜5/18) | U5 基盤確立 + 各 Unit のスケルトン作成 |
| 第2週 (5/19〜5/25) | 各 Unit の実装本番、モック → 実 API 結合 |
| 第3週 (5/26〜5/30) | 統合テスト、PBT 仕上げ、デモシナリオ準備 |
