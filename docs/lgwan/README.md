# LGWAN向け bento/slides — 開発方針・現状調査

更新日: 2026-12-01  
調査基準: upstream nyblnet/bento, main の `1dc9442675934576c3c2275dfeb9999ce37564a5`（フォーク時点）。  
状態: 初期調査。実装・配布判定は未完了。

## 目的と基本方針

- 開発・配布対象は **bento/slides のみ**。外部・庁内ネットワーク通信不要のスタンドアロン型とする。共通基盤 kernel とビルド・テスト関連コードは slides に必要な範囲のみ対象。
- spaces / dash / type / draw / form / talk / mail / home およびサーバー機能は対象外。将来の横展開や全アプリ共通のLGWAN対応は計画しない。upstream 追従のためソースは削除せず、他アプリのビルド・個別改修・監査・配布は行わない。ただし slides 成果物への混入確認や共通基盤変更による影響の最小限の確認は行う。
- upstream との差分を最小化。既存オフライン制御を利用したビルド時固定ポリシー、共通基盤、slides のUI制御、ブラウザCSPを検討する。既存機能・ファイル形式との互換性を重視する。
- 内蔵多言語は維持、日本語を初期設定候補とする。外部言語パック取得、外部更新、ネットワーク共同編集を無効化。ハイパーリンクの扱いは設計時に決定する。
- 依存関係のライセンス、脆弱性、供給網、HTML再配布時の通知を確認。オンラインサービス・native host は配布対象外。

## 管理方針（合意済み）

- 最初は親Issue「bento/slides のLGWAN対応」と子Issue「slides のLGWAN対応に向けた現状調査」の2件。細目はチェックリスト。独立した作業・検証や並行作業が必要になった時のみ分割する。
- ラベルは research / enhancement / bug / documentation を基本に既存ラベルを活用。Projects・Milestone・Discussionは必要になってから。既存ラベルを削除しない。
- Issueには目的、範囲、完了条件、進捗。コメントに途中経過と判断。docs/lgwan/ に確定仕様と再利用する調査結果。PRに変更・レビュー・テスト結果。重複記載はせずリンクで結ぶ。
- 作業前に main、対象Issue、AGENTS.md、docs/PLATFORM.md、docs/PARALLEL-WORK.md を確認。独立ブランチで作業し、同一箇所の並行変更を避ける。中断時はIssue/PRに引継ぎ。テストとレビュー後にマージ。
- upstream の基準コミットを記録、取り込み時に回帰試験。配布開始時に Releases と復旧手順を整備。公開リポジトリに内部URL、実データ、機密情報、未公開脆弱性の詳細は記載しない。

## 現状調査

作業チェックリストと進捗は [Issue #3](https://github.com/rmatsuoka-jpn/bento_lgwn/issues/3) を正本とする。詳細調査は [research.md](research.md) に記録する。

## 一次調査（2026-12-01）

対象となる slides/package-lock.json のルートを除くパッケージエントリは143件（非dev 24件、dev 119件）。プラットフォーム別任意依存を含む。ライセンスメタデータは MIT 128件、Apache-2.0 3件、ISC 8件、BSD-2-Clause 1件、BSD-3-Clause 2件、MIT OR Apache-2.0 1件。GPL/AGPL/LGPL 表記や不明はこの範囲で見つからなかったが、メタデータのみで配布可否は確定しない。dev フラグは実際の同梱判定ではない。

slides の非dev 24件は全て MIT 表記。直接依存は reveal.js 5.2.1、moveable 0.53.0、selecto 1.26.3。THIRD_PARTY_NOTICES.md に主要ランタイムと SIL OFL 1.1 の Fraunces、Instrument Sans が記載。実際の生成HTML、保存後のHTML、手動同梱コード、フォント/画像の配布条件、通知本文を別途確認する。server/directory は AGPL-3.0-only。サーバー、home の Rust/Android/iOS 等は対象外とし、slides の成果物に混入しないことを確認する。

脆弱性の一次確認候補（正式監査時に公開情報・影響範囲を再照合すること）: slides の Vite 7.3.6 は [GHSA-9jrq-w75r-8gcw](https://github.com/advisories/GHSA-9jrq-w75r-8gcw) の影響バージョン範囲（特定の開発サーバー構成、修正7.3.7）に該当。Bentoへの実際の影響は未確認、生成HTMLに直接該当するとは限らない。esbuild 0.28.1 は [GHSA-g7r4-m6w7-qqqr](https://github.com/advisories/GHSA-g7r4-m6w7-qqqr) の修正版。網羅的監査未実施。
参考: [npm audit](https://docs.npmjs.com/cli/audit/), [npm sbom](https://docs.npmjs.com/cli/commands/npm-sbom/).

監査はインターネット側の開発環境で実行する。閉域に配布するアプリ自体が監査サービスへ問い合わせる設計にはしない。修正は自動一括更新でなく、影響評価と回帰試験を経る。

## 完了基準（slides）

- オフラインで起動・編集・保存でき、既存対象機能が維持される。
- 実ブラウザで意図しないネットワーク通信試行なし。設定・保存・再オープンでオンライン機能が復活しない。不要UIを整理。
- 日本語、Edge/Chromeで検証し、環境と結果を記録。
- 依存・資産のライセンス条件/通知を満たし、脆弱性の影響・対応を記録。未解決の重大リスクは配布を保留。
- upstream 追従時の再検証、配布・更新・復旧方法を確認。

## 次の作業

親 [Issue #2](https://github.com/rmatsuoka-jpn/bento_lgwn/issues/2) と調査 [Issue #3](https://github.com/rmatsuoka-jpn/bento_lgwn/issues/3) は作成済み。調査完了後に設計・実装Issueを追加する。
