# Component Methods — ユルメシ / YuruMeshi

各コンポーネントの主要メソッドの**契約レベル**（シグネチャ + 入出力）を定義します。詳細な業務ロジックは Construction Phase の Functional Design で書きます。

---

## C1: iOS アプリ — 主要メソッド

| メソッド | 入力 | 出力 | 関連ストーリー |
|---|---|---|---|
| `showInstantProposal()` | (起動時自動) | InstantProposalView を表示 | US-02 |
| `subscribeAdditionalProposal()` | userId | AI 追加提案を受信して View 追加 | US-03 |
| `submitChatRequest(text: String)` | text | AlternativeProposal | US-05 |
| `switchMode(mode: Mode)` | mode | 切替確定 | US-06 |
| `capturePhoto()` | (UI イベント) | UIImage | US-12 |
| `submitMealPhoto(image: UIImage)` | image | MealLog | US-12 |
| `launchNavigation(store: Store)` | store | OS の既定マップアプリ起動 | US-08 |
| `showWeeklyBalance()` | userId | WeeklyBalanceView | US-13 |
| `completeOnboarding(allergens: [Allergen], mode: Mode)` | allergens, mode | ホーム画面へ遷移 | US-01 |
| `editProfile(updates: ProfileUpdates)` | updates | 即時反映 | US-01 AC-3 |

### 型定義（フロントエンド側）

```swift
struct InstantProposal {
    let storeName: String
    let menuName: String
    let estimatedCalories: Int
    let walkingMinutes: Int
}

struct PersonalizedProposal {
    let storeId: String
    let storeName: String
    let menuName: String
    let nutrition: Nutrition
    let walkingMinutes: Int
    let reason: String  // 30 字以内
    let isTrap: Bool
}

struct Nutrition {
    let calories: Int
    let protein: Double
    let fat: Double
    let carbs: Double
}

enum Mode { case shugyo, sokoSoko, yasashime }

struct Allergen: Equatable { let id: String; let name: String }

struct MealLog {
    let date: Date
    let dish: String
    let nutrition: Nutrition
    let confidence: Double
}
```

---

## C2: API Gateway + Lambda BFF — 主要エンドポイント

すべて HTTPS、Cognito Authorizer で保護。

| メソッド | パス | 入力 | 出力 | 関連 FR/NFR |
|---|---|---|---|---|
| GET | `/v1/proposal/instant` | `?location={lat,lng}` | InstantProposal | FR-01, NFR-01a |
| GET | `/v1/proposal/personalized` | `?location={lat,lng}` | PersonalizedProposal | FR-01, NFR-01b |
| POST | `/v1/proposal/chat` | `{ chatText, currentProposalId }` | AlternativeProposal | FR-02 |
| GET | `/v1/profile` | (none) | Profile | FR-15 |
| PUT | `/v1/profile` | Profile (partial) | Profile (updated) | FR-15, FR-16 |
| POST | `/v1/history/photo` | `{ image, location?, timestamp }` | MealLog | FR-06, FR-07, NFR-02 |
| GET | `/v1/history/weekly` | `?from=...&to=...` | WeeklyBalance | FR-08 |
| PUT | `/v1/mode` | `{ mode }` | `{ mode }` | FR-09, FR-10 |
| DELETE | `/v1/account` | (none) | 204 No Content（全データ削除） | FR-19 |

### Lambda 内部の主要メソッド

```typescript
// 提案リクエストの分岐
async function handleProposalRequest(req: ProposalRequest): Promise<Proposal> {
    // 即時提案: キャッシュから引く、なければシード生成
    // パーソナライズ提案: Bedrock Agent を呼ぶ
}

// 写真受信時の orchestration
async function handlePhotoSubmission(req: PhotoRequest): Promise<MealLog> {
    // 1. 写真分析 Lambda を invoke
    // 2. 履歴書き込み
    // 3. 訪問判定で Cache を更新
}
```

---

## C3: 提案エージェント (Bedrock Agent) — ツール定義

### Agent エントリ

| メソッド | 入力 | 出力 |
|---|---|---|
| `InvokeAgent` | `{ userId, location, mealtime, mode, chatText? }` | `{ proposal: PersonalizedProposal, isTrap: bool, reasoning: string }` |

### Action Group: PlaceSearch

