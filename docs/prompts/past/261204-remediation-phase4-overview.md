<!--
生成元: agree-before-implement スキル
文書種別: 全体管理文書 (overview)
最終更新日時: 2026-12-05 00:56:06 JST
最終更新エージェント: claude code / セッション ID: session_01KJc53UEPtP1wYgwi5Bc6WA
稼働 OS: Windows
上流文書: 261204-remediation-phase3-backlog.md (対策元の残課題一覧)。削除されている場合があります。
下流文書: 261204-remediation-phase4-discussion.md (検討用 Markdown)、261204-remediation-phase4-lightadr.md (簡易 ADR)、261204-remediation-phase4-design.md (最終仕様)、261204-remediation-phase4-backlog.md (残課題一覧)。削除されている場合があります。
再開手順: このファイルを開いたエージェントは、作業の前に agree-before-implement スキルを読み込んでください。この文書と、ユーザーが編集した最新の検討用 Markdown を読み直し、作業 WBS の `← **CURRENT**` の項目から再開します。最終更新エージェントのセッション情報や稼働 OS・最終更新日時が参照可能であれば再開時のコンテキストや環境差分の把握に利用し、別エージェントや別環境・別 OS からの引き継ぎ、担当変更によりセッションが見つからない場合も異常とせず、文書の記載から継続してください。`← **CURRENT**` の項目は処理が中止された項目である場合があり、どこまで進んでいたかは文書だけでは分かりません。対象成果物の内容を確認して実施済みの範囲を特定してから、作業を再開してください。`← **CURRENT**` がなく、作業 WBS がすべて完了 (✅) であれば、この案件の合意フローは完了しています。
-->

# 261204 残課題対策 第 4 期 全体管理

ファイル名: `261204-remediation-phase4-overview.md`

この文書は、案件の識別、作業 WBS、対象範囲、確認状況、経緯を管理します。質問と回答の本文は検討用 Markdown (`261204-remediation-phase4-discussion.md`) に、決定事項は簡易 ADR (`261204-remediation-phase4-lightadr.md`) に記載し、この文書には重複して記載しません。

## 案件の識別

検討 ID: `261204-remediation-phase4`

検討用 Markdown の版: 3

状態: 完了

## 作業 WBS と進捗管理

