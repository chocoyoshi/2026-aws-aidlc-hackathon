# Services — ユルメシ / YuruMeshi

## 0. サービス境界の考え方

「コンポーネント」（components.md）が物理的な配置単位だとすると、「サービス」は**論理的なビジネスケイパビリティ**の単位です。本プロジェクトでは Bedrock Agent のツール群と Lambda 群を、機能で論理的にグループ化したものをサービスと定義します。

---

## 1. サービス一覧

| ID | サービス名 | 主担当 | 主要責務 |
|---|---|---|---|
| S1 | **ProposalService** | C3 (Bedrock Agent) + C2 (BFF) | 提案の組み立てと配信。即時提案 / パーソナライズ提案 / チャット代替提案 |
| S2 | **HistoryService** | C2 + C5 + C6 | 食事履歴の保管・取得。写真からの自動記録、訪問推定、週次集計 |
| S3 | **ProfileService** | C2 + C6 | ユーザープロフィールの管理。アレルゲン / モード / 嗜好 / 食事制限 |
| S4 | **TrapService** | C3 (Action Group: TrapJudge) | 罠の発動判定。連続ヘルシー検知、イベント連動、チートデー枠管理、透明性データ生成 |
| S5 | **NutritionService** | C3 (Action Group: NutritionCalc) | 栄養計算。メニュー名 → カロリー/PFC、モード閾値による厳しさ制御 |
| S6 | **PrecomputeService** | C4 (EventBridge + Lambda) | 暫定提案の事前計算。NFR-01a 達成のための立役者 |
| S7 | **AuthService** | C6 (Cognito) | 認証。Sign in with Apple Federation、トークン発行・検証 |

---

## 2. 各サービスの詳細

### S1: ProposalService

#### 提供インターフェース
- 即時提案取得（GET /v1/proposal/instant）
- パーソナライズ提案取得（GET /v1/proposal/personalized）
- チャット代替提案（POST /v1/proposal/chat）

#### 内部 orchestration
- 即時: Cache Hit → 即返却 / Miss → ColdStartSeed
- パーソナライズ: Bedrock Agent (C3) を呼び出し、内部で UserContext / PlaceSearch / WebSearch / NutritionCalc / TrapJudge を順次・並列で実行
- チャット代替: 同 Agent に追加コンテキストを渡して再 invoke

#### 依存サービス
- HistoryService (過去履歴を取得)
- ProfileService (アレルゲン・モード取得)
- TrapService (罠判定)
- NutritionService (栄養推定)

---

### S2: HistoryService

#### 提供インターフェース
- 写真投稿による履歴自動記録（POST /v1/history/photo）
- 週次バランス取得（GET /v1/history/weekly）
- 訪問推定（内部、ProposalService から参照）

#### 内部 orchestration
- 写真投稿時: C5（写真分析ジョブ）を呼び出し → 推定栄養を取得 → C6.History に書き込み → 訪問判定 → C6.Cache 更新
- 週次取得時: C6.History を userId-mealtime-timestamp-index で取得 → 集計

#### 依存サービス
- NutritionService (写真分析後の栄養補正があれば)
- ProfileService (モード閾値の参照)

---

### S3: ProfileService

#### 提供インターフェース
- プロフィール取得（GET /v1/profile）
- プロフィール更新（PUT /v1/profile）
- 全データ削除（DELETE /v1/account）
- モード切替（PUT /v1/mode）

#### 内部 orchestration
- 取得・更新: C6.User の単純 CRUD
- 削除: C6 の全テーブル（User / History / Cache / TrapState）から該当 userId のレコードを削除

#### 依存サービス
- AuthService（呼び出し時にトークン検証で userId 解決）

---

### S4: TrapService

#### 提供インターフェース（内部のみ、ProposalService から呼ばれる）
- `judgeTrapEligibility(userId, candidate, calendarEvents)` → 罠発動可否
- `forecastBalanceImpact(userId, candidate, daysRemaining)` → before/after PFC
- `getCurrentTrapState(userId)` → 連続日数 / チートデー枠

#### 業務不変条件
- **FR-12**: 連続 3 日以上ヘルシー → 罠候補追加
- **FR-13**: 飲み会後 ±30 分 → イベント連動罠
- **FR-14**: チートデー枠を超える罠は提案しない
- **NFR-07**: 罠採用時の影響を before/after で可視化（透明性）
- **NFR-11**: PBT 適用対象（業務不変条件のテスト）

#### 状態管理
- C6.TrapState テーブルに `healthyDayStreak`, `lastTrapAt`, `cheatBudgetRemaining` を保持
- 履歴更新時に再計算（HistoryService から呼び出される）