| ツール | 入力 | 出力 |
|---|---|---|
| `searchNearbyRestaurants` | `{ location, radius, cuisine? }` | `[{ storeId, name, address, rating, distance, openNow }]` |

### Action Group: WebSearch

| ツール | 入力 | 出力 |
|---|---|---|
| `searchMenuDetails` | `{ storeName, query }` | `[{ source, snippet, menuItems? }]` |

### Action Group: UserContext

| ツール | 入力 | 出力 |
|---|---|---|
| `getUserProfile` | `{ userId }` | `Profile` |
| `getRecentHistory` | `{ userId, days }` | `[MealLog]` |
| `getCurrentMode` | `{ userId }` | `Mode` |
| `getTrapState` | `{ userId }` | `{ healthyDayStreak, lastTrapAt, cheatBudgetRemaining }` |

### Action Group: NutritionCalc

| ツール | 入力 | 出力 |
|---|---|---|
| `estimateNutrition` | `{ menuName, storeName? }` | `{ calories, protein, fat, carbs, confidence }` |

純粋関数寄り、PBT 適用対象（NFR-10, NFR-11）。

### Action Group: TrapJudge

| ツール | 入力 | 出力 |
|---|---|---|
| `judgeTrapEligibility` | `{ userId, candidateProposal, currentTrapState, calendarEvents }` | `{ shouldTrap: bool, trapType: 'healthyStreak' \| 'eventTrigger' \| 'none', reason: string }` |
| `forecastBalanceImpact` | `{ userId, candidateMeal, daysRemaining }` | `{ before: PFC, after: PFC, withinCheatBudget: bool }` |

業務不変条件（NFR-11）— PBT 適用対象。

---

## C4: 事前計算ジョブ — 主要メソッド

| メソッド | 入力 | 出力 | トリガー |
|---|---|---|---|
| `runScheduledPrecompute` | `{ scheduleType: 'evening' \| 'morning' \| 'lunch' \| 'dinner' }` | `{ usersProcessed, cacheWritten, errors }` | EventBridge |
| `precomputeForUser` | `{ userId, mealtime }` | `InstantProposal` | 上記から並列呼び出し |
| `coldStartSeed` | `{ userId, location, currentMode }` | `InstantProposal` | 新規ユーザー初回起動時 |
| `cacheProposal` | `{ userId, mealtime, proposal, ttl }` | void | 内部 |

### ジョブの基本フロー

```
EventBridge cron
   ↓
runScheduledPrecompute
   ↓
全アクティブユーザーを取得 (C6.User table scan)
   ↓
並列で precomputeForUser (Lambda 並列実行)
   ↓
各ユーザーで InvokeAgent (C3)
   ↓
結果を cacheProposal (C6.Cache table)
```

---

## C5: 写真分析ジョブ — 主要メソッド

| メソッド | 入力 | 出力 |
|---|---|---|
| `analyzeMealPhoto` | `{ imageBase64, userId, location?, timestamp }` | `{ mealLog, confidence, visitedSuggestion: bool }` |
| `inferDishAndNutrition` | `{ imageBase64 }` | `{ dish, nutrition, confidence }` (Bedrock マルチモーダル呼び出し) |
| `judgeVisited` | `{ userId, mealLog, location, timestamp }` | `bool` (直近の提案 + 撮影位置 + GPS 履歴 から推定) |
| `deletePhotoData` | `{ imageBase64 }` | void (推論完了直後に呼ぶ、NFR-08 対応) |

### 安全要件
- 画像データは関数の return 直前に明示的に削除（メモリのみ保持、永続化禁止）
- 信頼度 < 0.7 の場合、`mealLog` を返さず `requireConfirmation: true` を返してフロントエンドで確認 UI を出させる

---

## C6: データストア — テーブルスキーマ

### User テーブル

```
PK: userId (string, Cognito sub)
attributes:
  - email (string)
  - allergens (list<string>)         // FR-04, FR-15
  - dietaryRestrictions (map)        // 糖質/脂質/塩分の制限
  - religiousConstraints (list)
  - dislikedIngredients (list)
  - tastePreferences (map)
  - currentMode (string)             // 'shugyo' / 'sokoSoko' / 'yasashime'
  - createdAt (timestamp)
  - updatedAt (timestamp)
```

### History テーブル

