# Execution Plan — ユルメシ / YuruMeshi

## 0. プロジェクト概要

- **Project Type**: Greenfield（新規）
- **Project Name**: ユルメシ / YuruMeshi
- **Hackathon**: AWS Summit Japan 2026 AI-DLC ハッカソン
- **Theme**: 人をダメにするサービス
- **Tagline**: 食事の主導権、AIに明け渡そう

---

## 1. Detailed Analysis Summary

### 1.1 Transformation Scope
N/A — Greenfield プロジェクトのため、既存コードからの変換は不要

### 1.2 Change Impact Assessment

| 影響領域 | 該当 | 内容 |
|---|---|---|
| User-facing changes | ✅ Yes | iOS アプリ（Swift / SwiftUI）の新規開発。Web は将来拡張のためハッカソン期間中は対象外 |
| Structural changes | ✅ Yes | 新規システム構築（バックエンド + フロントエンド + AI オーケストレーション） |
| Data model changes | ✅ Yes | 提案 / 履歴 / プロフィール / モード / 罠状態などの新規データモデル |
| API changes | ✅ Yes | Bedrock Agents（マルチツール）、Google Places API、Web 検索、栄養計算 API、履歴 API |
| NFR impact | ✅ Yes | 1s 初期表示 / 8s AI 追加提案 / 5s 写真判定 / アレルギー False Negative ゼロ / 1000ユーザー同時 |

### 1.3 Component Relationships
N/A — Greenfield プロジェクト

### 1.4 Risk Assessment

- **Risk Level**: **Medium-High**
- **理由**:
  - 新規技術スタック（Bedrock Agents の本格運用は新領域）
  - Safety 要件（アレルギー除外100% = False Negative ゼロ）が業務不変条件として存在
  - タイトな期限（書類審査まで実質1日）
- **Rollback Complexity**: **Easy**（本番運用前のため、ロールバックリスクはほぼなし）
- **Testing Complexity**: **Moderate-Complex**（PBT 部分適用、栄養計算 / アレルギー除外 / モード閾値 / 罠発動条件にプロパティテスト必須）

---

## 2. ハッカソン マイルストーン × ステージ対応

| 期日 | マイルストーン | 必要な完了ステージ |
|---|---|---|
| **2026-05-10 (土)** | 書類審査締切 | INCEPTION 全ステージ完了（GitHub に Inception artifacts 提出） |
| **2026-05-30 (土)** | 予選会 MVP | CONSTRUCTION の Per-Unit Loop + Build and Test を MVP 範囲で完了 |
| **2026-06-26 (金)** | 決勝デモ | AWS デプロイ済み、フル機能動作 |

---

## 3. Workflow Visualization

```mermaid
flowchart TD
    Start(["ユーザーリクエスト"])

    subgraph INCEPTION["初期化フェーズ"]
        WD["ワークスペース検出<br/><b>完了</b>"]
        RE["リバースエンジニアリング<br/><b>不要</b>"]
        RA["要件分析<br/><b>完了</b>"]
        US["ユーザーストーリー<br/><b>完了</b>"]
        WP["ワークフロー計画<br/><b>進行中</b>"]
        AD["アプリケーション設計<br/><b>実施</b>"]
        UG["ユニット生成<br/><b>実施</b>"]
    end

    subgraph CONSTRUCTION["構築フェーズ・Unit毎ループ"]
        FD["機能設計<br/><b>Unit毎に実施</b>"]
        NFRA["NFR要件<br/><b>Unit毎に実施</b>"]
        NFRD["NFR設計<br/><b>Unit毎に実施</b>"]
        ID["インフラ設計<br/><b>Unit毎に実施</b>"]
        CG["コード生成<br/>計画+生成<br/><b>Unit毎に実施</b>"]
        BT["ビルド・テスト<br/><b>実施</b>"]
    end

    subgraph OPERATIONS["運用フェーズ"]
        OPS["運用<br/><b>未実装・将来拡張</b>"]
    end

    Start --> WD
    WD --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG -.->|次のUnit| FD
    CG --> BT
    BT -.-> OPS
    BT --> End(["完了"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### テキスト版（Mermaid が表示できない環境向けフォールバック）

```
🔵 初期化フェーズ
- ワークスペース検出: ✅ 完了 (2026-05-08)
- リバースエンジニアリング: ⏭️ 不要・Greenfield のため
- 要件分析: ✅ 完了 (2026-05-08)
- ユーザーストーリー: ✅ 完了 (2026-05-09)
- ワークフロー計画: 🔄 進行中
- アプリケーション設計: 🟧 実施・新規コンポーネント設計が必要
- ユニット生成: 🟧 実施・複数 Unit への分解が必要