---

### S5: NutritionService

#### 提供インターフェース（内部のみ）
- `estimateNutrition(menuName, storeName?)` → calories, protein, fat, carbs, confidence
- `applyModeFilter(candidates, mode)` → モード閾値でフィルタ

#### 業務不変条件
- カロリーは常に 0 以上
- PFC 比率の合計は 100%
- 同じメニューを 2 倍の量入力したら栄養値も 2 倍（線形性）
- **FR-11**: 修行モードの提案カロリーは、やさしめモードより統計的有意に低い
- **NFR-10, NFR-11**: PBT 主要適用対象（純粋関数）

#### 実装メモ
- Bedrock Agent から呼ばれるツール（純粋関数）
- 内部キャッシュで同一メニュー名の重複呼び出しを抑える

---

### S6: PrecomputeService

#### 提供インターフェース
- スケジューラ起動（EventBridge）→ 自動実行のみ

#### スケジュール
| トリガー | 時刻 | 対象 |
|---|---|---|
| 前夜バッチ | 22:00 | 翌朝・翌昼の暫定提案 |
| 朝バッチ | 7:00 | 当日昼の最終確定 |
| 昼直前 | 11:00 | 直前の更新 |
| 夕方 | 17:00 | 当日夕食の暫定提案 |

#### 内部 orchestration
1. アクティブユーザーリストを C6.User から取得
2. 並列で各ユーザーの ProposalService を呼ぶ（reserved concurrency で同時実行を制限）
3. 結果を C6.Cache に書き込み（TTL 設定）

#### 依存サービス
- ProposalService（Agent invoke）
- ProfileService（アクティブユーザーの判定）

---

### S7: AuthService

#### 提供インターフェース
- Sign in with Apple Federation（クライアント主導）
- Identity Token 発行・検証（Cognito 標準機能）

#### 実装
- AWS Cognito User Pool
- Apple ID Provider Configuration
- API Gateway Authorizer で自動検証

#### セキュリティ要件
- Identity Token の有効期限は 1 時間（標準）
- Refresh Token は 30 日（標準）
- iOS 側で Keychain に格納

---

## 3. サービス間の orchestration 概観

### 即時提案リクエスト（NFR-01a 達成パターン）

```
[iOS] → [BFF/ProposalService] → [DataStore.Cache] → 返却
                ↓ Cache miss
        [ColdStartSeed (内蔵)]
```

### パーソナライズ提案リクエスト（NFR-01b 達成パターン）

```
[iOS] → [BFF/ProposalService] → [Bedrock Agent] ─┬→ [PlaceSearch (Google Places)]
                                                  ├→ [HistoryService]
                                                  ├→ [ProfileService]
                                                  ├→ [NutritionService]
                                                  └→ [TrapService]
              ↓ 統合
        [BFF] → [iOS] (8秒以内)
```

### 写真記録リクエスト（NFR-02 達成パターン）

```
[iOS] → [BFF] → [HistoryService] → [PhotoAnalysisJob (Bedrock multimodal)]
                                              ↓
                                    [DataStore.History 書き込み]
                                              ↓
                                    [TrapService に状態更新通知]
                                              ↓
                                    [iOS] (5秒以内)
```

### 事前計算（バッチ）

```
[EventBridge cron] → [PrecomputeService]
                          ↓ 並列
         各ユーザーごとに [ProposalService.generatePersonalized]
                          ↓
                  [DataStore.Cache 書き込み]
```

---

## 4. サービス × ストーリー マッピング

| ストーリー | 主要サービス |
|---|---|
| US-01 オンボーディング | S3 ProfileService, S7 AuthService |
| US-02 0秒提案表示 | S1 ProposalService, S6 PrecomputeService |
| US-03 AI 追加提案 | S1 ProposalService |
| US-04 一発提案コア | S1 ProposalService |
| US-05 追加チャット | S1 ProposalService |
| US-06 モード切替 | S3 ProfileService, S5 NutritionService |
| US-07 アレルギー除外 | S1 ProposalService（post-filter） |
| US-08 ナビ起動 | （C1 内部、サービス層には依存しない） |
| US-09 連続ヘルシー罠 | S4 TrapService |
| US-10 飲み会後シメ罠 | S4 TrapService |
| US-11 罠の透明性 | S4 TrapService |
| US-12 写真記録 | S2 HistoryService |
| US-13 週次バランス | S2 HistoryService |

→ 全 13 ストーリーが 7 サービスのいずれかでカバーされている ✅
