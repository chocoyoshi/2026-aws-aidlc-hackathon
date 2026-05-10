# ユルメシ / YuruMeshi

> **食事の主導権、AIに明け渡そう。**

AWS Summit Japan 2026 AI-DLC ハッカソン エントリー。テーマ「**人をダメにするサービス**」。

---

## このリポジトリは何か

「ユルメシ」は、食事を考える負担をできる限り AI が肩代わりしてくれる iOS アプリです。仕事帰りで疲れて「もう考えたくない」となったユーザーが、アプリを開けば即座に「今のおすすめ」が見える。**自炊しなくても外食で栄養バランスを成立させる**という思想で、食事に関する罪悪感そのものをユーザーから取り除きます。決定権はあくまでユーザーが持ち、アプリは「選ばないで済む」状態を作ることに徹します。

本リポジトリには、AI-DLC（AI-Driven Development Life Cycle）の Inception フェーズで生成したすべてのドキュメントが含まれています。書類審査の評価軸 3 軸（**ビジネス意図の明確さ / Unit分解の適切さ / 創造性とテーマ適合性**）に対する成果物のマッピングは [§ 評価軸への貢献マッピング](#評価軸への貢献マッピング) を参照してください。

---

## 「人をダメにする」三層構造

| 階層 | 役割 | 具体表現 |
|---|---|---|
| 🥇 **主軸: 許し** | 罪悪感の解放 | 「自炊しなくていい」「外食でも栄養とれる」「真面目にやらなくていい」 |
| 🥈 **戦術: 罠** | 堕落への積極的誘導 | 連続ヘルシー検知後の誘惑投下、飲み会後のシメ提案、深夜スタバ提案 |
| 🥉 **UX: 選ばないでよい** | 意思決定の負担をアプリが肩代わり | 開いた瞬間に答えがある、選択肢を選ばないで良い、考える必要がない |

詳細: [aidlc-docs/inception/requirements/requirements.md § 2](./aidlc-docs/inception/requirements/requirements.md)

---

## ターゲットユーザー

| ペルソナ | キーフレーズ |
|---|---|
| **翼さん（28歳・営業）** | 「とりあえず生きてはいるけど、ちゃんとできてない」 |
| **ミナさん（32歳・エンジニア）** | 「ちゃんとしようとして、毎回挫折してる」 |

詳細: [aidlc-docs/inception/user-stories/personas.md](./aidlc-docs/inception/user-stories/personas.md)

---

## アーキテクチャ概観

```mermaid
flowchart LR
    subgraph CLIENT["クライアント"]
        iOS["U1 iOS アプリ<br/>Swift / SwiftUI"]
    end

    subgraph BACKEND["AWS バックエンド"]
        BFF["U2 BFF / API<br/>API Gateway + Lambda"]
        Agent["U3 提案エージェント<br/>Bedrock Agent + Action Groups"]
        Workers["U4 ワーカー<br/>事前計算 + 写真分析"]
        Base["U5 データ・認証基盤<br/>DynamoDB + Cognito"]
    end

    iOS --> BFF
    iOS --> Base
    BFF --> Agent
    BFF --> Workers
    BFF --> Base
    Agent --> Base
    Workers --> Agent
    Workers --> Base

    style iOS fill:#FFE0B2,stroke:#E65100,stroke-width:2px,color:#000
    style BFF fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style Agent fill:#BBDEFB,stroke:#1565C0,stroke-width:2px,color:#000
    style Workers fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style Base fill:#F8BBD0,stroke:#AD1457,stroke-width:2px,color:#000
    style CLIENT fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#000
    style BACKEND fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

5 Unit + Bedrock Agents 中心構成。詳細は [aidlc-docs/inception/application-design/application-design.md](./aidlc-docs/inception/application-design/application-design.md) を参照。

---

## 主要な NFR / 設計選択

| 項目 | 選択 |
|---|---|
| 初期表示時間 | **1 秒以内**（事前計算キャッシュから） |
| AI 追加提案 | **8 秒以内**（暫定提案を残したまま追加カードとして提示、勝手に差し替えない） |
| 写真からの栄養推定 | **5 秒以内**（Bedrock マルチモーダル直接呼び出し） |
| アレルギー除外 | **False Negative ゼロ要件**（業務不変条件、PBT 適用対象） |
| 写真の永続化 | **しない**（推論直後にメモリから削除） |
| プラットフォーム | iOS のみ（Web は将来拡張） |
| AI フレームワーク | Amazon Bedrock Agents（Claude Sonnet 4.6 ベース、複数ツール束ね） |

---

## ドキュメント構成

### 🔵 Inception フェーズ成果物

| カテゴリ | ファイル | 内容 |
|---|---|---|
| **要件** | [requirements.md](./aidlc-docs/inception/requirements/requirements.md) | Vision / 19 機能要件 / 14 非機能要件 / 6 将来拡張 / 5 リスク |
| **ユーザー** | [personas.md](./aidlc-docs/inception/user-stories/personas.md) | 翼さん / ミナさん の典型的 1 日と動機 |
|  | [stories.md](./aidlc-docs/inception/user-stories/stories.md) | 13 ユーザーストーリー × Job Story 形式 × Given-When-Then 受入基準 |
| **設計** | [application-design.md](./aidlc-docs/inception/application-design/application-design.md) | 6 コンポーネント / 7 サービス / 主要シーケンス図 / Safety 設計 |
|  | [components.md](./aidlc-docs/inception/application-design/components.md) | コンポーネント詳細 |
|  | [component-methods.md](./aidlc-docs/inception/application-design/component-methods.md) | メソッドシグネチャ + DDB スキーマ |
|  | [services.md](./aidlc-docs/inception/application-design/services.md) | 7 サービスの論理境界 |
|  | [component-dependency.md](./aidlc-docs/inception/application-design/component-dependency.md) | 依存マトリクス + シーケンス図 |
| **Unit 分解** | [unit-of-work.md](./aidlc-docs/inception/application-design/unit-of-work.md) | 5 Unit 定義 + Monorepo 構成 |
|  | [unit-of-work-dependency.md](./aidlc-docs/inception/application-design/unit-of-work-dependency.md) | Unit 間依存 + 実装順序 |
|  | [unit-of-work-story-map.md](./aidlc-docs/inception/application-design/unit-of-work-story-map.md) | 13 ストーリー × 5 Unit マッピング |
| **計画** | [execution-plan.md](./aidlc-docs/inception/plans/execution-plan.md) | 全体実行プラン + マイルストーン |
| **状態** | [aidlc-state.md](./aidlc-docs/aidlc-state.md) | ステージ進捗トラッキング |
| **監査** | [audit.md](./aidlc-docs/audit.md) | 全意思決定の時系列ログ |

### 🟢 Construction フェーズ（5/30 予選会 MVP に向けて、書類審査通過後に着手）

`aidlc-docs/construction/` 配下に Functional Design / NFR Design / Infrastructure Design / Code Generation / Build and Test の成果物が生成される予定です。

---

## 評価軸への貢献マッピング

書類審査の評価軸 3 軸に対する本リポジトリの成果物の対応:

| 評価軸 | 主要な貢献ドキュメント | 強み |
|---|---|---|
| **ビジネス意図の明確さ** | requirements.md § 2 Vision / personas.md / stories.md § 10 | 「許し」を主軸にした三層構造、2 ペルソナの具体化、B2C フリーミアム + 店舗送客のマネタイズハイブリッド |
| **Unit分解の適切さ** | application-design.md / unit-of-work.md / unit-of-work-story-map.md | 6 コンポーネント → 5 Unit → 13 ストーリー × 全 19 FR の双方向トレーサビリティ |
| **創造性とテーマ適合性** | requirements.md § 2.1 / stories.md § 8 三層構造マトリクス | 「自炊しなくていい」許し、罠の透明性、選ばないでよい UX、PBT で守るアレルギー Safety、Bedrock Agents 中心の独自アーキテクチャ |

---

## ハッカソンマイルストーン

| 期日 | マイルストーン | 状態 |
|---|---|---|
| 2026-05-10 | 書類審査締切 | **🟡 提出準備中**（本リポジトリ） |
| 2026-05-30 | 予選会 MVP @ 麻布台ヒルズ | ⏳ Construction フェーズで実装 |
| 2026-06-26 | 決勝デモ @ 幕張メッセ | ⏳ AWS デプロイ済みフル機能 |

---

## AI-DLC プロセスについて

本プロジェクトは AWS の **AI-Driven Development Life Cycle（AI-DLC）** を全面的に実践しています。Inception フェーズの 6 ステージ（Workspace Detection / Requirements Analysis / User Stories / Workflow Planning / Application Design / Units Generation）をすべて承認ゲート付きで実行し、各ステージの成果物を [aidlc-docs/](./aidlc-docs/) に配置しています。意思決定の経緯は [audit.md](./aidlc-docs/audit.md) に時系列で記録しています。

---

## ライセンス / その他

- ハッカソン提出用リポジトリ
- 書類審査時点では実装コード未着手（Inception 段階）
- 著作権・利用規約は決勝までに整備予定
