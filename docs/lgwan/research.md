# bento/slides LGWAN 現状調査（ソース調査・第1段階）

- 調査日: 2026-12-01
- 対象: main 66daec38e8d79b0ebadf7d0ceb4c9ed9d5eb5489 / slides 1.3.0
- 管理: #3、親 #2
- 範囲: slides、利用する kernel、ビルド・テスト・同梱資産のみ。
- 状態: ソース確認済みの項目と設計候補を整理。ビルド・通信実測・SBOM・網羅的脆弱性監査・配布判定は未実施。作業環境の DNS 制限で GitHub clone ができず、GitHub API で参照した。以下は調査結果であり安全性保証ではない。

## 1. 推奨する開発方針

既存 offlineEnabled() を slides 専用のコンパイル時設定で固定し、ネットワーク機能を UI・コマンド・公開API からも閉じる。通常版の挙動や他アプリは変更しない。通信コードの全面削除や全アプリ共通化は行わない。既存オフラインテストを活用し、生成HTMLに対するCSPとブラウザ実測を追加する。別途、依存・資産のライセンスと脆弱性の確認が必要。

## 2. 通信経路・UIの対応表（主要箇所、全経路の証明ではない）

| 経路 | 確認したコード | 対応案 |
|---|---|---|
| fetch / WebSocket | kernel/src/net.ts:226,290,314 | ビルド時の固定モードを最優先し、設定やホスト例外による解除を禁止 |
| 更新 | slides/src/main.ts:49,458、editor/editor.ts:535,4596,4799、kernel/src/update.ts | 起動時・手動・APIの更新チェック、ダウンロードと適用を無効化。公式シェルへ戻らない |
| 言語 | slides/src/i18n.ts、packs.ts:273、editor/editor.ts:4842 | 内蔵9言語は維持。外部パック取得、管理UIを無効化。既存ファイル内の追加パックの扱いは設計時に判断 |
| ライブ同期・添付 | kernel/src/sync/online.ts:492,1099,1172、blobs.ts、slides/src/main.ts:79、editor/editor.ts:1821 | リレーへの接続・オンライン共有を禁止。ホストリレー許可も無効。既存同期ファイルはローカルの文書として開けるか検証 |
| 同一PC内同期 | kernel の BroadcastChannel / SyncSession | ネットワーク通信ではないため維持候補 |
| 外部画像・音声・動画、Web埋込 | slides/src/render.ts:115,139,172、editor/editor.ts:2720、editor/inspector/media.ts:239 | 外部URL入力と読み込みを無効化。埋込はローカルの代替表示を維持。ローカルファイル由来 data/blob/asset の取り込みは維持 |
| URL遷移 | slides/src/present.ts:1435、editor/editor.ts:2111,3257,4556 | 外部サイトへ移動する操作・リンクを閉じる。スライド内リンクは維持。文書内外部リンクはデータとして維持し遷移禁止を推奨（要設計） |
| PowerPoint入出力 | slides/src/editor/editor.ts:1254,1262,3910 | 外部変換ページを開く仕様。初期版はメニュー・コマンド双方を無効化。オフライン変換は別途必要時に検討 |
| PDF・画像出力 | slides/src/editor/editor.ts:1257-1259 | ローカル機能として維持、実測 |
| ローカルフォント | slides/src/fonts.ts:103、fontmeta.ts:152、fontdata.ts | 内蔵・埋込フォントの利用を維持。ネットワーク取得なしを実測 |
| ブラウザ直接通信・別窓 | render.ts、present.ts、preview.ts、postbuild-compress.mjs | 生成HTML、保存プレビュー、発表者ビュー、埋込SVG/CSS等も対象に実測。CSPを補助防御とする |

主要UIは editor/editor.ts に集中。ファイルメニュー、モバイルメニュー、コマンド一覧、About/Preferences、共有、素材のURL入力、Web埋込、ヘルプ・更新履歴を確認する。UIの非表示だけではなくハンドラ/APIでも拒否する。既存リンク・コメントなどを一律削除しない。

## 3. 保存とCSP

slides/src/main.ts は起動時に registerPreview と capturePristine を呼ぶ。kernel/src/save.ts はシェルを再利用してデータを差し替える。scripts/postbuild-compress.mjs が最終HTMLを生成するため、CSPと固定モードは最終成果物・保存後の成果物にも保持されなければならない。原本HTML、既存文書からの移行、コピー、パスワード保護、PDF/画像出力、発表者別窓を確認する。通常版のHTMLを単にLGWAN環境で開いても固定モードにはならない。