🟢 構築フェーズ・Unit 毎ループ・各 Unit で順次実行
- 機能設計: 🟧 Unit 毎に実施・複雑な業務ロジックあり
- NFR 要件: 🟧 Unit 毎に実施・性能/Safety NFR あり
- NFR 設計: 🟧 Unit 毎に実施・NFR パターン適用
- インフラ設計: 🟧 Unit 毎に実施・AWS 構成設計
- コード生成: 🟢 Unit 毎に実施・常時実行
- ビルド・テスト: 🟢 実施・常時実行

🟡 運用フェーズ
- 運用: ⚪ 未実装・将来拡張
```

---

## 4. Phases to Execute

### 🔵 INCEPTION PHASE

| ステージ | 状態 | 判断根拠 |
|---|---|---|
| Workspace Detection | ✅ COMPLETED | 自動実行ステージ。Greenfield 判定済み |
| Reverse Engineering | ⏭️ N/A | Greenfield のため不要 |
| Requirements Analysis | ✅ COMPLETED | requirements.md / aidlc-state.md / audit.md にて記録 |
| User Stories | ✅ COMPLETED | personas.md / stories.md にて記録（13 ストーリー、5 ジャーニー章） |
| Workflow Planning | 🔄 IN PROGRESS | この文書 |
| **Application Design** | 🟧 **EXECUTE** | 新規コンポーネント（提案エンジン / 罠エンジン / 履歴 / プロフィール / 認証 / Agents 構成）の設計が必要。コンポーネント間依存とサービス層を明示する必要あり |
| **Units Generation** | 🟧 **EXECUTE** | 13 ユーザーストーリーを並行開発可能な Unit に分解する必要。フロントエンド / バックエンド / Agents / DB スキーマ / インフラの 5〜8 Unit が想定される |

### 🟢 CONSTRUCTION PHASE（Per-Unit Loop）

各 Unit ごとに以下のサイクルを回す（Units Generation で抽出された Unit ごと）:

| ステージ | 状態 | 判断根拠 |
|---|---|---|
| **Functional Design** | 🟧 **EXECUTE per unit** | 複雑な業務ロジックあり（モード × 罠 × バランス × アレルギー）。詳細業務設計が必要 |
| **NFR Requirements** | 🟧 **EXECUTE per unit** | NFR-01a/b（性能）、NFR-06（安全）、PBT 適用要件あり。ユニットごとに NFR を再評価する必要 |
| **NFR Design** | 🟧 **EXECUTE per unit** | 事前計算キャッシュ / 段階的差し替え / アレルギー二重チェックなどのパターンを設計に組み込む必要 |
| **Infrastructure Design** | 🟧 **EXECUTE per unit** | Bedrock Agents / Lambda / DynamoDB / API Gateway / S3 等、AWS リソースのマッピングが必要 |
| **Code Generation** | 🟢 **EXECUTE per unit (ALWAYS)** | コード生成は常に実行 |
| **Build and Test** | 🟢 **EXECUTE (ALWAYS)** | 全 Unit のビルド・テスト統合 |

### 🟡 OPERATIONS PHASE

| ステージ | 状態 | 判断根拠 |
|---|---|---|
| Operations | ⚪ PLACEHOLDER | 現時点では未実装。決勝（6/26）以降のフェーズで検討 |

---

## 5. Adaptive Detail Levels

| ステージ | 推奨 Depth | 理由 |
|---|---|---|
| Application Design | **Standard** | 5〜8 個の主要コンポーネント、それぞれの責務とインターフェースを記述 |
| Units Generation | **Standard** | 並行開発のための分解と依存関係。Story-Unit マッピング |
| Functional Design (per unit) | **Standard** ※Safety Unit のみ Comprehensive | 大半は Standard で十分。アレルギー除外フィルタ Unit と栄養スコア計算 Unit は **Comprehensive**（業務不変条件のため） |
| NFR Requirements (per unit) | **Standard** | Unit ごとに該当 NFR を引き当て |
| NFR Design (per unit) | **Standard** | 既知のパターン適用が中心 |
| Infrastructure Design (per unit) | **Standard** | AWS 標準構成への当てはめ |
| Code Generation (per unit) | **Standard** | 通常実装。アレルギー Safety と PBT 部分は重点 |

---

## 6. Multi-Module Coordination
N/A — Greenfield かつ単一プロダクトのため、複数モジュール間調整は不要。ただし Units Generation で複数 Unit に分解された後は、Unit 間依存と並列実装可能性を Application Design で整理する。

---

## 7. Estimated Timeline（書類審査までの動き）

### 書類審査提出（2026-05-10 23:59）まで

| 残ステージ | 想定時間 |
|---|---|
| Workflow Planning（承認待ち） | 〜30分 |
| Application Design | 1〜2時間 |
| Units Generation | 1〜2時間 |
| GitHub リポジトリ整備 + 提出 | 30〜60分 |
| **合計** | **約 3〜5 時間** |

→ 残り時間（実質丸1日）で十分達成可能。

### 予選会（2026-05-30）まで

CONSTRUCTION フェーズ（Per-Unit Loop）+ Build and Test。MVP 実装期間として約 3 週間。

### 決勝（2026-06-26）まで

予選会通過後に AWS デプロイ + 機能拡張 + リハーサル。約 4 週間。

---

## 8. Success Criteria

### 8.1 書類審査通過の基準（自己評価）

| 評価軸 | 提出物の貢献 |
|---|---|
| ビジネス意図の明確さ | requirements.md §2 Vision、§8 Success Criteria、§10 評価軸マッピング / personas.md ペルソナ詳細 / stories.md §10 評価軸貢献 |
| Unit分解の適切さ | execution-plan.md §4（このドキュメント）/ Units Generation 成果物 / Application Design 成果物 |
| 創造性とテーマ適合性 | requirements.md §2.1 三層構造 / stories.md §8 三層構造 × ストーリー マトリクス / 「許し」「罠」「選ばないでよい」のフレーミング |

### 8.2 予選会 MVP の判定条件

要件文書 §8.2 に記載の通り:
- ユーザーがアプリを開いて、1 秒以内に初期提案（事前計算キャッシュ）が表示される
- AI 駆動のパーソナライズされた最終提案が 8 秒以内に追加カードとして提示される
- 写真を撮ると栄養が記録される
- モードを切り替えると提案傾向が変わる
- 連続ヘルシー後に罠が発動する例を再現できる

### 8.3 決勝デモの判定条件

要件文書 §8.3 に記載の通り:
- 上記 + 飲み会カレンダー連携の罠発動デモ
- 過去 7 日のバランス可視化
- 1000人スケール想定の AWS デプロイ済み環境

---

## 9. Quality Gates

各ステージ移行時の品質ゲート:

| ゲート | チェック項目 |
|---|---|
| Inception → 書類提出 | requirements.md / personas.md / stories.md / application-design.md / unit-of-work.md / execution-plan.md がすべて GitHub 公開リポジトリに揃っている |
| Inception → Construction | Application Design と Units Generation の承認済み、Unit 間依存が明示されている |
| Per-Unit 完了 | Functional Design / NFR / Infrastructure / Code Generation が完了し、Acceptance Criteria を満たすテストが通る |
| Construction → デモ | 全 Unit のビルド成功、統合テスト通過、AWS デプロイ済み |