```
PK: userId (string)
SK: timestamp (string, ISO 8601)
attributes:
  - mealtime (string)                // 'breakfast' / 'lunch' / 'dinner' / 'snack'
  - dish (string)
  - nutrition (map)                  // calories, protein, fat, carbs
  - confidence (number)
  - photoSource (boolean)            // 写真記録から作成されたか
  - suggestedStoreId (string?)       // 提案した店舗（あれば）
  - visited (boolean)                // 提案された店舗で食べたか
GSI:
  - userId-mealtime-timestamp-index  // 週次集計用
```

### Cache テーブル

```
PK: userId (string)
SK: mealtime-date (string)           // 'lunch-2026-05-09'
attributes:
  - proposal (map)                   // PersonalizedProposal の JSON
  - generatedAt (timestamp)
  - ttl (number)                     // DDB TTL 用、48 時間後
```

### TrapState テーブル

```
PK: userId (string)
attributes:
  - healthyDayStreak (number)        // 連続ヘルシー日数（FR-12）
  - lastTrapAt (timestamp?)
  - cheatBudgetRemaining (number)    // 今週のチートデー枠（FR-14）
  - lastUpdatedAt (timestamp)
```

---

## カバレッジ確認

### FR カバレッジ（全 19 FR + 6 将来拡張）

| FR | 主担当コンポーネント | メソッド |
|---|---|---|
| FR-01 (一発提案) | C2, C3, C4 | `/v1/proposal/instant`, `/v1/proposal/personalized`, `runScheduledPrecompute` |
| FR-02 (追加チャット代替提案) | C2, C3 | `/v1/proposal/chat`, Agent re-invoke |
| FR-03 (提案構成要素) | C3 | InvokeAgent 出力 |
| FR-04 (アレルギー除外100%) | C3 | TrapJudge と並列で post-filter |
| FR-05 (ナビ起動) | C1 | `launchNavigation` |
| FR-06 (写真栄養推定) | C5 | `analyzeMealPhoto`, `inferDishAndNutrition` |
| FR-07 (履歴確定推定) | C5 | `judgeVisited` |
| FR-08 (週次バランス) | C2 | `/v1/history/weekly` |
| FR-09, FR-10 (モード) | C1, C2 | `switchMode`, `/v1/mode` |
| FR-11 (修行<やさしめ) | C3 | `estimateNutrition` + Agent prompt の制御 |
| FR-12 (連続ヘルシー罠) | C3 | `judgeTrapEligibility` |
| FR-13 (イベント連動罠) | C3 | `judgeTrapEligibility` の calendar 引数 |
| FR-14 (チートデー枠) | C3 | `forecastBalanceImpact` |
| FR-15, FR-16 (プロフィール) | C2 | `/v1/profile` PUT |
| FR-17 (パスワードレス認証) | C6 | Cognito Sign in with Apple |
| FR-18 (位置情報の取得方針) | C1 | CoreLocation 使用中のみ |
| FR-19 (データ削除要求) | C2, C6 | `/v1/account` DELETE |

### NFR カバレッジ（主要なもの）

| NFR | 担当コンポーネント | 実現手段 |
|---|---|---|
| NFR-01a (1 秒初期表示) | C1, C2, C4 | Cache hit + Lambda コールドスタート対策 |
| NFR-01b (8 秒 AI 追加提案) | C2, C3 | Bedrock Agent 並列ツール呼び出し |
| NFR-02 (5 秒写真判定) | C5 | Bedrock マルチモーダル一回呼び出し |
| NFR-04 (外部 API 障害フォールバック) | C2, C3 | Cache fallback、外部 API timeout 設定 |
| NFR-06 (アレルギー False Negative ゼロ) | C3 | Agent 出力後の二重ルールベースフィルタ |
| NFR-07 (透明性) | C3, C1 | 罠候補に before/after 提示データ |
| NFR-08 (写真即削除) | C5 | `deletePhotoData` を return 直前に呼ぶ |
| NFR-09 (位置情報非永続) | C1, C2 | リクエスト中のみ、DDB 永続化なし |
| NFR-10, NFR-11 (PBT 部分適用) | C3 (NutritionCalc, TrapJudge) | 純粋関数化、ジェネレータ整備 |
| NFR-12 (AWS 稼働) | C2〜C6 | すべて AWS マネージドサービス |
| NFR-13 (Bedrock Agents 中心) | C3 | Agent + Action Groups |
| NFR-14 (iOS のみ) | C1 | Swift / SwiftUI |
