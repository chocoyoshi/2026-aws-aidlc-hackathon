# AI-DLC State Tracking

## Project Information
- **Project Name**: ユルメシ / YuruMeshi (working title — チームアンケートで変更の可能性あり)
- **Project Tagline**: 食事の主導権、AIに明け渡そう。
- **Project Type**: Greenfield
- **Start Date**: 2026-05-08T00:25:00Z
- **Submission Deadline**: 2026-05-10T23:59:59+09:00 (AWS Summit Japan 2026 AI-DLC Hackathon書類審査)
- **Current Phase**: INCEPTION ✅ Completed
- **Current Stage**: 書類審査提出準備（GitHub リポジトリ整備）
- **Next Phase**: CONSTRUCTION（書類審査通過後 / 5/10 提出後）

## Workspace State
- **Existing Code**: No
- **Programming Languages**: N/A (no source yet)
- **Build System**: N/A
- **Project Structure**: Empty
- **Reverse Engineering Needed**: No
- **Workspace Root**: /workspace

## Code Location Rules
- **Application Code**: Workspace root (NEVER in aidlc-docs/)
- **Documentation**: aidlc-docs/ only
- **Structure patterns**: See code-generation.md Critical Rules

## Extension Configuration
| Extension | Enabled | Mode | Decided At |
|---|---|---|---|
| security/baseline | No | — | Requirements Analysis (2026-05-08) |
| testing/property-based | Yes | Partial | Requirements Analysis (2026-05-08) |

**Notes**:
- `security/baseline` は本ハッカソンの PoC 性質を考慮して非適用。書類の NFR セクションでプライバシー方針として最低限の取り扱いを明記する。
- `testing/property-based` は Partial モード。PBT-02（Round-Trip）, PBT-03（Invariant）, PBT-07（Generator Quality）, PBT-08（Shrinking）, PBT-09（Framework Selection）が強制対象。栄養スコア計算とアレルギー除外フィルタを主な PBT 適用箇所とする。

## Concept Snapshot (confirmed)
- **Tagline**: 食事の主導権、AIに明け渡そう
- **Key Message Pillar**: **「許し」**（自炊しなくていい・外食でも栄養とれる、という罪悪感の解放）
- **Theme fit (人をダメにする)**: 罪悪感の解放を主軸に、罠による堕落誘導と「選択肢を選ばないで良い」UXで補強
- **MVP Scope (書類審査時宣言)**: 提案エンジン + 罠発動（連続ヘルシー検知 + イベント連動）+ モード切替 + 写真ベース食事記録 + ナビ起動
- **Future Roadmap (書類で言及)**: 予約自動化 / Uber Eats フォールバック / Apple Watch 連携 / 通知 / レシート連携 / **ヘルスアプリ連携（体重トレンドからの自動調整）**
- **Target Personas**: ① しっかりしようとしているが生活が乱れがちな社会人、② 自炊罪悪感層
- **Modes**: 修行 / そこそこ / やさしめ
- **Channel**: iOS アプリ（Swift / SwiftUI）。ハイブリッドUX：ワンタップでデフォルト提示、必要に応じて追加チャット。Web 版は将来拡張
- **Data Source Strategy**: Bedrock Agents をハブに Google Places API + Web検索を両方ツールとして持つハイブリッド構成
- **AWS Service Strategy**: Bedrock Agents 中心
- **Monetization**: B2C フリーミアム + 店舗送客（食べログ的）のハイブリッド
- **Differentiation**: 既存サービスは「ユーザーが選ぶ」前提、本サービスは「選ばない」前提に設計

## Stage Progress
| Stage | Status | Completed At |
|---|---|---|
| Workspace Detection | ✅ Completed | 2026-05-08T00:25:00Z |
| Requirements Analysis | ✅ Completed | 2026-05-08T01:50:00Z |
| User Stories | ✅ Completed | 2026-05-09T01:35:00Z |
| Workflow Planning | ✅ Completed | 2026-05-09T02:05:00Z |
| Application Design | ✅ Completed | 2026-05-10T00:00:00Z |
| Units Generation | ✅ Completed | 2026-05-10T00:35:00Z |

**🎉 INCEPTION フェーズ完了** — 書類審査提出物の準備が整いました
| Application Design | ⏳ Pending | - |
| Units Generation | ⏳ Pending | - |
