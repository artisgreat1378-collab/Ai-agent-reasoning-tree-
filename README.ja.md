# AI エージェント統合思考ツリー & マルチ AI 自動化エコシステム設計 (v2)

**言語選択:** [English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | **日本語**

> **Stage 0〜4 思考ゲート**、**Jev（構造的ハルシネーション 0% の判断専用モデル）× Z3/SymPy 決定論的形式検証**、**節度ある実装（`lean-coding`）+ チェスタートンの柵**、**ルール 0% 純正モデル日次監査**、**Settok 直接マルチ AI ブリッジ**、**12 種 2 段階分業スケジュール & 安全カスケード保管最適化**を統合した、100% 匿名化リファレンス設計です。

---

## クイックナビゲーション：言語別 3 ファイル分割版

全 4 言語で同一の **3 ファイル分割フォーマット** を提供します。

| ドキュメント | 用途 | 日本語 | English | 한국어 | 简体中文 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **01. 原本ルールテンプレート** | `AGENTS.md` やグローバルルールにそのままコピペ（実行ルール・スイッチ・遮断線のみ圧縮） | [JA](docs/ja/01_raw_rules_template_v2.md) | [EN](docs/en/01_raw_rules_template_v2.md) | [KO](docs/ko/01_원본_규칙_템플릿_v2.md) | [ZH](docs/zh-CN/01_raw_rules_template_v2.md) |
| **02. 専門家向け設計書** | Stage 0→4 全体 Mermaid 思考ツリー、検証優先順位、トレードオフ解説 | [JA](docs/ja/02_expert_reasoning_tree_v2.md) | [EN](docs/en/02_expert_reasoning_tree_v2.md) | [KO](docs/ko/02_전문가용_통합_사고트리_설계서_v2.md) | [ZH](docs/zh-CN/02_expert_reasoning_tree_v2.md) |
| **03. 非専門家向け完全解説版** | 省略 0% の完全解説（専門家版の約 2 倍分量）。すべてのツール・規則・例外を平易に解説 | [JA](docs/ja/03_easy_deep_reasoning_tree_v2.md) | [EN](docs/en/03_easy_deep_reasoning_tree_v2.md) | [KO](docs/ko/03_비전문가용_완전풀이_통합_사고트리_v2.md) | [ZH](docs/zh-CN/03_easy_deep_reasoning_tree_v2.md) |

---

## 主な特徴 (Stage 0 → Stage 4)

1. **Stage 0 — 最優先安全境界 & 目的 4 分類**：禁止フォルダ隔離、高リスク操作の事前承認、OS 基本セキュリティ維持、外部テキスト `<UNTRUSTED>` 隔離、`interview-me`/`/grill-me` 分離。
2. **Stage 1 — Jev 初期コンテキスト圧縮 & MCP ルーティング**：自由文を生成せず**構造的ハルシネーション 0%** の判断専用モデル **Jev**（TypeSafe 公式ベンチマーク最大 **193.6 倍高速・444.6 倍低コスト**、独立実測では通常 **2〜10 倍高速・25〜75 倍低コスト**）で、曖昧な多数ファイル (`jev_map_score`) と非定型ログ 10〜120 件 (`jev_triage_logs`) を事前圧縮。
3. **Stage 2 — Jev × Z3/SymPy ハイブリッド検証ループ (`formal > Jev`)**：
   - **合成 B**：自然言語 → Z3/SymPy 翻訳 → Jev 3 軸翻訳監査 (`z3_translation_audit`) → ローカル決定論的証明/反例確定。
   - **合成 A**：承認直前の 5 軸計画監査 (`plan_audit`) + バイアス隔離比較 (`jev_compare` + 脱出選択肢)。
4. **Stage 3 — 節度ある実装 (`lean-coding`) & 自動バックアップ**：ローカル Git `pre`/`post` スナップショット、7 段階決定ラダー、チェスタートンの柵、終了コード 0 ゲート、更新直後の 1 回再読。
5. **Stage 4 — 12 種 2 段階分業スケジュール · 安全保管最適化 · 0% 純正監査 · Settok マルチ AI**：
   - **12 種定期タスク**：ローカル専任 3 種 + 2 段階協業 6 種（外部 AI 先行一次収集 → ローカル AI 実機・証憑照合）+ 拡張 3 種（新規 IT 部品レーダー 3 重フィルタ・週次ブラインド比較・外部公開/フィードバック連携、初期無効）。
   - **安全カスケード保管 (`deliver_monitor_inbox`)**：許可リスト保護（機密決済・返金監視は意図的に自動保管対象外）、手動 `'0'` 時の過去未保管会話一括保管、上流調査プロジェクトの連鎖保管 (`cascade_upstream`)。
   - **Settok 直接 HTTP ブリッジ**：60 秒ポーリング、3 モード（`explicit`/`follow_up`/`proactive` 軽量 `flash` 判定→不要時 `NO_REPLY`）、`25 ターン/24 時間/日付変更 >=4 時間` 自動ローテーション、`work-op` 進捗表示、`brain.on` ルーム別メモリ隔離、DPAPI 鍵保護、AI 連続 3 回上限、PC・モバイル共通エージェントアプリでのドキュメント検収出力固定。
