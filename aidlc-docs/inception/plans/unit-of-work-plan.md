# Unit of Work Plan — ユルメシ / YuruMeshi

## 0. Overview

本プランは Units Generation ステージ（Inception 最終ステージ）の作業手順書です。Part 1（Planning）として §1 の質問に回答頂き、確定後に §2 のアーティファクト生成（Part 2）を実行します。

### 前提（Application Design から既に確定済み）
- 粗め 6 コンポーネント: C1 iOS / C2 BFF / C3 Bedrock Agent / C4 事前計算 / C5 写真分析 / C6 DataStore+Cognito
- 7 サービス論理境界: S1 ProposalService / S2 HistoryService / S3 ProfileService / S4 TrapService / S5 NutritionService / S6 PrecomputeService / S7 AuthService
- 提示済み Unit 候補: U1〜U7（component-dependency.md §5）
- チーム: 2〜4 名（AWS 経験あり）

---

## 1. Methodology — 分解の方針

各 `[Answer]:` タグの後に英字（A〜X）で回答してください。

### Question 1: Unit 分解戦略

13 ユーザーストーリーをどう Unit に束ねますか？

A) **コンポーネント駆動**: 6 コンポーネント（C1〜C6）をベースに 5〜6 Unit に再編。コンポーネント＝Unit に近い (Recommended)
B) **サービス駆動**: 7 論理サービス（S1〜S7）を Unit に。よりビジネス機能寄り
C) **ストーリー駆動**: ストーリー集合ごとに Unit を切る（章単位など）
D) **ハイブリッド**: 基盤系はコンポーネント駆動、業務系はサービス駆動
E) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 2: Unit 数（チーム並行性 vs 細かさ）

チームが 2〜4 名なので、それに合わせた粒度を選びます。

A) **5 Units**: 2〜4 名で並行作業可能、各 Unit が手に余らないサイズ (Recommended)
B) **7 Units**: 各 Unit の責務が明確、ただし 4 名でも 1 人 2 Unit を持つことになる
C) **3 Units**: 大きめ（フロント / バックエンド / インフラ など）、1 人で複数機能を担う前提
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 3: Inter-Unit Communication（Unit 間通信パターン）

A) **完全同期**: REST / Lambda Invoke / Bedrock Invoke の直接呼び出しのみ。シンプル、デバッグ容易 (Recommended for hackathon)
B) **イベント駆動**: EventBridge / SNS / SQS でメッセージング。疎結合だが学習コスト
C) **ハイブリッド**: 同期を基本とし、写真分析や事前計算などの非同期処理だけイベント駆動
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

### Question 4: Code Organization（リポジトリ構成）

書類審査の提出物は GitHub 公開リポジトリ。チーム並列作業との両立がポイント。

A) **Monorepo**: 全 Unit を 1 リポジトリに、ディレクトリで分離。レビュー / CI / 提出物管理が楽 (Recommended for hackathon)
B) **Multi-repo**: 各 Unit が独立リポジトリ。並列性は最大、ただし提出物管理が複雑
C) **2 リポジトリ分割**: iOS とバックエンドだけ分ける（クライアント vs サーバー）
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Question 5: Team Ownership Pattern（Unit の担当配分）

A) **1 Unit = 1 Owner（並列開発最大化）**: 各 Unit に担当 1 名、レビューはペア。並列性最大 (Recommended)
B) **ペアリング（2 人 1 Unit）**: 各 Unit に 2 人ペア、進捗は遅いが品質高い
C) **フリースタイル（タスク単位で動く）**: Unit の所有権は持たず、タスクボードから取る
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## 2. Generation Steps — Part 2 で実行するチェックリスト

承認後に Part 2 で実行する作業です。

### 2.1 Unit 定義
- [x] `aidlc-docs/inception/application-design/unit-of-work.md` を作成
- [x] 確定した Unit 数（Q2 回答）に基づき、各 Unit の「名前 / 範囲 / 含むコンポーネント / 含むサービス / 主要責務」を定義
- [x] **Greenfield multi-unit**: コード組織戦略（Q4 回答に従ったディレクトリ構造）を `unit-of-work.md` に記載
- [x] チーム担当配分（Q5 回答に従った Unit Owner マッピング案）を併記

### 2.2 Unit 依存関係
- [x] `aidlc-docs/inception/application-design/unit-of-work-dependency.md` を作成
- [x] Unit 間依存マトリクス
- [x] Mermaid 図で可視化
- [x] 依存に基づく実装順序（critical path）の提示
- [x] 並列化可能箇所の明示

### 2.3 Unit × ストーリー マッピング
- [x] `aidlc-docs/inception/application-design/unit-of-work-story-map.md` を作成
- [x] 13 ストーリー（US-01〜US-13）を Unit に割り当て
- [x] 各 Unit が担当する FR/NFR の集合を整理
- [x] **ストーリー漏れ・重複チェック**

### 2.4 整合性チェック
- [x] 全コンポーネント（C1〜C6）が Unit のいずれかに属することを確認
- [x] 全サービス（S1〜S7）が Unit のいずれかに属することを確認
- [x] 全ストーリー（US-01〜US-13）が Unit に割り当てられていることを確認
- [x] aidlc-state.md の Stage Progress を更新（Inception 完了マーク）

---

## 3. Decision Records (Part 1 で確定する内容)

| 項目 | 確定内容 |
|---|---|
| Unit 分解戦略 | **A: コンポーネント駆動**（C1〜C6 を 5 Unit に再編） |
| Unit 数 | **A: 5 Units**（U1 iOS / U2 BFF / U3 Agent / U4 Workers / U5 基盤） |
| Inter-Unit Communication | **C: ハイブリッド**（同期基本、事前計算は EventBridge 駆動） |
| Code Organization | **A: Monorepo**（packages/ 以下に各 Unit を配置） |
| Team Ownership Pattern | **C: フリースタイル**（Unit Owner 固定なし、タスクベース） |

---

**回答お願いします**: Q1〜Q5 すべての `[Answer]:` タグに記入してください。完了したら「done」と教えてください。回答を確認次第、矛盾・曖昧さがあれば追加質問、なければ Part 2 Generation の承認待ちに移ります。