この案件の作業 WBS です。対策元は [261204-remediation-phase3-backlog.md](261204-remediation-phase3-backlog.md) です。対策する課題の範囲は [Q-001](261204-remediation-phase4-discussion.md#q-001-今回の案件で対策する課題の範囲) の回答で確定するため、フェーズ 4 の項目は、最終仕様の「課題の順序」に従って課題ごとに具体化しました。各課題の完了時に、対策元の該当項目を対応済みに更新します。小項目 1 件ごとに、着手直前 (🔄 への更新と `← **CURRENT**` の付け替え) と完了直後 (✅ への更新と親項目の状態の再判定) に更新します。

凡例: ⏸️ 未着手、🔄 実施中、🚫 ブロック中、⚠️ 要注意、✅ 完了。現在取り組んでいる項目の末尾に `← **CURRENT**` を付けます。

- ✅ 1. 検討用 Markdown のための情報収集と質問の実施
    - ✅ 1.1. 前提条件と要求の調査 (`../past/261204-remediation-phase3-backlog.md` の 68 件、前案件の簡易 ADR、`AGENTS.md`、`agree-before-implement` スキルの読解。対策元の先頭メタ情報への継続案件の追記)
    - ✅ 1.2. 課題・論点の抽出と明確化のための確認項目の作成 ([Q-001](261204-remediation-phase4-discussion.md#q-001-今回の案件で対策する課題の範囲)、[Q-002](261204-remediation-phase4-discussion.md#q-002-前案件の進め方の引き継ぎ)、Q-003〜[Q-019](261204-remediation-phase4-discussion.md#q-019-bl-107-接続先のパスがリンクの場合の転送))
    - ✅ 1.3. Q&A ターンごとのユーザー回答の受付と記録 (Q-001〜Q-019 が解決済み)
    - ✅ 1.4. 回答に基づく前提・制約の検証、簡易 ADR (`261204-remediation-phase4-lightadr.md`) への決定事項の反映、対策元 `../past/261204-remediation-phase3-backlog.md` の対象課題の状態更新 (LADR-001〜018 に反映済み。対策元の 12 件に方針を反映済み)
- ✅ 2. 前提合意と残懸念の解消 (第 1 ゲート)
    - ✅ 2.1. 全論点に対する未解決事項および追加質問の確認 (Q-001〜Q-019 がすべて解決済み。未回答・未解決の Q はなし)
    - ✅ 2.2. 方針・前提条件の合意確定 (LADR-001〜018。検討用 Markdown の版 2 を合意版とする)
- ✅ 3. 最終仕様の作成と承認の受付
    - ✅ 3.1. `261204-remediation-phase4-design.md` の作成 (対策元の対象課題を対応中に更新し、最終仕様へのリンクを追記)
    - ✅ 3.2. 最終仕様における受入条件と整合性の確認 (LADR-001〜018 との一致、課題ごとと全体の受入条件、知見の反映計画を確認)
    - ✅ 3.3. 最終仕様の承認の受付 (第 2 ゲート)
- ✅ 4. 承認された最終仕様に従った作業の実施
    - ✅ 4.1. BL-107 接続先のパスがリンクの場合の転送 (fix/bl-107-remote-link-roots)
    - ✅ 4.2. BL-042 job の until の照合の範囲 (fix/bl-042-until-range)
    - ✅ 4.3. BL-043 atomic の書き込みの所有者と権限 (fix/bl-043-atomic-owner-mode)
    - ✅ 4.4. BL-044 Windows の proc_kill の tree の結果 (fix/bl-044-windows-tree-pids)
    - ✅ 4.5. BL-041 call の引数の検査 (fix/bl-041-call-schema)
    - ✅ 4.6. BL-028 同じ名前のセッションの同時開始の排他 (fix/bl-028-session-lock)
    - ✅ 4.7. BL-027 接続中のセッションの停止と呼び出し (fix/bl-027-connecting-session)
    - ✅ 4.8. BL-034 ファイル操作の取り消しと空き容量 (fix/bl-034-fsops-cancel-space)
    - ✅ 4.9. BL-035 net_request_http の応答本文 (fix/bl-035-http-body)
    - ✅ 4.10. BL-036 log_query の grep の走査の範囲 (fix/bl-036-log-scan)
    - ✅ 4.11. BL-037 管理ツールの待ち時間と操作 (fix/bl-037-svc-wait-actions)
    - ✅ 4.12. BL-026 MCP のメッセージとデータの送信 (fix/bl-026-fair-writer)
    - ✅ 4.13. 受入条件への適合確認 (全作業の完了確認)
    - ✅ 4.14. 簡易 ADR (`lightadr.md`) の最終確認
    - ✅ 4.15. この案件の `261204-remediation-phase4-backlog.md` の再構築と整理 (未対処項目の転記、対策元の最終状態の確認)
    - ✅ 4.16. 検討文書と対策元の一覧のコミットとマージ (docs/remediation-phase4-records)
- ✅ 5. 成果物の承認の受付 (第 3 ゲート)
    - ✅ 5.1. 成果物、検証結果、残課題の提示
    - ✅ 5.2. 成果物の承認の受付

## 対象と参照資料

対象成果物: `internal/` の `channel`、`session`、`tools` (`fsops.go`、`net_http.go`、`admin*.go`、`exec.go`、`atomic*.go`、`files.go`)、`cli`、`bridge` (`transfer.go`)、`proc`、`docs/ja/` と `docs/en/` の該当箇所。課題ごとの方針の確定後に、最終仕様で確定します

今回の対象範囲: BL-026、BL-027、BL-028、BL-034、BL-035、BL-036、BL-037、BL-041、BL-042、BL-043、BL-044、BL-107 の 12 件 (LADR-001)

書き込み可能な検討文書: この文書、検討用 Markdown (`261204-remediation-phase4-discussion.md`)、簡易 ADR (`261204-remediation-phase4-lightadr.md`)。あわせて、対策元の `../past/261204-remediation-phase3-backlog.md` と、この案件の `261204-remediation-phase4-backlog.md` は、段階に関わらず更新できます。

参照資料と版:

- [261204-remediation-phase3-backlog.md](261204-remediation-phase3-backlog.md): 68 件 (前案件から転記した 65 件と BL-107〜BL-109)。容認した限界 4 件は課題ではないため対象外です。
- [261204-remediation-phase3-lightadr.md](261204-remediation-phase3-lightadr.md): 前案件の進め方の決定 (LADR-002〜LADR-006)。
- `main` のコミット `60a90bd` (PR #65 のマージ後)。
- `AGENTS.md`: 文字コード (UTF-8、BOM なし、LF)、ビルド出力、文書規約。日本語版を先に編集し、同じコミットで英語版へ反映します。

## 観点別の確認

| 観点 | 状態 | 根拠・関連 Q |
| --- | --- | --- |
| 目的・利用者 | 確認済み | [Q-001](261204-remediation-phase4-discussion.md#q-001-今回の案件で対策する課題の範囲) |
| 範囲・境界 | 確認済み | [Q-001](261204-remediation-phase4-discussion.md#q-001-今回の案件で対策する課題の範囲) (12 件)。機能の追加は [Q-014](261204-remediation-phase4-discussion.md#q-014-bl-037-svc_control-の操作の追加) で確定 |
| 入力・根拠 | 確認済み | 対策元の一覧は整理済み。65 件は前案件の開始時に `92139b7` のコードと照合済み (読解による)。「確認方法」が推定・読解の項目は、対策の前に再現を確かめる (対策元の再開手順) |
| 整合性・依存関係 | 確認済み | 推奨の基準は LADR-006 ([Q-003](261204-remediation-phase4-discussion.md#q-003-推奨の基準の最終製品の構成が美しい状態の具体化))。Q-004〜Q-019 の回答で、他の Q との矛盾がないことを確認。旧版の接続先との組み合わせは [Q-019](261204-remediation-phase4-discussion.md#q-019-bl-107-接続先のパスがリンクの場合の転送) で確定 |
| 実現性・例外 | 確認済み | 異常時と時間切れの動作を Q-005、Q-006、Q-009、Q-011、Q-013 で確定 |
| 受入条件・検証 | 確認済み | 検証の方法は LADR-002。課題ごとの受入条件は最終仕様で定める |

## 質問一覧

各 Q の本文は検討用 Markdown にあります。

| Q-ID | 論点 | 状態 | 依存・関連 | 反映先の決定 |
| --- | --- | --- | --- | --- |
| [Q-001](261204-remediation-phase4-discussion.md#q-001-今回の案件で対策する課題の範囲) | 今回の案件で対策する課題の範囲 | 解決済み | なし | LADR-001 |
| [Q-002](261204-remediation-phase4-discussion.md#q-002-前案件の進め方の引き継ぎ) | 前案件の進め方の引き継ぎ | 解決済み | Q-001、Q-003 | LADR-002、LADR-003、LADR-004、LADR-005、LADR-006 |
| [Q-003](261204-remediation-phase4-discussion.md#q-003-推奨の基準の最終製品の構成が美しい状態の具体化) | 推奨の基準の「最終製品の構成が美しい状態」の具体化 | 解決済み | Q-002 | LADR-006 |
| [Q-004](261204-remediation-phase4-discussion.md#q-004-bl-026-mcp-のメッセージとデータの送信の順序) | BL-026 MCP のメッセージとデータの送信の順序 | 解決済み | Q-005 | LADR-007 |
| [Q-005](261204-remediation-phase4-discussion.md#q-005-bl-026-書き込みの監視) | BL-026 書き込みの監視 | 解決済み | Q-004 | LADR-007 |
| [Q-006](261204-remediation-phase4-discussion.md#q-006-bl-027-接続中のセッションの停止と接続の時間制限) | BL-027 接続中のセッションの停止と接続の時間制限 | 解決済み | Q-007 | LADR-008 |
| [Q-007](261204-remediation-phase4-discussion.md#q-007-bl-027-接続中のセッションへの-call-と-tools) | BL-027 接続中のセッションへの call と tools | 解決済み | Q-006 | LADR-008 |
| [Q-008](261204-remediation-phase4-discussion.md#q-008-bl-028-同じ名前のセッションの同時開始の排他) | BL-028 同じ名前のセッションの同時開始の排他 | 解決済み | なし | LADR-009 |
| [Q-009](261204-remediation-phase4-discussion.md#q-009-bl-034-取り消しと失敗のときの書きかけの扱い) | BL-034 取り消しと失敗のときの書きかけの扱い | 解決済み | なし | LADR-010 |
| [Q-010](261204-remediation-phase4-discussion.md#q-010-bl-035-上限を超える応答本文の扱い) | BL-035 上限を超える応答本文の扱い | 解決済み | Q-011 | LADR-011 |
| [Q-011](261204-remediation-phase4-discussion.md#q-011-bl-035-2xx-以外の応答での-save_to) | BL-035 2xx 以外の応答での save_to | 解決済み | Q-010 | LADR-011 |
| [Q-012](261204-remediation-phase4-discussion.md#q-012-bl-036-log_query-の-grep-の走査の範囲) | BL-036 log_query の grep の走査の範囲 | 解決済み | なし | LADR-012 |
| [Q-013](261204-remediation-phase4-discussion.md#q-013-bl-037-管理ツールの時間切れの扱い) | BL-037 管理ツールの時間切れの扱い | 解決済み | Q-014 | LADR-013 |
| [Q-014](261204-remediation-phase4-discussion.md#q-014-bl-037-svc_control-の操作の追加) | BL-037 svc_control の操作の追加 | 解決済み | Q-013 | LADR-013 |
| [Q-015](261204-remediation-phase4-discussion.md#q-015-bl-041-call-の引数の検査の方法) | BL-041 call の引数の検査の方法 | 解決済み | なし | LADR-014 |
| [Q-016](261204-remediation-phase4-discussion.md#q-016-bl-042-job-の-until-の照合の範囲) | BL-042 job の until の照合の範囲 | 解決済み | なし | LADR-015 |
| [Q-017](261204-remediation-phase4-discussion.md#q-017-bl-043-atomic-での新規作成の権限) | BL-043 atomic での新規作成の権限 | 解決済み | なし | LADR-016 |
| [Q-018](261204-remediation-phase4-discussion.md#q-018-bl-044-windows-の-proc_kill-の-tree-の結果) | BL-044 Windows の proc_kill の tree の結果 | 解決済み | なし | LADR-017 |
| [Q-019](261204-remediation-phase4-discussion.md#q-019-bl-107-接続先のパスがリンクの場合の転送) | BL-107 接続先のパスがリンクの場合の転送 | 解決済み | なし | LADR-018 |
| [Q-020](261204-remediation-phase4-discussion.md#q-020-bl-107-follow-に対応しない旧版の接続先への転送) | BL-107 follow に対応しない旧版の接続先への転送 | 解決済み | Q-019 | LADR-018 |

## 対象成果物と合意版

最終決定事項 (最終仕様) の設計書: `261204-remediation-phase4-design.md`

検討用 Markdown の合意版 (第 1 ゲート): 版 2 (2026-12-04 12:42 JST の回答の記録後。Q-001〜Q-019 が解決済み)

最終仕様 (design.md) の合意版 (第 2 ゲート): 2026-12-04 12:49 JST 版 (2026-12-04 14:03 JST にユーザーが承認)。BL-107 の旧版の接続先の扱いは、Q-020 の回答 (2026-12-04 17:38 JST) で改訂 (2026-12-04 17:38 JST 版)

更新予定の成果物: 最終仕様の「課題の順序」の表のとおり (12 本の PR)

受入条件: 最終仕様の課題ごとの仕様と「全体の受入条件」

## 経緯

| 日時 (JST) | 出来事 | 内容・参照先 |
| --- | --- | --- |
| 2026-12-04 11:45 | 案件の開始 | 全体管理文書と検討用 Markdown を作成し、対策元 `../past/261204-remediation-phase3-backlog.md` の先頭メタ情報に継続案件を追記。Q-001 と Q-002 を提示 |
| 2026-12-04 11:48 | 回答の受領 | Q-001 が解決済み (C、推奨と異なる。12 件。LADR-001)。Q-002 は A で、補足「効率的な実装というのは、作業の手間ではなく、最終製品の構成が美しい状態を維持することを指す。」の具体化を Q-003 で確認するため未解決。対策元の 12 件を検討中に更新 |
| 2026-12-04 11:52 | 質問の追加 | 推奨の基準の具体化の Q-003 と、12 件の課題ごとの方針の Q-004〜Q-019 を追加 (検討用 Markdown の版 2)。Q-004 以降の推奨案は、Q-003 の A の軸で作成 |
| 2026-12-04 12:42 | 回答の受領と第 1 ゲートの通過 | Q-003〜Q-019 が解決済み (すべて A)。Q-003 の決定により Q-002 も解決済み (LADR-002〜018)。対策元の 12 件に方針を反映。未回答・未解決の Q がなく、第 1 ゲートを通過 (合意版は検討用 Markdown の版 2)。最終仕様の作成に着手 |
| 2026-12-04 12:49 | 最終仕様の作成 | `261204-remediation-phase4-design.md` を作成。作業 WBS のフェーズ 4 を課題ごとに具体化。対策元の 12 件を対応中に更新。第 2 ゲートの承認を依頼 |
| 2026-12-04 14:03 | 最終仕様の承認 (第 2 ゲート) | ユーザーが「承認します」と回答。2026-12-04 12:49 JST 版を合意版とし、4.1 (BL-107) に着手 |
| 2026-12-04 14:06 | 質問の追加 (作業の中断) | BL-107 の実装中に、Q-019 と最終仕様の前提「旧版の接続先は今までどおりのエラーになる」の誤りを確認。`follow: true` を常に渡すと、旧版の接続先にはすべての転送が失敗する。Q-020 を追加し (検討用 Markdown の版 3)、4.1 をブロック中にした。実装 (`fs_stat` の `follow`、テスト) はブランチ上で未コミット |
| 2026-12-04 17:38 | 回答の受領と作業の再開 | Q-020 が解決済み (A)。LADR-018 と最終仕様の BL-107、互換性のない変更の一覧を改訂。4.1 (BL-107) を再開 |
| 2026-12-04 17:50 | 4.1 の完了 | BL-107 を PR #67 でマージ (`d73f9a7`)。修正前の失敗を draft PR #66 で確認し、PR を閉じた。対策元の BL-107 を対応済みに更新。4.2 (BL-042) に着手 |
| 2026-12-04 18:01 | 4.2 の完了 | BL-042 を PR #69 でマージ (`5b6c5a2`)。修正前の失敗を draft PR #68 で確認し、PR を閉じた。対策元の BL-042 を対応済みに更新。4.3 (BL-043) に着手 |
| 2026-12-04 18:15 | 4.3 の完了 | BL-043 を PR #71 でマージ (`58c1d43`)。修正前の失敗を draft PR #70 で確認し、PR を閉じた。最初のテストは `os.Chmod` に setgid を生の 8 進数で渡していたため Ubuntu で設定されず、`os.ModeSetgid` に直して再確認した。対策元の BL-043 を対応済みに更新。4.4 (BL-044) に着手 |
| 2026-12-04 18:25 | 4.4 の完了 | BL-044 を PR #72 でマージ (`4fd5639`)。修正前の失敗を Windows で手元で確認。対策元の BL-044 を対応済みに更新。4.5 (BL-041) に着手 |
| 2026-12-04 18:35 | 4.5 の完了 | BL-041 を PR #73 でマージ (`1aeee8e`)。修正前の失敗を手元で確認。`KEY=VALUE` の JSON の値も、`--json` と同じく数値を値のとおりに読むようにした (仕様の同じ仕組みを 1 か所に置く適用)。対策元の BL-041 を対応済みに更新。4.6 (BL-028) に着手 |
| 2026-12-04 18:46 | 4.6 の完了 | BL-028 を PR #74 でマージ (`2edd74d`)。修正前の失敗を Windows で手元で確認。対策元の BL-028 を対応済みに更新。4.7 (BL-027) に着手 |
| 2026-12-04 18:56 | 4.7 の完了 | BL-027 を PR #75 でマージ (`6609fd3`)。修正前の失敗を手元で確認。最終仕様との差: 接続中の拒否は `initialize` だけでなく閉じられるまでのすべての要求に適用 (SDK が `server/discover` を先に送るため)。`--detach` の親は子のログで時間切れを伝える (状態ファイルは子の終了時に消えるため)。一度、検討文書をコミットに含めてしまい、強制 push で取り除いた。対策元の BL-027 を対応済みに更新。4.8 (BL-034) に着手 |
| 2026-12-04 19:24 | 4.8 の完了 | BL-034 を PR #76 でマージ (`6fbb0b9`)。#76 の macOS の CI で、BL-027 (#75) の競合 (状態が ready になってから受け付けを始めるまでの間の接続が拒否される) が表れたため、PR #77 (`54cb55f`) で修正してマージし、#76 を載せ直した。対策元の BL-034 を対応済みに更新。4.9 (BL-035) に着手 |
| 2026-12-04 19:34 | 4.9 の完了 | BL-035 を PR #78 でマージ (`2bf6de6`)。修正前の失敗を手元で確認。対策元の BL-035 を対応済みに更新。4.10 (BL-036) に着手 |
| 2026-12-04 19:45 | 4.10 の完了 | BL-036 を PR #80 でマージ (`c19b0c6`)。修正前の失敗を draft PR #79 で確認し、PR を閉じた。対策元の BL-036 を対応済みに更新。4.11 (BL-037) に着手 |
| 2026-12-04 20:05 | 4.11 の完了 | BL-037 を PR #82 でマージ (`57cec98`)。修正前の失敗を draft PR #81 で確認し、PR を閉じた。macOS の CI で既存の `TestSvcStatus` の確認の順序が合わず、テストを直して載せ直した。対策元の BL-037 を対応済みに更新。4.12 (BL-026) に着手 |
| 2026-12-04 20:23 | 4.12 の完了 | BL-026 を PR #83 でマージ (`73e8900`)。修正前の失敗を手元で確認。最初の実装はデータが 1.5% しか送れず、データの次のフレームを短く待つ処理と持ち越しの上限を加えた。CI の race check で、テストが変えるパッケージ変数の競合と、遅い実行での比率の低下が表れ、監視の時間を接続ごとの設定にし、race 下の下限を 1/20 にした。対策元の BL-026 を対応済みに更新。4.13 に着手 |
| 2026-12-04 20:26 | 4.13〜4.15 の完了 | 受入条件への適合を確認し、簡易 ADR の決定と実装の一致を確認。この案件の残課題一覧 `261204-remediation-phase4-backlog.md` を作成 (転記 56 件と BL-110〜BL-112 の 59 件)。対策元の 56 件を「次フェーズへ転記」に更新し、第 3 期の検討文書を `docs/prompts/past/` へ移した。4.16 に着手 |
| 2026-12-04 20:26 | 4.16 の完了 | 検討文書 (第 4 期の 5 件と、`docs/prompts/past/` へ移した第 3 期の 5 件) を `docs/remediation-phase4-records` のブランチで 1 回コミットし、PR でマージ。5.1 (成果物の提示) に着手 |
| 2026-12-05 00:56 | 成果物の承認 (第 3 ゲート) | ユーザーが「承認」と回答。5.1 と 5.2 を完了とし、案件の合意フローを完了。残課題 59 件が未対処のため、検討文書は `docs/prompts/current/` に置いたままとする |

## 反映と検証の記録

課題ごとの反映先と検証の結果です。課題の詳細な対処は、対策元の一覧 ([261204-remediation-phase3-backlog.md](261204-remediation-phase3-backlog.md)) の各項目の「継続作業での経緯と対処」に記録しています。

| 課題 | PR とマージ コミット | 検証 |
| --- | --- | --- |
| BL-107 | [#67](https://github.com/Hondarer/remote-hands-mcp/pull/67) (`d73f9a7`) | `TestTransferRemoteLinkedRoot`、`TestFsStatFollow`、`TestTransferInitNeedsStatFollow` を追加。修正前の失敗を draft PR #66 で確認 (3 OS)。CI の全ジョブが成功 |
| BL-042 | [#69](https://github.com/Hondarer/remote-hands-mcp/pull/69) (`5b6c5a2`) | `TestWaitForOutputMatchesBeyondOneMiB` を追加、`TestRingRead` を拡張。修正前の失敗を draft PR #68 で確認 (3 OS)。CI の全ジョブが成功 |
| BL-043 | [#71](https://github.com/Hondarer/remote-hands-mcp/pull/71) (`58c1d43`) | `TestAtomicWriteNewFileUmask`、`TestAtomicWriteKeepsGroupInSetgidDir` を追加 (Unix)。修正前の失敗を draft PR #70 で確認 (Ubuntu、macOS)。CI の全ジョブが成功 |
| BL-044 | [#72](https://github.com/Hondarer/remote-hands-mcp/pull/72) (`4fd5639`) | `TestProcKillTreeReportsDescendants` を追加 (Windows)。修正前の失敗を手元の Windows で確認。CI の全ジョブが成功 |
| BL-041 | [#73](https://github.com/Hondarer/remote-hands-mcp/pull/73) (`1aeee8e`) | `TestCallAndTools` に検査の 3 例を追加、`TestReadArgsFileKeepsIntegers` を追加、`TestBuildArgs` を更新。修正前の失敗を手元で確認。CI の全ジョブが成功 |
| BL-028 | [#74](https://github.com/Hondarer/remote-hands-mcp/pull/74) (`2edd74d`) | `TestSessionLock` を追加。修正前の失敗を手元の Windows で確認。CI の全ジョブが成功 |
| BL-027 | [#75](https://github.com/Hondarer/remote-hands-mcp/pull/75) (`6609fd3`)、後続の修正 [#77](https://github.com/Hondarer/remote-hands-mcp/pull/77) (`54cb55f`) | `TestConnectingSession` を追加。修正前の失敗を手元で確認。CI の全ジョブが成功 |
| BL-034 | [#76](https://github.com/Hondarer/remote-hands-mcp/pull/76) (`6fbb0b9`) | `TestCopyCancelledLeavesNothing`、`TestCopyCancelledKeepsReplacedFile`、`TestCopyChecksSpace`、`TestRemoveCancelled` を追加。修正前の失敗を手元で確認。CI の全ジョブが成功 |
| BL-035 | [#78](https://github.com/Hondarer/remote-hands-mcp/pull/78) (`2bf6de6`) | `TestNetRequestHTTPBody` を追加。修正前の失敗を手元で確認。CI の全ジョブが成功 |
| BL-036 | [#80](https://github.com/Hondarer/remote-hands-mcp/pull/80) (`c19b0c6`) | `TestScanLogPages`、`TestScanLogTimeout`、`TestLogQueryGrepScansBack` (Linux の journal、Windows の Application) を追加。修正前の失敗を draft PR #79 で確認 (Ubuntu、Windows)。CI の全ジョブが成功 |
| BL-037 | [#82](https://github.com/Hondarer/remote-hands-mcp/pull/82) (`57cec98`) | `TestSvcControlWaitLinux`、`TestSvcControlDaemonReloadUser` (CI の ubuntu-latest で実行)、`TestWaitServiceStateInProgress`、`TestSvcControlActionsWindows` を追加。修正前の失敗を draft PR #81 で確認 (Ubuntu)。CI の全ジョブが成功 |
| BL-026 | [#83](https://github.com/Hondarer/remote-hands-mcp/pull/83) (`73e8900`) | `TestMCPAndDataShareTheLink` (データの割合は 3 OS で約 37〜40%)、`TestWriteStallWatch`、`TestMeterSplitsWrites` を追加。修正前の失敗を手元で確認。CI の全ジョブ (race check を含む) が成功 |

Table: 課題ごとの反映と検証

### 最終仕様との差

実装の中で、最終仕様に次の点を加えました。いずれも、LADR の決定の範囲内の実装の詳細です。

- BL-041: `--json` だけでなく、`KEY=VALUE` の JSON の値 (配列とオブジェクト) も、数値を値のとおりに読みます (同じ読み方を 1 か所に置くため)。
- BL-027: 接続中のセッションは、`initialize` だけでなく、クライアントが閉じるまでのすべての要求にエラーを返します。SDK のクライアントは `server/discover` を先に送り、失敗すると `initialize` を試すためです。`--detach` の親は、状態ファイルではなく、今までどおり子のログ (最後の行が同じ文面) で時間切れを伝えます。状態ファイルは子の終了時に消えるためです。状態を `ready` にするのは、クライアントを受け付け始めるのと同じロックの中にしました (PR #77)。
- BL-037: 操作のない OS (macOS) では、`svc_control` は操作の検査の前に「未対応」を返します。
- BL-026: ストリームは 1 つのフレームの書き込みを待ってから次を積むため、データを送った直後でデータが少ない場合は、次のフレームを 1[ms] まで待ちます。送るものがない列が持ち越せる差は 1[MiB] までとしました。書き込みの監視の時間は、接続ごとの設定 (既定 30[s]、テストで短くする) としました。
- BL-028: Linux と macOS での修正前の失敗は、draft PR で確かめていません (競合は OS に依存せず、Windows で確かめ、修正後の `flock` は CI で確かめました)。

### 受入条件の確認

| 受入条件 | 結果 |
| --- | --- |
| 12 本の PR がすべてマージされ、課題のブランチと一時的な PR のブランチが削除されている | 適合。課題の PR は #67、#69、#71〜#76、#78、#80、#82、#83 と後続の修正 #77。一時的な draft PR (#66、#68、#70、#79、#81) は閉じ、ブランチは削除した。リモートのブランチは `main` と、この案件と無関係な `feature/rename-remote-hands` だけ |
| 各課題のテストが、修正前の実装で失敗し、修正後に成功する。CI の全ジョブが成功する | 適合。確かめ方は「課題ごとの反映と検証」の表のとおり。BL-028 の Linux と macOS の修正前の確認は省略 (上記) |
| 変更した文書に、CI で確かめた後も「未検証」のまま残る記載がない | 適合。変更した文書に「未検証」の記載は加えていない。CI で確かめられない範囲は、残課題一覧の BL-110、BL-111 に記録した |
| 対策元の一覧の 12 件の状態と対処が記録され、範囲外の 56 件が、この案件の残課題一覧へ転記されている | 適合。対策元の 12 件は対応済み、56 件は「次フェーズへ転記」。この案件の残課題一覧は 59 件 (転記 56 件と、作業中に判明した BL-110〜BL-112) |

Table: 受入条件の確認

簡易 ADR の最終確認: LADR-001〜018 の決定と、マージした実装が一致することを確かめました。LADR-018 は Q-020 で改訂した内容のとおりです。上の「最終仕様との差」は、いずれも決定の範囲内の詳細で、決定の変更ではありません。

対策元の一覧 (`261204-remediation-phase3-backlog.md`) は、68 件すべてが対応済みまたは転記済みとなったため、第 3 期の検討文書とともに `docs/prompts/past/` へ移しました。
