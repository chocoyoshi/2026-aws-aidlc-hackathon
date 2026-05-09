# Component Dependency — ユルメシ / YuruMeshi

## 0. 依存関係の見方

- **同期呼び出し**: API リクエストや Lambda 直接 invoke
- **非同期呼び出し**: イベント駆動（EventBridge）または Step Functions（本プロジェクトでは使用しない）
- **読み書き**: DynamoDB のテーブル CRUD

---

## 1. 依存関係マトリクス

| From ↓ \ To → | C1 iOS | C2 BFF | C3 Agent | C4 PreCompute | C5 PhotoAnalyze | C6 DataStore | Google Places | Web 検索 |
|---|---|---|---|---|---|---|---|---|
| C1 iOS | — | 同期 (REST) | — | — | — | 認証 (Cognito) | — | — |
| C2 BFF | レスポンス | — | 同期 (Bedrock Invoke) | — | 同期 (Lambda Invoke) | 読み書き | — | — |
| C3 Agent | — | レスポンス | — | — | — | 読み (履歴/プロフィール/罠状態) | 同期 (ツール) | 同期 (ツール) |
| C4 PreCompute | — | — | 同期 (Bedrock Invoke) | — | — | 読み書き (Cache) | — | — |
| C5 PhotoAnalyze | — | レスポンス | — | — | — | 書き込み (History) | — | — |
| C6 DataStore | — | レスポンス | レスポンス | レスポンス | レスポンス | — | — | — |
| EventBridge | — | — | — | 起動 | — | — | — | — |

凡例:
- **同期 (REST)**: HTTPS REST 呼び出し
- **同期 (Lambda Invoke)**: AWS SDK Lambda Invoke
- **同期 (Bedrock Invoke)**: Bedrock Agent Runtime API
- **同期 (ツール)**: Action Group 内のツール呼び出し
- **読み書き**: DynamoDB CRUD（同期）
- **起動**: EventBridge スケジューラからの Lambda 呼び出し
- **— (ハイフン)**: 直接の依存なし

---

## 2. データフロー図

### 2.1 即時提案リクエスト（NFR-01a: 1 秒以内）

```mermaid
sequenceDiagram
    participant iOS as C1 iOS
    participant BFF as C2 BFF
    participant DDB as C6 DDB Cache

    iOS->>BFF: GET /v1/proposal/instant
    BFF->>DDB: getCache userId mealtime
    DDB-->>BFF: cached InstantProposal
    BFF-->>iOS: InstantProposal 1秒以内
    Note over iOS: 暫定提案カードを表示
```

#### テキスト版（フォールバック）
```
1. iOS → BFF: GET /v1/proposal/instant
2. BFF → DDB Cache: getCache(userId, mealtime)
3. DDB Cache → BFF: cached InstantProposal
4. BFF → iOS: InstantProposal (1秒以内)
5. iOS: 暫定提案カードを表示
```

### 2.2 パーソナライズ提案リクエスト（NFR-01b: 8 秒以内）

```mermaid
sequenceDiagram
    participant iOS as C1 iOS
    participant BFF as C2 BFF
    participant Agent as C3 Bedrock Agent
    participant DDB as C6 DDB
    participant GP as Google Places
    participant WS as Web 検索

    iOS->>BFF: GET /v1/proposal/personalized
    BFF->>Agent: InvokeAgent userId location mealtime mode
    par 並列ツール呼び出し
        Agent->>DDB: getProfile, getHistory, getTrapState
        Agent->>GP: searchNearbyRestaurants
        Agent->>WS: searchMenuDetails
    end
    Agent->>Agent: NutritionCalc + TrapJudge
    Agent-->>BFF: PersonalizedProposal isTrap
    BFF-->>iOS: PersonalizedProposal 8秒以内
    Note over iOS: 暫定提案の下に追加カード表示
```

#### テキスト版（フォールバック）
```
1. iOS → BFF: GET /v1/proposal/personalized
2. BFF → Agent: InvokeAgent({ userId, location, mealtime, mode })
3. Agent (並列):
   - DDB: getProfile, getHistory, getTrapState
   - Google Places: searchNearbyRestaurants
   - Web 検索: searchMenuDetails (任意)
4. Agent: NutritionCalc + TrapJudge
5. Agent → BFF: { proposal, isTrap }
6. BFF → iOS: PersonalizedProposal (8秒以内)
7. iOS: 暫定提案を残したまま追加カード表示 (US-03)
```

### 2.3 写真記録リクエスト（NFR-02: 5 秒以内）