CSP候補は connect-src 'none'、frame-src 'none'、object-src 'none'、外部リソースを許可しない img-src/media-src/font-src、base-uri/form-action 制限。data/blob と既存圧縮ローダーの必要条件を試験して決定する。script/styleポリシーは既存のインライン・blobローダーと整合させる。CSPだけでトップレベル遷移や任意の外部HTMLを安全化できるとは考えない。未公開の個別脆弱性の詳細は公開文書に記載しない。

## 4. 依存関係・ライセンス・供給網

slides/package-lock.json の143エントリ（非dev 24、dev 119、任意・OS別依存含む）を確認。全143件に integrity があり resolved は registry.npmjs.org。hasInstallScript は esbuild 0.28.1 と fsevents 2.3.3（dev）。固定ロックで npm ci を使い、インストールスクリプトやビルド時の取得・実行を別途点検する。integrity は改ざん検出の一部で、パッケージ自体の安全性保証ではない。

非dev 24件はすべてMITメタデータ。直接依存 reveal.js 5.2.1 / moveable 0.53.0 / selecto 1.26.3。全件の内訳は MIT 128、Apache-2.0 3、ISC 8、BSD-2-Clause 1、BSD-3-Clause 2、MIT OR Apache-2.0 1。開発依存もビルド・供給網の対象。実際の同梱判定はロックの dev フラグだけで決めない。THIRD_PARTY_NOTICES.md と fontdata.ts に Fraunces / Instrument Sans（SIL OFL 1.1）。MIT/OFL 等の必要なライセンス本文、著作権、NOTICEを生成HTML・保存済みHTML・配布付属物に適切に残す。圧縮ローダー、手動同梱コード、画像等を含めた成果物照合が未完。server/directory の AGPL-3.0-only は配布しない。混入しないことを確認する。

## 5. 既知脆弱性の一次照合（網羅的監査ではない）

- Vite 7.3.6: [GHSA-9jrq-w75r-8gcw](https://github.com/advisories/GHSA-9jrq-w75r-8gcw) (Low, 2026-10-06公開)。7.3.7修正。特定のカスタムミドルウェア条件で影響。Bentoへの実際の適用条件とビルド環境リスクを確認する。生成HTMLが直接影響を受けるという意味ではない。
- esbuild 0.28.1: [GHSA-g7r4-m6w7-qqqr](https://github.com/advisories/GHSA-g7r4-m6w7-qqqr) (Low, 2026-06-11公開) の修正版。他の脆弱性がないという意味ではない。
- 監査サービスへの問い合わせは開発側のみ。npm audit / OSV の全依存照合、重大度・実際の影響・修正版の評価が残る。自動一括修正はしない。

## 6. 次回の実行手順（インターネット側の開発PC）

Node は repo の .nvmrc とビルド条件を確認。Bash/WSL等で、作業ブランチと専用worktreeを用いる。依存インストール前にロックとライフサイクルスクリプトを確認する。監査結果には日時、コミット、ツール版、終了コードを添える。

```sh
cd slides
npm audit --package-lock-only --json > audit-lock.json
npm ci
npm audit --json > audit-installed.json
npm sbom --sbom-format cyclonedx > sbom.cdx.json
npm run build:single
cd ..
node scripts/test-offline.ts
node scripts/test-sanitize.ts
node scripts/shell-gate.mjs slides/dist-single/Bento_Slides.bento.html
node scripts/test-shell-standalone.mjs slides/dist-single/Bento_Slides.bento.html
```

上記は未実行。Playwright は既存の環境手順に従い PLAYWRIGHT_MODULE 等を設定する。npm audit の非ゼロ終了は脆弱性検出やエラーを区別。OSV Scanner の利用、ライセンス原文照合、実際のバンドル内訳の確認も行う。監査出力に機密情報や未公開の脆弱性詳細を含む場合は公開せず、公開可能な要約のみ記録する。

## 7. 検証計画

既存 scripts/test-offline.ts はネットワークAPIの集約と切替挙動、test-shell-standalone.mjs は file:// での通信遮断下の起動、test-csp-boot-browser.mjs はCSP下のローダーを検証する。遮断しても起動できるテストと通信の試行自体がゼロであるテストは区別する。LGWAN版では通信試行/ブラウザのCSP違反の記録、保存・再起動、設定初期化・API操作、外部メディア・埋込・リンク、プレゼン/発表者別窓、ローカル画像/フォント、編集・保存・PDF出力、日本語表示を実測する。Edge/Chrome の実環境で最後に検証する。

## 8. 次に行うこと

現段階は調査継続。まず開発PCで上記のベースラインビルド・監査を実施し、残りの通信経路・同梱資産を確認。次に基本設計を1件のIssueで確定し、必要に応じて kernel 固定モード、slides UI、生成HTMLと検証に分ける。kernel 変更は upstream の並行作業ルールに従い小さく分離。実装着手・配布判定・Issue #3 のクローズは調査完了後。