```mermaid
sequenceDiagram
    participant iOS as C1 iOS
    participant BFF as C2 BFF
    participant Photo as C5 PhotoAnalyze
    participant DDB as C6 DDB

    iOS->>BFF: POST /v1/history/photo image location
    BFF->>Photo: invoke analyzeMealPhoto
    Photo->>Photo: Bedrock multimodal 推論
    Photo->>Photo: 写真データ即削除 NFR-08
    Photo->>DDB: 履歴書き込み History
    Photo-->>BFF: MealLog confidence
    BFF-->>iOS: MealLog 5秒以内
```

#### テキスト版（フォールバック）
```
1. iOS → BFF: POST /v1/history/photo (image, location, timestamp)
2. BFF → PhotoAnalyze (C5): invoke analyzeMealPhoto
3. PhotoAnalyze: Bedrock multimodal 推論
4. PhotoAnalyze: 写真データ即削除 (NFR-08)
5. PhotoAnalyze → DDB: 履歴書き込み (History)
6. PhotoAnalyze → BFF: { mealLog, confidence }
7. BFF → iOS: MealLog (5秒以内)
```

### 2.4 事前計算（バッチ）

```mermaid
sequenceDiagram
    participant EB as EventBridge
    participant Pre as C4 PreCompute
    participant Agent as C3 Agent
    participant DDB as C6 DDB Cache

    EB->>Pre: cron schedule trigger
    Pre->>DDB: list active users
    loop 各ユーザー
        Pre->>Agent: InvokeAgent userId location mealtime mode
        Agent-->>Pre: InstantProposal
        Pre->>DDB: putCache userId mealtime proposal TTL
    end
```

#### テキスト版（フォールバック）
```
1. EventBridge cron → C4 PreCompute Lambda
2. PreCompute → DDB: list active users
3. 各ユーザーで並列実行:
   3.1 PreCompute → Agent: InvokeAgent
   3.2 Agent → PreCompute: InstantProposal
   3.3 PreCompute → DDB Cache: putCache(userId, mealtime, proposal, TTL)
```

---

## 3. 通信パターン

| パターン | 使用箇所 | 理由 |
|---|---|---|
| 同期 REST | iOS ↔ BFF | 標準的な要求-応答、認証も付随 |
| 同期 Lambda Invoke | BFF ↔ Photo Analyze | 5 秒以内に応答を要求 |
| 同期 Bedrock Agent Invoke | BFF ↔ Agent / PreCompute ↔ Agent | Agent が複数ツールを束ねるため、呼び出し側は単純な request-response |
| 同期 DDB CRUD | 各 Lambda ↔ DynamoDB | DDB は低レイテンシ |
| 同期 外部 API | Agent ↔ Google Places, Web 検索 | ツール呼び出しは Agent 内で並列化 |
| 非同期スケジューラ | EventBridge → PreCompute | 定時バッチに最適 |

---

## 4. 障害耐性とフォールバック（NFR-04 対応）

| 障害シナリオ | フォールバック |
|---|---|
| 即時提案 Cache Miss | ColdStartSeed ロジック（位置 + 時刻 + デフォルトモードのみで生成） |
| Google Places API タイムアウト | キャッシュ済みの店舗リストから候補抽出 |
| Web 検索 タイムアウト | searchMenuDetails をスキップ、栄養推定のみで提案 |
| Bedrock Agent タイムアウト | エラー応答を返し、iOS 側で「再試行してください」表示 |
| DynamoDB 障害 | 限定的な読み取り（直近キャッシュ）で対応、書き込みはキューに退避 |
| 写真分析タイムアウト (5秒超) | 「料理を判定できませんでした、手動で記録してください」 |

---

## 5. デプロイ単位（Units Generation の起点）

このコンポーネント分解は、次ステージ Units Generation で **並行実装可能な Unit に分解する** 際の起点になります。

### 候補となる Unit 分解（仮説）

| Unit 候補 | 含むコンポーネント | 並行実装の可能性 |
|---|---|---|
| **U1: iOS フロントエンド** | C1 全体 | 独立 |
| **U2: BFF / API 層** | C2 | C6 のスキーマ確定が前提 |
| **U3: 提案エンジン** | C3 (Bedrock Agent + Tools) | C6 のスキーマ確定が前提 |
| **U4: 事前計算 + 写真分析** | C4 + C5 | U3 確定後 |
| **U5: データストア + 認証** | C6 | 最初に着手すべき基盤 |
| **U6: 罠エンジン (TrapJudge)** | C3 内のサブ機能 | U3 と並行可能、独立性高い |
| **U7: 栄養計算 (NutritionCalc)** | C3 内のサブ機能 | U3 と並行可能、独立性高い |

→ 詳細は次ステージ Units Generation で確定。
