<!--
生成元: agree-before-implement スキル
文書種別: 検討用 Markdown (discussion)
最終更新日時: 2026-12-05 12:44:11 JST
最終更新エージェント: claude code / セッション ID: session_01KJc53TghejTcdM2Hgr8NEL
稼働 OS: Windows
上流文書: 261205-remediation-phase5-overview.md (全体管理文書)。削除されている場合があります。
下流文書: 261205-remediation-phase5-lightadr.md (簡易 ADR)、261205-remediation-phase5-design.md (最終仕様)、261205-remediation-phase5-backlog.md (残課題一覧)。未作成の場合や、削除されている場合があります。
再開手順: このファイルを開いたエージェントは、作業の前に agree-before-implement スキルを読み込んでください。ユーザーが編集した最新版を読み直し、上流文書の全体管理文書が存在する場合は、その再開手順に従って作業 WBS の `← **CURRENT**` の項目から再開します。存在しない場合は、各 Q の **Status** から未回答と未解決の Q を特定し、扱いをユーザーに確認してください。この文書には Q&A の本文だけを置き、新しい Q は末尾へ追記します。作業 WBS、質問一覧、観点別の確認などの管理情報をこの文書へ追加しないでください。最終更新エージェントのセッション情報や稼働 OS・最終更新日時が参照可能であれば再開時のコンテキストや環境差分の把握に利用し、別エージェントや別環境・別 OS からの引き継ぎ、担当変更によりセッションが見つからない場合も異常とせず、文書の記載から継続してください。
-->

# 261205 残課題対策 第 5 期 検討

ファイル名: `261205-remediation-phase5-discussion.md`

## 明確化のための確認項目

### Q-001 今回の案件で対策する課題の範囲

**Status**

解決済み

**Question**

対策元の残課題一覧 59 件のうち、この案件で対策する課題をどの範囲にしますか。

**Context**

ユーザーの依頼は「続けて残件を消化したい」です。前案件の残課題 59 件 ([261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md)) を対策する継続案件として扱っています。59 件は、前々案件から転記した 56 件と、前案件の作業中に判明した BL-110〜BL-112 の 3 件です。

前案件で不具合として残っていた項目はすべて対策したため、残る 59 件は、機能追加、構成の整理、テスト、スキル、文書、実機の検証です。種別で分けると、次のとおりです。この環境 (開発機は Windows 11、Linux と macOS は GitHub Actions の CI で確認) で消化できるかどうかは、一覧の記載の読解によるもので、再現は確かめていません。転記した 56 件の行番号は前々案件の時点のものですが、BL-055 (`notExist()`) と BL-081 (文書の `taskkill /T /F`) は、`d4fa6d8` でも記載どおりに残っていることを確かめました。

| 分類 | 課題 ID | 件数 | この環境での消化 |
| --- | --- | --- | --- |
| A: Go のコードの構成の整理 | BL-055、BL-056、BL-057、BL-058、BL-059、BL-060、BL-061 | 7 | 可能。重複した実装の集約、サブコマンドの振り分けとヘルプ・終了コードの統一、オプション名の対応づけです。BL-056 と BL-059 は、利用者に見える名前と動作が変わり、方針の決定が要ります |
| B: 判断の要らない文書の修正 | BL-081、BL-082、BL-083、BL-084、BL-085、BL-086、BL-087、BL-088、BL-092 | 9 | 可能。実体と食い違う記述、記述漏れ、日本語版と英語版の差分、切れたアンカーの修正です。どれも小規模です |
| C: 機能追加 | BL-039、BL-045、BL-046、BL-047、BL-048、BL-049、BL-050、BL-051、BL-052、BL-053、BL-054 | 11 | 多くは可能。ただし、引数や出力の形など、仕様の決定が課題ごとに複数要ります |
| D: テストと CI | BL-062、BL-078、BL-079、BL-080、BL-106、BL-108、BL-112 | 7 | 可能。BL-106、BL-108、BL-112 は、間欠的な失敗の観測に依存します。BL-079 はリリースの手順を変えます |
| E: スキル | BL-066、BL-068、BL-069、BL-070、BL-071、BL-072、BL-074、BL-075、BL-076 | 9 | 一部だけ可能。BL-066、BL-070、BL-074 は、利用者の環境 (VS Code Server が動いている接続先、プロキシの下の Windows、既定シェルが PowerShell の Windows) が要ります |
| F: 方針が要る文書 | BL-089、BL-090、BL-091、BL-093、BL-094、BL-095 | 6 | 可能。文書の構成 (リファレンスの分割、検証済みの範囲の節など) の決定が要ります |
| G: 項目ごとに扱いを決めるもの | BL-096、BL-097、BL-098 | 3 | 未検証の項目、未実装の制限、過去の記録の持ち越しを、1 件ずつ「検証する、制限として書く、対処しない」に振り分ける作業です |
| H: 実機や特定の環境が要る検証 | BL-099、BL-100、BL-101、BL-102、BL-109、BL-110、BL-111 | 7 | 一部だけ可能。BL-109 と BL-110 の一部は CI に載せられる見込みです |

前案件は 12 件を 1 日で完了しました。分類の間には、次の順序の関係があります。

- A は C の土台になります。BL-058 (接続の失敗の分類の共通化) は BL-049 (接続ごとの情報) と、BL-060 (復号処理の重複) は BL-047 (ファイルと検索の小機能) と、同じコードを変えます。A を先に行うと、C の機能を整理後の構成に載せられます。
- B と F は、A と C で変わる文書の箇所 (リファレンス、開発ガイドのソース構成) と重なります。B を先に行っても、A と C の各 PR で該当箇所を更新するため、手戻りにはなりません。

**Answer**

選択方式: 複数選択

- [x] A: (推奨) Go のコードの構成の整理 7 件 (BL-055〜BL-061)
- [x] B: (推奨) 判断の要らない文書の修正 9 件 (BL-081〜BL-088、BL-092)
- [ ] C: 機能追加 11 件 (BL-039、BL-045〜BL-054)
- [ ] D: テストと CI 7 件 (BL-062、BL-078、BL-079、BL-080、BL-106、BL-108、BL-112)
- [ ] E: スキル 9 件 (BL-066、BL-068〜BL-072、BL-074〜BL-076)
- [ ] F: 方針が要る文書 6 件 (BL-089〜BL-091、BL-093〜BL-095)
- [ ] G: 項目ごとに扱いを決めるもの 3 件 (BL-096〜BL-098)
- [ ] H: 実機や特定の環境が要る検証 7 件 (BL-099〜BL-102、BL-109〜BL-111)
- [ ] I: その他 (課題 ID を列挙してください)
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 02:11:08 JST (ファイルの保存時点)

**Assessment**

A (Go のコードの構成の整理 7 件) と B (判断の要らない文書の修正 9 件) の選択を確認した。計 16 件 (BL-055、BL-056、BL-057、BL-058、BL-059、BL-060、BL-061、BL-081、BL-082、BL-083、BL-084、BL-085、BL-086、BL-087、BL-088、BL-092)。補足の記載はなく、他の Q との矛盾はない。範囲外の 43 件は、この案件の残課題一覧に転記する。確認方法が推定または読解の課題は、対策の前に再現を確かめる。

**Recommendation**

推奨: A と B (16 件)  
優先した基準: 前案件の推奨の基準 (最終製品の構成が美しい状態を保つ) に沿って構成の整理を先に行い、C の機能追加をその後の案件で整理後の構成に載せることを優先しました。次に、1 案件の最終仕様のレビュー量を前案件と同程度 (課題ごとの Q が 15〜20 件) に抑えることを重視しました。  
理由: A は、同じ仕組みを複数の場所で持っている箇所の集約で、前案件の基準の (1) と (2) にそのまま当たります。A の 7 件のうち方針の決定が多いのは BL-056 と BL-059 で、ほかは集約先の決定が 1 点ずつです。B は判断がほぼ要らず、Q を増やさずに件数を消化できます。C は課題ごとの仕様の決定が多く、A と同じ案件にすると Q が 30 件を超える見込みです。D、E、H は、観測や環境に依存する部分があり、1 件あたりの所要時間を見積もりにくいため、別の案件にまとめるほうが進めやすいと考えます。

### Q-002 前案件の進め方の引き継ぎ

**Status**

解決済み

**Question**

この案件の進め方を、前案件で決めた進め方 (前案件の LADR-002〜LADR-006) と同じにしますか。

**Context**

前案件 ([261204-remediation-phase4-lightadr.md](../past/261204-remediation-phase4-lightadr.md)) では、次の 5 点を決めて、13 本の PR (#67〜#83 のうち、課題の 12 本と、BL-027 の修正の #77) を進めました。

- 検証の方法 (LADR-002): 回帰テストを Go のテスト (スキルはシェルのテスト) として追加し、Linux と macOS での確認は CI の結果で行います。修正前の失敗は、テストだけを `main` に載せた一時的な draft PR で確かめ、確認後に閉じます。CI で確認できない範囲は、この案件の残課題一覧に記録します。
- ブランチとマージ (LADR-003): `main` から課題ごとにブランチを作り、課題ごとに 1 コミットとします。エージェントが、PR の作成、CI 成功後のマージ コミットでのマージ、ブランチの削除を行い、1 件ずつ順に進めます。
- 検討文書のコミット (LADR-004): 検討文書と対策元の一覧の更新は、全課題のマージの後に docs 用ブランチでまとめてコミットしてマージします。
- 方針の確認 (LADR-005): 範囲に入ったすべての課題について、課題ごとの個別の Q で対策方針を確認します。
- 推奨の基準 (LADR-006): 課題ごとの方針は、理想の最終形を優先し、既存の呼び出し方やファイルの形式との互換性は維持せず、最終製品の構成が美しい状態を保つ基準で選びます。構成の美しさは、(1) 同じ仕組みを 1 か所で持ち、特例や重複した経路を作らない、(2) ツール、引数、出力の名前と意味を、ほかのツールやほかの OS とそろえる、(3) 部品の責務を分け、層をまたぐ依存を増やさない、(4) 作業の手間や変更量は判断の理由にしない、の 4 点で判断します。

前案件の決定はその案件の範囲に限るため、この案件で使うかどうかを確認します。文書だけの課題 (Q-001 の B や F) では、LADR-002 の回帰テストに当たるものがありません。前案件の進め方のままにする場合、文書の課題は、CI の文書の検査 (文字コード、改行) の成功を確認の方法とします。一部を変える場合は、B を選んで変える点を書いてください。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 5 点とも前案件と同じにする。文書だけの課題は、CI の文書の検査の成功を確認の方法とする
- [ ] B: その他 (変える点を書いてください)
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 02:11:08 JST (ファイルの保存時点)

**Assessment**

A (5 点とも前案件と同じにする。文書だけの課題は、CI の文書の検査の成功を確認の方法とする) の選択を確認した。補足の記載はなく、[Q-001](#q-001-今回の案件で対策する課題の範囲) と矛盾しない。課題ごとの方針の Q は、前案件の LADR-006 の 4 点の基準で推奨案を作る。

**Recommendation**

推奨: A  
優先した基準: 前案件で合意し、問題なく運用できた方法との一貫性を優先しました。  
理由: 前案件の 5 点で、12 件を 1 日で進められました。途中で 1 件 (BL-027) の競合を後の PR の CI で見つけましたが、課題ごとに PR を分けていたため、修正の PR (#77) を独立して入れられました。推奨の基準 (LADR-006) は、前案件の開始時にユーザーが具体化したもので、この案件でも同じ基準で推奨案を作れば判断の軸がそろいます。

**Related**

[Q-001](#q-001-今回の案件で対策する課題の範囲)

### Q-003 BL-055 fs_stat が存在しないことを伝える方法

**Status**

解決済み

**Question**

接続先の `fs_stat` は、パスが存在しないことを bridge へどう伝えますか。

**Context**

bridge の転送は、接続先の `fs_stat` のエラーの文面を小文字にし、"no such file"、"cannot find the"、"does not exist" と照合して、存在しないことを判定しています (`internal/bridge/transfer.go:693-697` の `notExist()`。呼び出し元は `remoteStat` と `checkRemoteSpace`)。ツールのエラーは、go-sdk が `IsError` の結果のテキストにするだけで、コードは付きません (`internal/tools/tools.go:185-217`)。Windows の Go は、英語の文面のリソースがない環境では OS の既定の言語の文面を返すため (`syscall_windows.go:169-171`)、日本語だけの Windows の接続先では照合に失敗するおそれがあります (実機では未検証)。接続先のエラー文を解析している箇所は、ほかにありません。

前例が 2 つあります。`fs_remove` の `missing_ok` 引数 (存在しなくても成功し、`removed` で結果を返す。`internal/tools/fsops.go:155`、`:161`) と、`follow` を持たない旧版の接続先を、入力スキーマの `hasProperty` で起動時に拒否する仕組み (`transfer.go:60-76`) です。

```json
// A の場合: fs_stat {"path": "/x", "missing_ok": true} の結果
{"exists": false}
// B の場合: 結果は IsError のまま、_meta に {"code": "not_found"} が付く
```

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `fs_stat` に `fs_remove` と同じ名前と意味の `missing_ok` を加える。指定すると、存在しない場合も成功を返し、出力の `exists` を false にする。`follow` を指定したリンク切れも `exists: false` にする。bridge は `missing_ok` を `follow` と同じく入力スキーマで確かめ、ない接続先を起動時に拒否する。`notExist()` は削除する
- [ ] B: すべてのツールに共通のエラー コード (`not_found` など) の仕組みを `registerTool` の 1 か所に作り、結果の `_meta` で返す。コードの値は `internal/wire` で共有する
- [ ] C: エラーの文面の先頭にコードを付ける (例: `[not_found] ...`)
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`fs_stat` に `missing_ok` を加え、存在しない場合とリンク切れを `exists: false` で返す。bridge は `missing_ok` を入力スキーマの `hasProperty` で確かめ、ない接続先を転送の開始時に拒否し、`notExist()` を削除する。[Q-025](#q-025-bl-060-バイト列の表し方の引数の名前) と [Q-027](#q-027-bl-060-件数とバイト数の上限の引数の名前) の `fs_read` と `fs_write` の引数名の変更も、同じ仕組みで旧版の接続先を拒否する。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、(2) 名前と意味をそろえる、を優先しました。  
理由: A は、存在しないことを失敗ではなく出力の値で表し、既存の `missing_ok` と名前がそろいます。旧版の接続先の検出も、既存の `hasProperty` の仕組みの延長です。B はすべてのツールに効きますが、旧版の接続先は `_meta` を返さないため、スキーマからは対応を判別できず、版の比較という別の仕組みが要ります。今、コードで分類する必要があるのは「存在しない」だけです。C は文面の解析が残ります。

**Related**

前案件の BL-107 (`follow` と旧版の接続先の拒否)

### Q-004 BL-056 CLI の終了コードの体系

**Status**

解決済み

**Question**

`remote-hands` のすべてのサブコマンドの終了コードを、どの体系にそろえますか。

**Context**

現在、サブコマンドごとに終了コードが違います (複製のビルドで実行して確認)。

| サブコマンド | 使い方の誤り | セッションなし・実行時の失敗 |
| --- | --- | --- |
| (サーバー) | 2 (未知のフラグ)、1 (値の誤り) | |
| `bridge` | 1 | 1 |
| `session` | 2 | `status`、`stop` でセッションなしは 1 |
| `call`、`tools` | 2 | セッションなしは 3、ツールの失敗は 1 |
| `ssh-pass` | 2 | 1 |
| `connect` | 1 | 1 |

`connect` は OpenSSH の `ProxyCommand` から起動されますが、OpenSSH は `ProxyCommand` の終了コードの値を区別しません。文書は、`docs/ja/reference.md:57`、`:100`、`:1723`、`:1747`、`docs/ja/cli-without-mcp.md`、`remote-hands-cli` の `SKILL.md` に終了コードを書いています。`internal/cli/cli_test.go`、`internal/sshpass/sshpass_test.go`、`internal/routeproxy/routeproxy_test.go` が現在の値を検査しています。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) すべてのサブコマンドで、0 成功、1 実行時の失敗、2 使い方の誤り、3 セッションがない・接続が切れた、130 割り込みにする (`connect` と `bridge` の使い方の誤りを 2 に、`session status` と `session stop` のセッションなしを 3 に変える)
- [ ] B: A と同じにするが、`connect` だけは現在の値 (すべて 1) を残す
- [ ] C: BSD の sysexits (64 使い方の誤り、69 接続できない、など) にそろえる
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足: Aだが、3は使うべきではない。非 0 コードは 1 から 125 とし、3 は Windows の abort() が 3 を使うため避けるべきです。

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択と補足を確認した。補足は、0 以外の終了コードを 1〜125 に限り、Windows の `abort()` が使う 3 を避けるという条件である。A の 3 (セッションがない・接続が切れた) と 130 (割り込み) は、この条件に合わない。0 成功、1 実行時の失敗、2 使い方の誤りは A のとおりに確定し、セッションがない場合と割り込みの値を [Q-042](#q-042-bl-056-セッションがない場合と割り込みの終了コードの値) で確認する。

追記 (2026-12-05 08:16 JST): [Q-042](#q-042-bl-056-セッションがない場合と割り込みの終了コードの値) の回答 A により、セッションがない・接続が切れた場合を 4、割り込みを 5 とすることが決まり、解決済みとした。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前と意味をほかのツールとそろえる、を優先しました。  
理由: A は、`call` がすでに使っている体系 (`docs/ja/reference.md:1747`) を全体に広げるもので、新しい値を作りません。B は `connect` を特例として残します。OpenSSH は値を区別しないため、特例を残す利点はありません。C は、既存の `call` の値もすべて変わり、利用者とエージェントが覚える値が増えます。

**Related**

[Q-005](#q-005-bl-056-ヘルプの出力先と終了コード)、[Q-006](#q-006-bl-056-サブコマンドの振り分けと引数の解析の仕組み)

### Q-005 BL-056 ヘルプの出力先と終了コード

**Status**

解決済み

**Question**

明示的に求められたヘルプと、使い方の誤りのときの使い方を、どこへ出力しますか。

**Context**

現在、ヘルプの出力先はサブコマンドごとに違います。`call --help`、`session help`、`ssh-pass --help` は標準出力、`call TOOL --help`、`tools --help`、`session status --help`、`connect --help`、`bridge --help`、ルートの `--help` は標準エラーです。版の表示も、`--version` は標準出力、`connect -V` は標準エラーです。ルートの `--help` は、Go の既定の「Usage of <実行ファイルの完全なパス>:」とフラグだけを出し、サブコマンドを示しません。`call --help` は、後に何も続かない「options:」で終わります。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 明示的に求められたヘルプ (`help`、`-h`、`--help`) と版の表示は、標準出力に出して終了コード 0 にする。使い方の誤りは、標準エラーに誤りの 1 行と短い使い方を出して終了コード 2 にする
- [ ] B: ヘルプも版の表示も、すべて標準エラーに出す
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。明示的なヘルプと版の表示は標準出力に出して 0、使い方の誤りは標準エラーに出して 2 にする。2 は [Q-004](#q-004-bl-056-cli-の終了コードの体系) の補足の範囲 (1〜125、3 以外) に入り、矛盾しない。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) をほかのツールとの一貫性として、GNU のコマンドの慣例に合わせることを優先しました。  
理由: 求められた出力は標準出力に出すと、エージェントがパイプで読み取れます。誤りは標準エラーに出すと、出力と混ざりません。`connect -V` と `connect --help` も標準出力に変わり、`internal/routeproxy/routeproxy_test.go` の検査を直します。

**Related**

[Q-004](#q-004-bl-056-cli-の終了コードの体系)、[Q-006](#q-006-bl-056-サブコマンドの振り分けと引数の解析の仕組み)

### Q-006 BL-056 サブコマンドの振り分けと引数の解析の仕組み

**Status**

解決済み

**Question**

サブコマンドの振り分けと引数の解析を、どの範囲で 1 つの仕組みにしますか。

**Context**

`cmd/remote-hands/main.go:51-120` は、補助役 (ヘルパー) の先行判定 4 つ (sudo 用の askpass、環境の書き出し役、ssh-pass の askpass、`ssh`・`scp` という名前のリンクとしての起動) の後に、`if` と `switch` を 6 か所続けて振り分けます。各サブコマンドの入口の関数の形は 5 種類あり、引数の解析も `flag.FlagSet` (ルート、`bridge`、`session` の子コマンド、`call`)、手書き (`ssh-pass`、`connect`、`session` の子コマンドの振り分け) に分かれます。`ssh-pass set a@b --stdin` は、オプションの位置が固定のため使い方の誤りになり、`session list --help` は「unexpected argument」になります。

先行判定は、問い合わせの文言などの任意の引数で起動されるため、振り分けより前に置く必要があり、`sshpass` の判定は `ssh` という名前のリンクの判定より前に置く必要があります (`main.go:60-61` のコメント)。`ssh` と `scp` は、すべての引数を OpenSSH へ渡します。`connect` は、`connect.c` と同じ引数の形を受け付けます。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `main.go` にサブコマンドの表 (名前、関数、1 行の要約) を 1 つ置き、入口の関数の形を 1 つにそろえる。引数の解析は、共通の部品 (`--help` で標準出力に使い方を出して 0、誤りで 2) で行い、子コマンドを持つ `session` と `ssh-pass` も同じ表の仕組みで振り分ける。先行判定 4 つは表より前に固定し、`ssh`、`scp` (引数をそのまま渡す) と `connect` (`connect.c` の形の引数) は、表には載せるが引数の解析を共通の部品に通さない
- [ ] B: 表はルートだけに置き、各サブコマンドの中の解析は現在のまま、出力先と終了コードだけを直す
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`main.go` にサブコマンドの表を 1 つ置き、引数の解析を共通の部品で行う。先行判定 4 つは表より前に固定し、`ssh`、`scp`、`connect` は共通の解析を通さない。共通の部品の終了コードは [Q-004](#q-004-bl-056-cli-の終了コードの体系) と [Q-005](#q-005-bl-056-ヘルプの出力先と終了コード) に合わせる。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、を優先しました。  
理由: A では、ヘルプの出力先、終了コード、未知のコマンドの扱いを 1 か所で決められ、サブコマンドを追加しても不統一が生じません。B は、Q-004 と Q-005 の規則を各サブコマンドで個別に守ることになり、ずれが再発します。`ssh`、`scp`、`connect` は、引数の形を外部のコマンドに合わせる必要があるため、解析だけを例外にします。

**Related**

[Q-004](#q-004-bl-056-cli-の終了コードの体系)、[Q-005](#q-005-bl-056-ヘルプの出力先と終了コード)、[Q-007](#q-007-bl-056-help-を位置引数として受け付けるか)

### Q-007 BL-056 help を位置引数として受け付けるか

**Status**

解決済み

**Question**

`help` という語を、ヘルプの要求として受け付けますか。

**Context**

現在、`remote-hands help` は一般的な使い方を終了コード 2 で出します。`call help` と `tools help` は `help` をツール名として扱って終了コード 3、`bridge help` は `help` を接続先で起動するコマンドとして実行します (Windows では `help.exe` が起動して失敗します)。`session help` と `ssh-pass help` はヘルプを出します。`help` という名前のツールは存在しません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `remote-hands help [サブコマンド]` と、各サブコマンドの最初の引数の `help` を、ヘルプの要求として受け付ける。`bridge` と `session start` は、起動するコマンドの前 (`--` より前) の位置だけで受け付ける
- [ ] B: ヘルプの要求は `-h` と `--help` だけにし、`help` は通常の引数として扱う (`session help` と `ssh-pass help` も受け付けなくする)
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`remote-hands help [サブコマンド]` と各サブコマンドの最初の引数の `help` を受け付け、`bridge` と `session start` では `--` より前の位置だけで受け付ける。[Q-006](#q-006-bl-056-サブコマンドの振り分けと引数の解析の仕組み) の共通の部品で実現する。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) をサブコマンドの間で一貫させることを優先しました。  
理由: `session help` と `ssh-pass help` がすでに受け付けているため、A はそれを全体に広げます。B は、すでにある受け付けを削ります。`help` という名前のツールやコマンドを呼べなくなるのは、`call` と `tools` の最初の引数だけです。

**Related**

[Q-006](#q-006-bl-056-サブコマンドの振り分けと引数の解析の仕組み)、[Q-008](#q-008-bl-056-version-サブコマンド)

### Q-008 BL-056 version サブコマンド

**Status**

解決済み

**Question**

`remote-hands version` を、版の表示として受け付けますか。

**Context**

現在、版の表示は `remote-hands --version` (標準出力) と `connect -V` (標準エラー) です。`remote-hands version` は、一般的な使い方を終了コード 2 で出します。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `remote-hands version` と `remote-hands --version` の両方を受け付け、同じ内容を標準出力に出す。`connect -V` も標準出力に出す
- [ ] B: `--version` だけにし、`version` は未知のコマンドとして扱う
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`remote-hands version` と `--version` の両方を受け付けて標準出力に出し、`connect -V` も標準出力に出す。[Q-005](#q-005-bl-056-ヘルプの出力先と終了コード) の「版の表示は標準出力、終了コード 0」と一致する。

**Recommendation**

推奨: A  
優先した基準: [Q-007](#q-007-bl-056-help-を位置引数として受け付けるか) の A と同じ形 (語のサブコマンドと、`--` で始まるオプションの両方) にそろえることを優先しました。  
理由: `help` と `--help` の両方を受け付けるなら、`version` と `--version` も同じ扱いにすると、規則が 1 つになります。Q-007 で B を選ぶ場合は、この Q も B が一貫します。

**Related**

[Q-007](#q-007-bl-056-help-を位置引数として受け付けるか)

### Q-009 BL-056 セッションを選ぶオプションの名前

**Status**

解決済み

**Question**

セッションを選ぶオプションの名前を、どれにそろえますか。

**Context**

`session start`、`session status`、`session stop` は `--name`、`call` と `tools` は `--session` でセッションを選びます。`session stop --session e` は「flag provided but not defined」で失敗します。環境変数は `REMOTE_HANDS_SESSION` です。LADR-006 により、古い名前を別名として残すことは前提にしません。文書は `docs/ja/cli-without-mcp.md` と `remote-hands-cli` の `SKILL.md:30`、`:43`、`:127` が、2 つの名前の使い分けを書いています。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) すべて `--session` にする (`session start --session NAME` など)
- [ ] B: すべて `--name` にする (`call --name NAME TOOL` など)
- [ ] C: `session` の子コマンドは位置引数 (`session stop NAME`) にし、`call` と `tools` は `--session` のままにする
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。セッションを選ぶオプションをすべて `--session` にする (`session start --name` も `--session` に変わる)。互換のための別名は残さない (前案件の LADR-006)。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前と意味をそろえる、を優先しました。  
理由: `--session` は環境変数 `REMOTE_HANDS_SESSION` と名前が一致し、`call` のように別の引数と並んでも何を指すかが明確です。B の `--name` は、`call` ではツールの名前と取り違えやすくなります。C は、同じ指定に 2 つの形が残ります。

**Related**

[Q-006](#q-006-bl-056-サブコマンドの振り分けと引数の解析の仕組み)

### Q-010 BL-057 本人限定の権限処理と端末処理の集約先

**Status**

解決済み

**Question**

本人だけに権限を絞る処理と、端末の処理を、どのパッケージに集めますか。

**Context**

本人限定の権限処理は、3 つのパッケージにあります。

- Windows の DACL の設定: `internal/ownerdir/restrict_windows.go:14-33` (ディレクトリ用、`D:P(A;OICI;FA;;;SID)`) と `internal/sshpass/protect_windows.go:58-78` (ファイル用、`D:P(A;;FA;;;SID)`) が、同じ手順で、違いは `OICI` だけです。
- 所有者と権限の検査: `ownerdir.check` (ディレクトリ)、`sshpass.checkStore` (ssh-pass の保存ファイル)、`routeproxy.checkedOpen` (`connect --password-file`。OpenSSH の `~/.ssh/config` と同じ基準) の 3 種類です。アカウント名の取得と Administrators の判定も、`ownerdir` と `routeproxy` に 2 通りあります。

端末の処理は、次のとおりです。

- `routeproxy` の `promptLine` (`tty_unix.go`、`tty_windows.go`) が、端末の判定、`/dev/tty` または `CONIN$` を開く処理、エコーの切り替え、シグナルを受けた復元、入力の破棄を持ちます。
- `sshpass` は、パスワードの問い合わせと読み取りのためだけに `routeproxy` (HTTP プロキシの中継のパッケージ) を import しています (`store.go:16`、`askpass.go:205`、`cli.go:98`)。
- `session` は、端末の判定 (`os_unix.go:43`、`os_windows.go:29`) と入力の破棄 (`flush_linux.go`、`flush_darwin.go`、`flush_windows.go`) を、`routeproxy` と違う方式で別に持ちます。接続先側の `proc/console_windows.go:100` も、同じ判定を持ちます。

対策元の一覧が併せて行うとしていた BL-009 と BL-016 は、前々案件より前に対応済みです (`docs/prompts/past/261203-review-backlog.md`)。`golang.org/x/term` は依存にありません。`x/term` には、エコーありの行入力、シグナルを受けた復元、入力の破棄がありません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 2 つのパッケージに分ける。`ownerdir` を、本人限定のディレクトリとファイルの作成・制限・検査を扱うパッケージに広げる。新しい `internal/term` に、端末の判定、入力の破棄、行とパスワードの問い合わせを置く。`session`、`sshpass`、`routeproxy`、`proc` が、この 2 つを使う
- [ ] B: A と同じ構成で、`internal/term` の一部に `golang.org/x/term` を使う
- [ ] C: 権限と端末の処理を、どちらも `ownerdir` にまとめる
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`ownerdir` を本人限定のディレクトリとファイルの作成・制限・検査のパッケージに広げ、新しい `internal/term` に端末の処理を置く。`session`、`sshpass`、`routeproxy`、`proc` がこの 2 つを使う。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (3) 部品の責務を分け、層をまたぐ依存を増やさない、を優先しました。  
理由: 権限と端末は別の責務なので、C のように 1 つのパッケージに混ぜると (3) に反します。A では、`sshpass` から `routeproxy` への依存がなくなり、2 つのパッケージはほかの内部パッケージに依存しない末端の部品になります。B は依存を 1 つ増やしますが、必要な処理の多くは `x/term` にないため、自前の実装が残り、端末の処理が 2 つの方式に分かれます。

**Related**

[Q-011](#q-011-bl-057-ファイルの権限の検査の基準)、[Q-012](#q-012-bl-057-windows-の-ssh-pass-の保存先の保護)

### Q-011 BL-057 ファイルの権限の検査の基準

**Status**

解決済み

**Question**

`connect --password-file` で読むファイルと、ssh-pass の保存ファイルの権限の検査を、どの基準にしますか。

**Context**

現在の基準は 2 通りです。`connect --password-file` は、OpenSSH の `~/.ssh/config` と同じく、所有者が root か本人で、グループと他者の書き込み権だけを拒否します (`internal/routeproxy/perm_unix.go:14-38`、`perm_windows.go:28-84`)。`docs/ja/ssh-proxy.md` は、この条件を「OpenSSH と同じ条件」と書いています。ssh-pass の保存ファイルは、Unix では本人だけが読み書きできること (`perm & 0o077 == 0`) を求めます (`internal/sshpass/protect_other.go:28-46`)。

```text
A の場合: 0644 の --password-file は読める (OpenSSH と同じ)。ssh-pass の保存ファイルは 0600 でなければ拒否
B の場合: 0644 の --password-file も拒否
```

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 2 つの基準を残し、[Q-010](#q-010-bl-057-本人限定の権限処理と端末処理の集約先) の集約先のパッケージに、別の関数名 (OpenSSH と同じ基準、本人限定の基準) で並べる
- [ ] B: 本人限定の基準 1 つにそろえ、`connect --password-file` も、グループと他者が読めるファイルを拒否する
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。OpenSSH と同じ基準と本人限定の基準を、[Q-010](#q-010-bl-057-本人限定の権限処理と端末処理の集約先) の `ownerdir` に別の関数名で並べる。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前と意味をほかのツールとそろえる、を優先しました。  
理由: `--password-file` は、OpenSSH の設定と同じ場所に置かれ、利用者が OpenSSH と同じ条件を期待するファイルです。ssh-pass の保存ファイルは、このツールだけが作るファイルで、本人限定が前提です。2 つは対象が違うため、基準を分けたまま 1 か所に置くことで、(1) と (2) の両方を満たせます。

**Related**

[Q-010](#q-010-bl-057-本人限定の権限処理と端末処理の集約先)

### Q-012 BL-057 Windows の ssh-pass の保存先の保護

**Status**

解決済み

**Question**

Windows の ssh-pass の保存先のディレクトリとファイルを、Unix と同じく本人限定で作成・検査しますか。

**Context**

Unix では、ssh-pass の保存先のディレクトリを `ownerdir.Ensure` で作り、保存ファイルの所有者と権限を検査します。Windows では、ディレクトリを `os.MkdirAll` で作るだけで、保存ファイルの検査はしません (`internal/sshpass/protect_windows.go:80-85`)。保存ファイルには DACL を設定し (`secureFile`)、内容は DPAPI で暗号化しています。セッションのディレクトリは、Windows でも `ownerdir.Ensure` (本人限定の DACL) を使います。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) Windows でも、保存先のディレクトリを `ownerdir.Ensure` で作り、保存ファイルを読む前に本人限定の基準で検査する。保存ファイルの DACL の設定は、集約先のパッケージのファイル用の関数を使う
- [ ] B: 現在のままにする (Windows は DPAPI の暗号化だけに頼る)
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。Windows でも ssh-pass の保存先を `ownerdir.Ensure` で作り、読む前に本人限定の基準で検査する。DACL の設定は [Q-010](#q-010-bl-057-本人限定の権限処理と端末処理の集約先) のファイル用の関数を使う。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 意味をほかの OS とそろえる、を優先しました。  
理由: A では、保存先の扱いが OS によって変わらず、セッションのディレクトリとも同じ部品を使います。DPAPI は他の利用者による復号を防ぎますが、他の利用者による削除や差し替えは、DACL の検査がないと検出できません。

**Related**

[Q-010](#q-010-bl-057-本人限定の権限処理と端末処理の集約先)、[Q-011](#q-011-bl-057-ファイルの権限の検査の基準)

### Q-013 BL-058 接続の失敗の分類の置き場所

**Status**

解決済み

**Question**

接続の失敗を理由のコードに分類する処理を、どこに置きますか。

**Context**

接続の失敗を理由のコード (拒否、接続の拒否、時間切れ、名前解決の失敗など) に分類する `dialCode` と `listenCode` は、`internal/forward/spec.go:160-195` にあり、ポート転送だけが使います。`dialCode` は、宛先が許可されないことを `policy.ErrNotAllowed` で判定します (`:164`)。HTTP プロキシ (`clientproxy`) は、すべての失敗を「connection from bridge failed」(`gateway.go:144-147`) や「HTTP request from bridge failed」(`:178`) にし、拒否、名前解決の失敗、時間切れを区別しません。`channel` と `policy` は、どちらもほかの内部パッケージを import していません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `channel` に移し、`forward` と `clientproxy` の両方が使う。宛先が許可されないことは、`policy` を import せず、エラーが持つメソッド (例: `NotAllowed() bool`) で判定し、`policy` のエラーがそのメソッドを持つ
- [ ] B: `channel` に移し、`channel` が `policy` を import して `policy.ErrNotAllowed` で判定する
- [ ] C: 新しいパッケージ (`internal/netcode` など) を作って置く
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。接続の失敗の分類を `channel` に移し、宛先が許可されないことは `policy` を import せずにエラーのメソッド (`NotAllowed() bool` など) で判定する。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、と (3) 層をまたぐ依存を増やさない、を優先しました。  
理由: 理由のコード (`Describe` など) はすでに `channel` にあり、分類もそこに置くと、コードとその作り方が 1 か所にそろいます。B は、チャネルの部品が許可の規則のパッケージに依存し、依存が 1 本増えます。C は、`channel` の理由のコードと分類が別のパッケージに分かれます。

**Related**

[Q-014](#q-014-bl-058-接続のイベントの型)、[Q-019](#q-019-bl-058-接続先側の拒否の表し方)

### Q-014 BL-058 接続のイベントの型

**Status**

解決済み

**Question**

`forward_status` と `proxy_status` が返す接続のイベントの型を、共通にしますか。

**Context**

2 つのツールのイベントは、別々の型です。

- `forward_status`: `seq`、`time`、`forward_id`、`connection_id` (省略あり)、`direction`、`host`、`port`、`result`、`reason`
- `proxy_status`: `seq`、`time`、`connection_id` (省略なし)、`host`、`port`、`result`、`reason`、`count` (認証の失敗の連続をまとめる数)

共通の部分 (`seq`、`time`、`connection_id`、`host`、`port`、`result`、`reason`) の意味と規則も、[Q-015](#q-015-bl-058-1-つの接続のイベントの数)、[Q-016](#q-016-bl-058-connection_id-の採番) のとおり違っています。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `channel` に共通の接続のイベントの型を置き、各機能は固有のフィールド (`forward_id`、`direction`、`count`) だけを加える
- [ ] B: 型は機能ごとに分けたまま、規則だけを文書でそろえる
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`channel` に共通の接続のイベントの型を置き、各機能は固有のフィールド (`forward_id`、`direction`、`count`) だけを加える。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、を優先しました。  
理由: A では、共通の部分の名前、省略の有無、意味が型で固定され、機能を追加しても同じ形になります。B は、型が分かれたままのため、ずれが再発します。

**Related**

[Q-013](#q-013-bl-058-接続の失敗の分類の置き場所)、[Q-015](#q-015-bl-058-1-つの接続のイベントの数)、[Q-016](#q-016-bl-058-connection_id-の採番)

### Q-015 BL-058 1 つの接続のイベントの数

**Status**

解決済み

**Question**

1 つの接続について、イベントをいくつ記録しますか。

**Context**

HTTP プロキシは、宛先を許可した時点で `allowed`・「destination allowed」を記録し (`internal/clientproxy/gateway.go:129`)、接続に失敗するとさらに `failed` を記録します。そのため、失敗した接続は 2 つのイベントになり、成功した接続のイベントは「接続が確立した」ではなく「宛先を許可した」を意味します。ポート転送は、最終結果だけを 1 つ記録します。HTTP の 1 つの接続の上で複数の要求を送る場合 (keep-alive)、プロキシは、ストリームの単位で記録します。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 最終結果 (確立、拒否、失敗) の 1 つだけを記録する。`allowed` は確立の意味だけにし、「destination allowed」は廃止する
- [ ] B: 「許可の判定」と「最終結果」の 2 つを、両方の機能で記録する
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。1 つの接続のイベントは最終結果 (確立、拒否、失敗) の 1 つにし、「destination allowed」を廃止する。操作ログのキーの変更は [Q-033](#q-033-bl-082-操作ログの記録の種別の表) のとおり、変更の PR で表も直す。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 意味をそろえる、を優先しました。  
理由: 状態のツールの読み手が知りたいのは、接続ができたかどうかと、できなかった理由です。A では、1 つの接続が 1 つの行になり、件数の上限 (`limit`) の中で見られる接続の数も増えます。B は、ポート転送のイベントが倍になります。

**Related**

[Q-014](#q-014-bl-058-接続のイベントの型)

### Q-016 BL-058 connection_id の採番

**Status**

解決済み

**Question**

イベントの `connection_id` を、何から採番しますか。

**Context**

HTTP プロキシは、チャネルのストリーム ID を `connection_id` にし (`internal/clientproxy/gateway.go:110`)、ストリームを開く前の拒否 (上限、認証の失敗) では 0 を出します。ポート転送は、独自のカウンター (`internal/forward/bridge.go:279-284`) を使い、0 のときはフィールドを省略します。2 つの機能の ID は、同じセッションの中で重なります。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) セッションに 1 つのカウンターを `channel` に置き、接続の試行の開始時に採番する。すべての機能で一意で、常に値を持つ (省略しない)
- [ ] B: チャネルのストリーム ID にそろえる (ストリームを開く前の拒否には ID がない)
- [ ] C: 機能ごとのカウンターにそろえる
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`channel` にセッションで 1 つのカウンターを置き、接続の試行の開始時に採番する。`connection_id` は常に値を持つ。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) と (2) を優先しました。  
理由: A では、ID が 1 か所で作られ、どの機能のどの結果にも値があります。B は、ストリームを開く前の拒否に ID を付けられません。C は、2 つの機能の ID が重なります。

**Related**

[Q-014](#q-014-bl-058-接続のイベントの型)

### Q-017 BL-058 同時接続数の上限

**Status**

解決済み

**Question**

機能ごとの同時接続数の上限を、どう持ちますか。

**Context**

チャネルは、セッション全体で開けるストリームを 64 に制限します (`channel.MaxStreams`、`internal/channel/protocol.go:22`)。これとは別に、機能ごとの上限が 3 か所に、別々の実装であります。

- `internal/clientproxy/listener.go:14-38`: 受け付けた TCP 接続を `MaxStreams` と比べ、超えたら 503 を返して記録します。
- `internal/remotedns/target.go:163`: 64 を直書きし、超えたら何も知らせずに閉じます。
- `internal/remotedns/stub.go:80`: 64 を直書きし、UDP と TCP で共有し、超えたら何も知らせずに捨てます。

ポート転送の待ち受けには、機能ごとの上限がなく、チャネルの上限に達したときに「connection limit reached」を記録します。HTTP プロキシの認証前の接続や keep-alive で待っている接続、名前解決の UDP は、ストリームを使わないため、チャネルの上限では数えられません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 上限の部品を `channel` に 1 つ作り (上限に達したら記録の関数を呼ぶ)、HTTP プロキシの待ち受け、名前解決の接続先側と bridge 側、ポート転送の待ち受け (ローカルと SOCKS) に、同じ値 (`MaxStreams`) で使う
- [ ] B: 機能ごとの上限をなくし、チャネルの上限だけにする
- [ ] C: セッション全体で 1 つの共有の上限にする
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`channel` に上限の部品を 1 つ作り、HTTP プロキシ、名前解決 (接続先側と bridge 側)、ポート転送の待ち受け (ローカルと SOCKS) に `MaxStreams` で使う。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、を優先しました。  
理由: A では、上限の値と超えたときの動作が 1 か所で決まり、ポート転送も同じ扱いになります。B は、ストリームを使わない接続 (認証前の接続、名前解決の UDP) に上限がなくなります。C は、1 つの機能の接続が多いと、ほかの機能が使えなくなります。

**Related**

[Q-018](#q-018-bl-058-名前解決の上限での拒否の記録)

### Q-018 BL-058 名前解決の上限での拒否の記録

**Status**

解決済み

**Question**

名前解決 (remote-dns) が同時接続数の上限で要求を拒否したことを、どこに記録しますか。

**Context**

remote-dns には、状態のツールも操作ログの記録もありません。上限で拒否した要求は、何も記録されずに捨てられます。remote-dns の診断手段の全体は、範囲外の BL-050 (状態、履歴、操作ログ) の課題です。[Q-017](#q-017-bl-058-同時接続数の上限) で A を選ぶと、上限の部品が記録の関数を呼べるようになります。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) この案件では、上限の部品の記録の関数を、接続先側では操作ログの `limit` の記録 (HTTP プロキシと同じ種別) に、bridge 側では bridge のログ (標準エラー) につなぐ。状態のツールなどの診断手段は BL-050 で扱う
- [ ] B: この案件では記録せず、BL-050 でまとめて扱う
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。[Q-017](#q-017-bl-058-同時接続数の上限) の上限の部品の記録の関数を、接続先側は操作ログの `limit`、bridge 側は bridge のログにつなぐ。状態のツールなどの診断手段は、範囲外の BL-050 で扱う。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 機能の間で動作をそろえる、を優先しました。  
理由: A では、上限に達したときの動作 (記録する) が、HTTP プロキシと名前解決で同じになります。記録先は既存のものだけで、新しい仕組みを作りません。B は、上限の部品を共通にしても、名前解決だけが記録しない特例として残ります。

**Related**

[Q-017](#q-017-bl-058-同時接続数の上限)、範囲外の BL-050

### Q-019 BL-058 接続先側の拒否の表し方

**Status**

解決済み

**Question**

接続先の規則で拒否されたことを、イベントでどう表しますか。

**Context**

ポート転送は、接続先が拒否した場合に、理由の文に「 by target」を付けます (`internal/forward/spec.go:199-205`)。HTTP プロキシの接続先側の拒否は、bridge のイベントでは区別されません。bridge 側の規則 (`--proxy-allow-host` など) と、接続先側の規則 (`--allow-host` など) の、どちらで拒否されたかは、規則を直すときに必要な情報です。

```json
// A の場合
{"result": "denied", "reason": "not allowed", "side": "target"}
// B の場合
{"result": "denied", "reason": "not allowed by target"}
```

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 共通のイベントに `side` フィールド (`bridge` か `target`) を加え、理由の文は加工しない
- [ ] B: 接続先側の拒否に別の理由のコード (`not_allowed_by_target` など) を作る
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。[Q-014](#q-014-bl-058-接続のイベントの型) の共通のイベントに `side` (`bridge` か `target`) を加え、理由の文は加工しない。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 特例を作らない、を優先しました。  
理由: A では、理由のコードの種類が増えず、どちらの側かという別の情報を別のフィールドで表します。B は、拒否のほかの理由 (上限、時間切れ) にも側の区別が必要になったときに、コードが倍に増えます。

**Related**

[Q-013](#q-013-bl-058-接続の失敗の分類の置き場所)、[Q-014](#q-014-bl-058-接続のイベントの型)

### Q-020 BL-059 bridge と接続先のオプション名の規則

**Status**

解決済み

**Question**

bridge と接続先のオプション名を、どの規則でそろえますか。

**Context**

現在の名前は次のとおりです (`internal/bridge/bridge.go:74-101`、`cmd/remote-hands/main.go:136-168`)。

| 機能 | bridge (手元) | 接続先 |
| --- | --- | --- |
| HTTP プロキシの有効化 | `--proxy` | `--client-proxy` |
| HTTP プロキシの宛先の規則 | `--proxy-allow-host`、`--proxy-deny-host` | `--allow-host` (コマンドなどと共通) |
| ローカル転送 | `--forward-local SPEC` (転送の指定)、`--forward-allow-local RULE` (宛先の規則) | `--allow-forward-local` (許可のスイッチ) |
| リモート転送 | `--forward-remote SPEC`、`--forward-allow-remote RULE` | `--allow-forward-remote`、`--allow-forward-remote-port` |
| ファイル転送の手元のパス | `--allow-local-path`、`--allow-local-read-path` | (`--allow-path`、`--allow-read-path` は接続先のパス) |
| 名前解決 | `--remote-dns` | `--remote-dns` |

`--forward-allow-local` (bridge の宛先の規則) と `--allow-forward-local` (接続先の許可のスイッチ) は、語順だけが違います。名前の型が、`<機能>-allow-<対象>`、`<機能>-allow-<向き>`、`allow-<側>-<対象>` の 3 通りあります。LADR-006 により、古い名前は別名として残しません。名前は、コード、テスト、`docs/ja` と `docs/en` の 11 組の文書、`README.md`、4 つのスキル (登録のスクリプトを含む) に現れます。

```text
A の場合
  bridge: --proxy, --proxy-allow-host, --proxy-deny-host,
          --forward-local SPEC, --forward-local-allow-host RULE,
          --forward-remote SPEC, --forward-remote-allow-host RULE,
          --transfer-allow-path, --transfer-allow-read-path
  接続先: --permit-proxy, --permit-forward-local, --permit-forward-remote,
          --forward-remote-allow-port
B の場合
  接続先: --proxy, --forward-local, --forward-remote (真偽値)。ほかは A と同じ
```

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 規則のオプションは `<機能>-<向き>-allow-<対象>` の形 (`--forward-local-allow-host` など) にし、ファイル転送の手元のパスも `--transfer-allow-path` にする。接続先の機能の許可のスイッチは `--permit-<機能>` (`--permit-proxy`、`--permit-forward-local`、`--permit-forward-remote`) にし、bridge の転送の指定や規則と語で区別する
- [ ] B: A と同じ規則で、接続先のスイッチは bridge と同じ名前 (`--proxy`、`--forward-local`、`--forward-remote`) にする。bridge では転送の指定、接続先では真偽値と、同じ名前で型が違う
- [ ] C: bridge の `--forward-allow-local` と `--forward-allow-remote` だけを `--forward-local-allow-host` と `--forward-remote-allow-host` に変え、ほかは変えない
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。規則のオプションを `<機能>-<向き>-allow-<対象>` の形にし、ファイル転送の手元のパスを `--transfer-allow-path`、接続先の機能の許可のスイッチを `--permit-<機能>` にする。互換のための別名は残さない。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前と意味をそろえる、を優先しました。  
理由: A では、名前から、どちら側の、どの機能の、何を指定するかが読み取れ、同じ名前に違う型が付くこともありません。B は、`--forward-local` が bridge と接続先で別の意味になり、取り違えが残ります。C は、名前の型の不統一 (3 通り) と、`--proxy` と `--client-proxy` の違いが残ります。

**Related**

[Q-021](#q-021-bl-059-bridge-の宛先の規則の書式)、[Q-022](#q-022-bl-059-出力のフィールド名)

### Q-021 BL-059 bridge の宛先の規則の書式

**Status**

解決済み

**Question**

bridge の宛先の規則の書式を、接続先の `--allow-host` とそろえますか。

**Context**

bridge の宛先の規則 (`--proxy-allow-host` など) は、1 回の指定に 1 つの規則で、ホストの glob と省略できる `:ポート` だけを受け付けます (`internal/policy/names.go:19-34`)。接続先の `--allow-host` は、カンマ区切りの複数の規則と、CIDR、`unix:` を受け付けます。拒否の規則は、bridge の HTTP プロキシにだけあり (`--proxy-deny-host`)、ポート転送にはありません。ポート転送の拒否の規則を加えることは、機能の追加になるため、この Q の対象にしていません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 規則の解釈を 1 つの関数にし、bridge の規則も、カンマ区切りと CIDR を受け付ける (`unix:` は宛先が TCP の規則では拒否する)
- [ ] B: 書式は変えず、名前だけをそろえる
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。規則の解釈を 1 つの関数にし、bridge の規則もカンマ区切りと CIDR を受け付ける。宛先が TCP の規則では `unix:` を拒否する。ポート転送の拒否の規則がない点は、範囲外の BL-113 に記録済み。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、と (2) 意味をそろえる、を優先しました。  
理由: 同じ「宛先の規則」が、bridge と接続先で別の書式と別の解釈を持つと、同じ値が片方でだけ通ります。A では、解釈が 1 つになります。ポート転送の拒否の規則は、この案件の残課題一覧に記録します。

**Related**

[Q-020](#q-020-bl-059-bridge-と接続先のオプション名の規則)

### Q-022 BL-059 出力のフィールド名

**Status**

解決済み

**Question**

オプション名を変える場合、それを映した出力のフィールド名も変えますか。

**Context**

オプション名を映したフィールドが、出力に 2 か所あります。`sys_get_info` の `forward_local`、`forward_remote` (接続先の許可のスイッチ。`internal/tools/system.go:120-121`) と、`forward_status` の `allow_local`、`allow_remote` (bridge の宛先の規則。`internal/forward/bridge.go:63-64`) です。`proxy_status` は `allow_hosts` と `deny_hosts` を返します。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) [Q-020](#q-020-bl-059-bridge-と接続先のオプション名の規則) で決めた名前に合わせて変える (A の場合: `sys_get_info` は `permit_forward_local`、`permit_forward_remote`、`forward_status` は `local_allow_hosts`、`remote_allow_hosts`)
- [ ] B: 出力のフィールド名は変えない
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。[Q-020](#q-020-bl-059-bridge-と接続先のオプション名の規則) の名前に合わせ、`sys_get_info` を `permit_forward_local`、`permit_forward_remote`、`forward_status` を `local_allow_hosts`、`remote_allow_hosts` にする。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前と意味をそろえる、を優先しました。  
理由: 状態の出力を見た利用者が、そのまま対応するオプションを探せるようにします。B は、オプションと出力で名前がずれます。

**Related**

[Q-020](#q-020-bl-059-bridge-と接続先のオプション名の規則)

### Q-023 BL-060 文字コードの判定と復号の共通部品の置き場所

**Status**

解決済み

**Question**

文字コードの判定と復号の共通部品を、どこに置きますか。

**Context**

同じ処理が、次のとおり重複しています (現在のコードで確認)。

- 行ごとの復号 (自動なら行ごとに `DecodeUnlessUTF8`、固定なら `transform.NewReader`): `internal/tools/files.go:331-345`、`internal/tools/search.go:403-416`、`internal/tools/progress.go:146-150`、`internal/textenc/writer.go` の 4 か所
- ファイル全体の判定と復号: `internal/tools/edit.go:168-186`、`search.go:478-490`、`files.go:457-460` の 3 か所。BOM の扱いや、再変換で元に戻るかの確認が、わずかに違います
- BOM と UTF-16 の先頭の判定: `files.go:311-313` と `search.go:461-468`

次の点は判断が要らないため、対策元の恒久対応案のとおりに行います。base64 と text の変換は、入力の `decodeData` と出力の `encodeData` (auto の判定を含む) を `internal/tools/args.go` に置き、`fs_read`、`fs_write`、`net_exchange`、`net_request_http` が使います。列挙の引数の解析を 1 つの関数にし、「unknown X %q (use a, b, c)」の形で取りうる値を示し、文字コードの名前を `*_encoding` に渡した場合は、文字コードの引数名を案内します。上限の手書き (`files.go:441-446`、`:477-481`) は、`clampMax` を広げて使います。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `internal/textenc` に、ファイル全体の判定と復号の関数 1 つと、行のリーダー 1 つを置き、`fs_read`、`fs_edit`、`search_grep`、出力の進捗表示、コマンドの出力の変換がそれを使う。判定の細部 (BOM、再変換の確認) は 1 つにそろえる
- [ ] B: `internal/tools` の中の補助関数として置く (コマンドの出力の変換は `textenc` のまま)
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`internal/textenc` に、ファイル全体の判定と復号の関数 1 つと行のリーダー 1 つを置き、`fs_read`、`fs_edit`、`search_grep`、出力の進捗表示、コマンドの出力の変換がそれを使う。判定の細部は 1 つにそろえる。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、と (3) 責務を分ける、を優先しました。  
理由: 文字コードの判定と復号は `textenc` の責務で、ツールの外 (コマンドの出力の変換) でも使います。B では、`textenc` と `tools` の 2 か所に復号の処理が残ります。

**Related**

[Q-024](#q-024-bl-060-文字コードを表す引数と出力の名前)

### Q-024 BL-060 文字コードを表す引数と出力の名前

**Status**

解決済み

**Question**

文字コードを表す引数と出力の名前を、どうそろえますか。

**Context**

`*_encoding` という名前が、2 つの意味で使われています。

- 文字コード: `exec_run`、`job_start`、`exec_sudo`、`env_init` の `output_encoding`、`stdin_encoding`。出力の `stdout_encoding`、`stderr_encoding` (`proc.Result`)、`output_encoding` (`jobs.Status`)。`sys_get_info` の `console_encoding`、`file_encoding`
- JSON の中でのバイト列の表し方 (text、base64、auto): `fs_read` と `fs_write` の `encoding`、`net_exchange` の `send_encoding`、`receive_encoding`、`net_request_http` の `body_encoding`、`response_encoding`

一方、ファイルと検索のツールは、文字コードを `charset` と呼びます (`fs_read`、`fs_write`、`fs_edit`、`search_grep`、`net_request_http` の出力の `body_charset`)。`fs_read` に `encoding: "shift_jis"` を渡すと「unknown encoding」だけが返ります。LADR-006 により、古い名前は別名として残しません。bridge は、転送で接続先の `fs_read` と `fs_write` の引数名を使います (`internal/bridge/transfer.go:422`、`:569`)。引数名を変える場合は、前案件の BL-107 と同じく、bridge が新しい名前を入力スキーマで確かめ、ない接続先を起動時に拒否します。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 文字コードは `charset` と `<対象>_charset` (`output_charset`、`stdin_charset`、`stdout_charset`、`stderr_charset`、`console_charset`、`file_charset`) にそろえ、`*_encoding` はバイト列の表し方だけに使う
- [ ] B: 文字コードは `*_encoding` にそろえ、バイト列の表し方を別の名前 (`*_format` など) にする
- [ ] C: 名前は変えず、エラーの案内だけを加える
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。文字コードは `charset` と `<対象>_charset` にそろえ、`*_encoding` はバイト列の表し方だけに使う。[Q-025](#q-025-bl-060-バイト列の表し方の引数の名前) と [Q-026](#q-026-bl-060-net_request_http-の応答本文の出力の名前) の名前と重ならない。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前と意味をそろえる、を優先しました。  
理由: A では、変わる名前は実行系と `sys_get_info` だけで、ファイル、検索、ネットワークのツールの名前は変わりません。HTTP の `Content-Encoding` と `charset` の使い分けとも一致します。B は、ファイル、検索、ネットワークのツールの名前がすべて変わります。C は、同じ名前が 2 つの意味を持ったままです。

**Related**

[Q-023](#q-023-bl-060-文字コードの判定と復号の共通部品の置き場所)、[Q-025](#q-025-bl-060-バイト列の表し方の引数の名前)、[Q-026](#q-026-bl-060-net_request_http-の応答本文の出力の名前)

### Q-025 BL-060 バイト列の表し方の引数の名前

**Status**

解決済み

**Question**

バイト列の表し方 (text、base64、auto) を指定する引数の名前を、対象のフィールドの名前に合わせますか。

**Context**

[Q-024](#q-024-bl-060-文字コードを表す引数と出力の名前) の A では、`*_encoding` はバイト列の表し方だけを意味します。現在の名前と、表し方を決める対象のフィールドは、次のとおりです。

| ツール | 引数 | 対象のフィールド |
| --- | --- | --- |
| `fs_read`、`fs_write` | `encoding` | `content` |
| `net_exchange` | `send_encoding` | `send` |
| `net_exchange` | `receive_encoding` | 出力の `received` |
| `net_request_http` | `body_encoding` | 入力の `body` |
| `net_request_http` | `response_encoding` | 出力の `body` (出力では `body_encoding` で結果を返す) |

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `<対象のフィールド>_encoding` にそろえる。`fs_read` と `fs_write` は `content_encoding`、`net_exchange` は `send_encoding` と `received_encoding` にする。`net_request_http` は [Q-026](#q-026-bl-060-net_request_http-の応答本文の出力の名前) で決める
- [ ] B: `fs_read` と `fs_write` の `encoding` は、対象が 1 つで明らかなため、そのまま残す。ほかは A と同じ
- [ ] C: 現在の名前のままにする
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。バイト列の表し方を `<対象のフィールド>_encoding` にそろえる (`content_encoding`、`send_encoding`、`received_encoding`)。bridge の転送が使う `fs_read` と `fs_write` の引数名が変わるため、[Q-003](#q-003-bl-055-fs_stat-が存在しないことを伝える方法) と同じ `hasProperty` の仕組みで旧版の接続先を拒否する。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前の規則を 1 つにする、を優先しました。  
理由: A では、どのツールでも、引数名から対象のフィールドが分かります。B は、規則の例外を 1 つ残します。

**Related**

[Q-024](#q-024-bl-060-文字コードを表す引数と出力の名前)、[Q-026](#q-026-bl-060-net_request_http-の応答本文の出力の名前)

### Q-026 BL-060 net_request_http の応答本文の出力の名前

**Status**

解決済み

**Question**

`net_request_http` の応答本文を返す出力のフィールドの名前を、どうしますか。

**Context**

`net_request_http` は、入力の要求本文を `body`、`body_encoding` で受け取り、出力の応答本文も `body`、`body_encoding`、`body_charset`、`body_bytes`、`body_truncated` で返します。応答本文の表し方の指定は、入力の `response_encoding` です。入力と出力で同じ名前が別の本文を指すため、[Q-025](#q-025-bl-060-バイト列の表し方の引数の名前) の規則 (`<対象のフィールド>_encoding`) では、応答の表し方の指定が入力の `body_encoding` と衝突します。

```text
A の場合
  入力: body, body_encoding, response_body_encoding
  出力: response_body, response_body_encoding, response_body_charset, response_body_bytes, response_body_truncated
B の場合
  入力: request_body, request_body_encoding, body_encoding (応答の表し方)
  出力: body, body_encoding, body_charset, body_bytes, body_truncated
```

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 出力の応答本文を `response_body` とその付随の名前にし、応答の表し方の指定を `response_body_encoding` にする。入力の要求本文は `body` と `body_encoding` のままにする
- [ ] B: 入力の要求本文を `request_body` と `request_body_encoding` にし、出力は `body` などのままにする。応答の表し方の指定は `body_encoding` にする
- [ ] C: 現在の名前のままにし、`response_encoding` を規則の例外とする
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`net_request_http` の出力の応答本文を `response_body` とその付随の名前にし、応答の表し方の指定を `response_body_encoding` にする。入力の `body` と `body_encoding` は変えない。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) を、HTTP の語 (要求の本文は body、応答は response) との一致として優先しました。  
理由: 要求を作る側の引数は、`curl` などの慣例でも `body` と呼ばれ、利用者が最もよく書く引数です。A は、書く側の名前を変えず、読む側の名前を明示します。B は、最もよく書く引数の名前が変わります。

**Related**

[Q-025](#q-025-bl-060-バイト列の表し方の引数の名前)

### Q-027 BL-060 件数とバイト数の上限の引数の名前

**Status**

解決済み

**Question**

返す量の上限を指定する引数の名前を、どうそろえますか。

**Context**

上限の引数の名前は、次のとおりです。

| 種類 | ツールと引数 |
| --- | --- |
| バイト数 | `fs_read` の `length`、`job_read`・`net_exchange`・`net_request_http` の `max_bytes`、`search_grep` の `max_file_bytes` (対象にするファイルの大きさ) |
| 行数 | `fs_read` の `line_count`、`log_query` の `lines` |
| 件数 | `fs_list` の `max_entries`、`search_grep` の `max_matches`、`search_find` の `max_results`、`fs_manifest` の `max_files`、`proc_list` の `max`、`forward_status`・`proxy_status` の `limit` |

bridge は、転送で接続先の `fs_read` の `length` を使います (`internal/bridge/transfer.go:569`)。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `max_<単位>` にそろえる。`fs_read` の `length` を `max_bytes`、`line_count` を `max_lines`、`log_query` の `lines` を `max_entries`、`proc_list` の `max` を `max_processes`、状態のツールの `limit` を `max_events` にする。ほかは変えない
- [ ] B: バイト数だけを `max_bytes` にそろえ、件数と行数は変えない
- [ ] C: 現在の名前のままにする
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。上限の引数を `max_<単位>` にそろえる (`fs_read` の `max_bytes`、`max_lines`、`log_query` の `max_entries`、`proc_list` の `max_processes`、状態のツールの `max_events`)。`fs_read` の引数名の変更は [Q-025](#q-025-bl-060-バイト列の表し方の引数の名前) と同じく旧版の接続先の拒否の対象にする。出力の `truncated` の意味の違いは、範囲外の BL-114 に記録済み。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) 名前の規則を 1 つにする、を優先しました。  
理由: 多くのツールがすでに `max_<単位>` を使っており、A はそれに残りを合わせます。B は、件数の上限の不統一を残します。

**Related**

[Q-024](#q-024-bl-060-文字コードを表す引数と出力の名前)

### Q-028 BL-060 net_check の時間の単位

**Status**

解決済み

**Question**

`net_check` の時間切れの引数 `timeout_ms` (ミリ秒) を、ほかのツールの `timeout_sec` (秒) にそろえますか。

**Context**

時間を指定する引数は、`timeout_sec` (実行系、`env_init`、`net_exchange`、`net_request_http`、`log_query`)、`wait_sec` (`job_read`、`job_stop`、`svc_control`)、`idle_ms` (`job_read`、`net_exchange`。出力が途切れたと判断する間隔)、`timeout_ms` (`net_check` だけ) です。`net_check` は、ポートへの接続を試すツールで、1 秒より短い時間切れを指定する用途があります。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `timeout_ms` のまま残す。時間の引数は、秒の単位で足りるものは `_sec`、1 秒より細かい指定が要るものは `_ms` とし、この規則を開発ガイドの設計上の約束に書く
- [ ] B: `timeout_sec` にそろえる (1 秒より短い時間切れは指定できなくなる)
- [ ] C: `timeout_sec` にそろえ、小数 (0.5 など) を受け付ける
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`net_check` の `timeout_ms` を残し、時間の引数の単位の規則 (秒で足りるものは `_sec`、1 秒より細かいものは `_ms`) を開発ガイドの設計上の約束に書く。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (2) を、単位が名前から分かることとして優先しました。  
理由: `idle_ms` もミリ秒で、単位は名前の接尾辞で明示されています。A は、すでにある規則を明文化するだけです。C は、ほかの `_sec` の引数との間で、小数を受け付けるかどうかが違うことになります。

**Related**

[Q-027](#q-027-bl-060-件数とバイト数の上限の引数の名前)

### Q-029 BL-061 対応するシェルの一覧の持ち方

**Status**

解決済み

**Question**

対応するシェルの一覧を、どの形で 1 か所に持ちますか。

**Context**

対応するシェルの一覧と、それに基づく処理が、次の場所にあります。

- `internal/tools/env.go:397-410` の `validateEnvShell` と、`:24` の引数の説明
- `internal/config/config.go:103-123` の `initShells`、`initShellList` と、`:95-99` の `--windows-shell` の検証 (どの OS でも Windows のシェルを検証)
- `internal/proc/proc_unix.go:13-22`、`proc_windows.go:20-38` の `shellCommand` (シェルごとの起動の引数)
- `internal/proc/capture.go:9-25` の `WrapCapture` (5 種類のシェル)
- `internal/proc/proc.go:48-62` の `IsPowerShell`、`:237-242` の `DefaultShell`
- `internal/tools/exec.go:94` の説明、`cmd/remote-hands/main.go:151`、`:154` のフラグの説明、`internal/policy/policy.go:376` のエラー文

`config` から `proc` への依存を加えても、循環はしません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `proc` に、OS ごとのシェルの表を 1 つ持つ (名前と系統: POSIX、cmd、PowerShell)。起動の引数、`WrapCapture`、`IsPowerShell`、`DefaultShell`、検証、エラー文をこの表から作り、`Shells()` と `CheckShell()` を公開する。`--windows-shell` は Windows の表で検証する
- [ ] B: 一覧とエラー文を返す `Shells()` だけを公開し、起動の引数などは現在の `switch` のまま残す
- [ ] C: シェルを表す型 (`proc.Shell`) を作り、起動の仕様の型も変える
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`proc` に OS ごとのシェルの表を 1 つ持ち、起動の引数、`WrapCapture`、`IsPowerShell`、`DefaultShell`、検証、エラー文をこの表から作る。`Shells()` と `CheckShell()` を公開し、`--windows-shell` は Windows の表で検証する。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ仕組みを 1 か所で持つ、を優先しました。  
理由: A では、シェルを追加するときの変更が表の 1 行になります。B は、一覧と起動の `switch` が別々に残り、ずれる余地があります。C は、表で足りる情報を型に分けるため、変更の範囲が広がるだけで、得られる構成は A と同じです。

**Related**

[Q-030](#q-030-bl-061-説明文のシェルの一覧)

### Q-030 BL-061 説明文のシェルの一覧

**Status**

解決済み

**Question**

引数とフラグの説明文に書かれたシェルの一覧を、表から作りますか。

**Context**

シェルの一覧は、`env_init` と `exec_run` の引数の説明 (MCP のツールの入力スキーマ)、`--init-shell` と `--windows-shell` のフラグの説明、ポリシーのエラー文にも、固定の文として書かれています。入力スキーマの説明は、ツールの登録時に組み立てることができます。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 説明文とエラー文の一覧も、[Q-029](#q-029-bl-061-対応するシェルの一覧の持ち方) の表から、登録時や起動時に組み立てる
- [ ] B: 説明文は固定の文のまま残し、表との一致をテストで確かめる
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。説明文とエラー文のシェルの一覧も [Q-029](#q-029-bl-061-対応するシェルの一覧の持ち方) の表から組み立てる。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ情報を 1 か所で持つ、を優先しました。  
理由: A では、シェルを追加すると説明文も自動で変わります。B は、同じ一覧が複数の場所に残り、テストでずれを見つける形になります。

**Related**

[Q-029](#q-029-bl-061-対応するシェルの一覧の持ち方)

### Q-031 BL-061 子プロセスの起動の規約の範囲

**Status**

解決済み

**Question**

子プロセスを `internal/proc` の関数を通して起動する規約を、どの範囲に適用しますか。

**Context**

開発ガイドの設計上の約束 (`docs/ja/development.md:112`) は、子プロセスの起動に `proc.Command` または `proc.Run` を使うことを求めています。`internal/proc` の外で `exec.Command` を直接使う箇所は、次のとおりです。

- 接続先側: `internal/tools/processes_other.go:18` (macOS の `proc_list` の `ps`。キャンセル、環境変数の除外、プロセス グループがない)、`internal/remotedns/osconfig_windows.go:317` (PowerShell)
- 手元側: `internal/bridge/bridge.go:135` (`ssh` などの起動)、`internal/session/cmd.go:180`、`internal/sshpass/askpass.go:226`、`internal/sshpass/env.go:63`、`internal/sshpass/exec_windows.go:18`

`proc.Command` は、プロセス グループを分け、環境変数を除外し、出力に上限を設けます。手元側の起動の一部は、端末を子プロセスに引き継ぐため (`ssh` のパスワードの入力など)、プロセス グループを分けると動作が変わるおそれがあります (確認していません)。`proc.Run` は出力を上限で切り詰めるため、`ps` の出力の解析には、`proc.Command` に ctx を渡して使います。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 接続先側と手元側の両方に適用する。手元側には、端末を引き継ぐ起動のための関数を `proc` に加え、手元側の 5 か所もそれを通す。規約の文面に、2 つの関数の使い分けを書く
- [ ] B: 接続先側の 2 か所だけに適用し、規約の文面を「接続先で起動する子プロセス」に限る
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。子プロセスの起動の規約を接続先側と手元側の両方に適用し、端末を引き継ぐ起動の関数を `proc` に加えて手元側の 5 か所も通す。規約の文面に 2 つの関数の使い分けを書く。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 特例や重複した経路を作らない、を優先しました。  
理由: A では、子プロセスの起動の経路が `proc` の 1 か所になり、規約に例外がありません。B は、規約の範囲を狭めて、手元側の 5 か所を例外として残します。手元側で端末の引き継ぎが動作を変えないことは、実装時に手元の Windows と CI で確かめます。

**Related**

[Q-029](#q-029-bl-061-対応するシェルの一覧の持ち方)

### Q-032 BL-081 Windows のプロセスの終了方法の記述

**Status**

解決済み

**Question**

Windows のプロセスの終了方法の記述を、どの範囲で直しますか。

**Context**

文書は Windows のプロセス ツリーの終了を `taskkill /T /F` としていますが、コードは `TerminateProcess` を直接呼び、子孫を Toolhelp のスナップショットから探して終了させます (`internal/proc/proc_windows.go:88-130`。`taskkill` を使わない理由は、WMI に依存し、標準ユーザーのネットワーク ログオンでは使えないためで、`:90-94` のコメントにあります)。`taskkill` のままの記述は、`docs/ja/reference.md:1445` (`proc_kill` の `tree`)、`:1845` (終了のさせ方の表)、`docs/ja/development.md:80` (ソース構成) と、英語版の同じ箇所です。また、`docs/ja/user-guide.md:524` と `internal/tools/help/windows.md:11` は、子孫を終了させる手段として、ジョブと時間切れだけを挙げ、`proc_kill` の `tree` を挙げていません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) `taskkill` の 3 か所 (日本語版と英語版) を実装どおりに直し、`user-guide.md` と `help/windows.md` に `proc_kill` の `tree` を加える
- [ ] B: `taskkill` の 3 か所だけを直す
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`taskkill` の 3 か所 (日本語版と英語版) を実装どおりに直し、`user-guide.md` と `help/windows.md` に `proc_kill` の `tree` を加える。

**Recommendation**

推奨: A  
優先した基準: 文書が現在の仕様を正しく示すこと (`AGENTS.md` の文書規約) を優先しました。  
理由: `user-guide.md` と `help/windows.md` の記述は誤りではありませんが、子孫を終了させる手段の一覧として不足しています。同じ事柄を扱う箇所をまとめて直すと、記述がそろいます。

### Q-033 BL-082 操作ログの記録の種別の表

**Status**

解決済み

**Question**

リファレンスの操作ログの記録の表を、どう直しますか。

**Context**

表 (`docs/ja/reference.md:1897-1905`) は、`server_start`、`tool_call`、`server_stop`、`session_env_init`、`session_env_clear` の 5 種別だけを載せ、冒頭の文 (`:1874`) は、ログをツールの呼び出しだけのものとしています。接続先は、ほかに `proxy_connect`、`proxy_auth_failed` (`internal/clientproxy/target.go:243`、`:77`)、`forward_connect`、`forward_listen`、`forward_unlisten` (`internal/forward/target.go:91`、`:121-134`、`:196`) を書きます。また、表は `session_env_init` と `session_env_clear` の内容を説明文で書いており、実際のキー名 (`result`、`added`、`changed`、`removed`、`variables`) を示していません。[Q-018](#q-018-bl-058-名前解決の上限での拒否の記録) で A を選ぶ場合、名前解決の `limit` の記録も加わります。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 5 種別を表に加え、各種別のキー名を書く。冒頭の文を「ツールの呼び出しと、プロキシとポート転送の通信」に直す。この案件の変更で種別やキーが変わる場合は、その変更の PR で表も直す
- [ ] B: 5 種別を表に加えるだけにし、既存の行の書き方は変えない
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。操作ログの 5 種別とキー名を表に加え、冒頭の文を直す。[Q-015](#q-015-bl-058-1-つの接続のイベントの数) などで種別やキーが変わる場合は、その変更の PR で表も直す。

**Recommendation**

推奨: A  
優先した基準: 文書が現在の仕様を正しく示すことを優先しました。  
理由: 操作ログを集計する利用者が必要とするのは、種別ごとのキー名です。既存の行も同じ形にすると、表が 1 つの書き方にそろいます。

### Q-034 BL-083 session の状態の JSON のフィールドの説明の置き場所

**Status**

解決済み

**Question**

`session status`、`session list`、`session start --detach` が出力する JSON のフィールドの説明を、どこに置きますか。

**Context**

コードのフィールドは、`name`、`state` (`connecting`、`ready`)、`pid`、`started` (UTC の RFC 3339)、`mode` (`foreground`、`detached`)、`confirm` (`terminal`、`refuse`)、`version`、`remote_version` (`ready` の後だけ)、`command`、`socket`、`clients`、`idle_timeout` (Go の時間の文字列。省略あり) です (`internal/session/session.go:48-61`)。文書は、`docs/ja/reference.md:1744-1745` と `docs/ja/cli-without-mcp.md:58`、`:165-166` で「JSON で出力」とだけ書いています。`remote-hands-cli` の `SKILL.md:30` も、出力の形を書いていません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) リファレンスの `session` の節にフィールドの表を置き、`cli-without-mcp.md` からはその表へリンクする。`SKILL.md` には、エージェントが使う `state` と `name` だけを書く
- [ ] B: A に加え、`SKILL.md` にもフィールドの表を載せる
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。リファレンスの `session` の節にフィールドの表を置き、`cli-without-mcp.md` はそこへリンクし、`SKILL.md` には `state` と `name` だけを書く。

**Recommendation**

推奨: A  
優先した基準: LADR-006 の (1) 同じ情報を 1 か所で持つ、を優先しました。  
理由: 表を 1 か所に置くと、フィールドを変えるときの修正が 1 か所で済みます。`SKILL.md` は、エージェントが状態を判断するのに要る 2 つだけで足ります。

### Q-035 BL-084 help の一覧とツール グループの説明

**Status**

解決済み

**Question**

`help` の概要のツールの一覧と、実際に登録されるツールの一致を、どう保ちますか。

**Context**

`internal/tools/help/overview.md:13-40` の「Tools at a glance」は、bridge のツールのうち `transfer_push` と `transfer_pull` だけを載せ、`proxy_status`、`proxy_rules_update`、`forward_status`、`forward_open`、`forward_close` を載せていません。この 5 つは、bridge の指定によって公開されます (`internal/bridge/proxy.go:15-20`、`forward.go:33-44`)。また、`internal/tools/tools.go:63` の `exec` グループの説明は、`env_init` と `env_clear` を含みません (リファレンスの表には含まれています)。一覧と登録の一致を確かめるテストはありません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 5 つのツールと公開の条件を一覧に加え、`exec` グループの説明に `env_init` と `env_clear` を加える。一覧に、登録されうるすべてのツールが載っていることを確かめるテストを加える
- [ ] B: 一覧と説明を直すだけにし、テストは加えない
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。help の一覧に 5 つのツールと公開の条件を加え、`exec` グループの説明に `env_init` と `env_clear` を加える。登録されうるすべてのツールが一覧に載っていることを確かめるテストを加える。

**Recommendation**

推奨: A  
優先した基準: LADR-002 の、回帰テストで確かめる方法を優先しました。  
理由: この案件の BL-060 と BL-059 でツールの引数や名前が変わるため、一覧のずれが再び起きやすくなります。テストがあると、ツールを追加したときの記載漏れを CI で検出できます。

### Q-036 BL-085 文書の版の例の値

**Status**

解決済み

**Question**

開発ガイドと `README.md` の版の例を、どの値にそろえますか。

**Context**

版の例が 2 つの体系で混在しています。`docs/ja/development.md:36` の `VERSION=1.0.0`、`:191` の `v1.0.0`、`:211` の `VERSION=v1.0.0` と、`:199` と `README.md:172`、`:373` の `v20261031.1.0` です。実際のタグは 14 個で、形式は `vYYYYMMDD.N.N`、最新は `v20261202.0.0` です。`v20261031.1.0` というタグは存在しません。開発ガイドは、タグの付け方の規則を書いていません。

BL-085 のほかの 4 点は判断が要らないため、対策元の恒久対応案のとおりに直します。ソース構成に `remote-hands-cli` のスキルを加え、エントリー ポイントの行に先行判定とサブコマンドの振り分けを書きます (BL-056 の変更後の構成に合わせます)。`reference.md:57` の条件を「`--mcp`、`--version`、サブコマンドのいずれも指定しない場合」にします。`:134` に `additive()` を加えます。CI の節に `workflow_dispatch` と、ubuntu の `go test -race` を加えます。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 例はすべて実在するタグの形式 (`v20261202.0.0`) にし、開発ガイドのリリースの節に、タグの形式 `vYYYYMMDD.N.N` を書く
- [ ] B: 例はすべて形式を表す書き方 (`vYYYYMMDD.N.N`) にし、具体的な値を書かない
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。版の例をすべて実在するタグの形式 (`v20261202.0.0`) にし、開発ガイドのリリースの節にタグの形式 `vYYYYMMDD.N.N` を書く。

**Recommendation**

推奨: A  
優先した基準: 文書が現在の仕様を示すことと、例を実行できることを優先しました。  
理由: コマンドの例は、実在する値のほうがそのまま試せます。形式の規則は、例とは別に 1 か所に書くと、例の値が古くなっても規則は正しいままです。`AGENTS.md` は、例の値を文書に残すことを認めています。

### Q-037 BL-086 code-server の容量の値の食い違い

**Status**

解決済み

**Question**

code-server 本体の Windows の容量の、文書 (611[MiB]) と `version.env` (632[MiB]) の食い違いを、どう直しますか。

**Context**

`docs/ja/code-server.md` の「必要なディスク容量」は、Windows の code-server 本体を 611[MiB] とし、Windows の値は「ファイル サイズの合計」と書いています (`:227`、`:232`)。`.agents/skills/remote-hands-code-server/version.env:12-13` のコメントは、展開したリリースを、Windows で 632[MiB]、Linux で 683[MiB] としていますが、測り方 (ファイル サイズの合計か、ディスク上の使用量か) を書いていません。`install` が確かめる空き容量 (`CODE_SERVER_INSTALL_MIB=768`) は、どちらの値も上回ります。この開発機は Windows で、リリースの配布アーカイブを取得して展開すれば、両方の測り方で測れます。

BL-086 のほかの点は判断が要らないため、対策元の恒久対応案のとおりに直します。`svc_list` の `services`、`net_list_interfaces` の `interfaces`、`reg_delete` の `deleted`、`sys_get_info` の `session_env` のキー名を、リファレンスに書きます。

**Answer**

選択方式: 単一選択

- [ ] A: (推奨) この開発機で 4.144.0 の Windows の配布アーカイブを展開し、ファイル サイズの合計とディスク上の使用量を測る。文書と `version.env` の両方に、測り方を添えて同じ値を書く
- [ ] B: 再測定せず、`version.env` のコメントを文書の値 (611[MiB]、ファイル サイズの合計) に合わせる
- [x] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足: 第三者管理のバージョン依存パッケージの完全に正確な容量記述は不要であり、概算値として100MiBで切り上げて記載する。

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

C (その他) と補足を確認した。補足は、第三者が管理し版に依存するパッケージの容量は正確な値を要さず、100[MiB] 単位で切り上げた概算値で書くという方針である。再測定はしない。適用の範囲と値は次のとおりとし、最終仕様で示す。code-server の容量を書く箇所 (`docs/ja/code-server.md` と `docs/en/code-server.md` の「必要なディスク容量」と「転送サイズと所要時間の目安」、`version.env` のコメント、`remote-hands-code-server` の `SKILL.md`) を概算値にする。表は、キット 約 300[MiB]、code-server 本体と拡張機能とユーザー データ 約 700[MiB]、合計 約 1,000[MiB] (Linux と Windows で同じ値) とする。測定の環境と、ファイル サイズの合計か使用量かの区別の記述は、概算値には不要なため削除する。`install` が確かめる空き容量 (`CODE_SERVER_INSTALL_MIB=768`) は判定の値で、容量の記述ではないため変えない。BL-086 のほかの点 (リファレンスへのキー名の追記) は対策元の恒久対応案のとおりに直す。

**Recommendation**

推奨: A  
優先した基準: 文書に測定値を書く場合は、環境と方法を添えること (`AGENTS.md` の文書規約) を優先しました。  
理由: 632[MiB] の測り方が分からないため、どちらが正しいかを記述だけでは判断できません。B は、`version.env` の値が別の測り方による正しい値だった場合に、正しい値を消すおそれがあります。

### Q-038 BL-087 英語版の状態の語の書き方

**Status**

解決済み

**Question**

英語版の文書で、検証の状態の語 (Verified、Unverified) を、どう書きますか。

**Context**

`AGENTS.md` は、状態を「検証済 / 未検証 (Verified / Unverified)」と書くよう定めています。英語版では、括弧の中で `(verified)` (`docs/en/client-proxy.md:51`) と `(Verified)` (`:79`、`code-server.md:104`、`user-guide.md:214`、`:554`) が混在し、文の中でも「are Unverified」(`user-guide.md:214`、`:554`) と、小文字の「unverified」(13 か所) が混在しています。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 表のセルと括弧の中の状態の表示は `Verified`、`Unverified` と大文字で始め、文の中の形容詞は小文字 (`is unverified`) にする
- [ ] B: どこでも `Verified`、`Unverified` と大文字で始める
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。英語版の表のセルと括弧の中の状態の表示は `Verified`、`Unverified` と大文字で始め、文の中の形容詞は小文字にする。

**Recommendation**

推奨: A  
優先した基準: 英語の通常の書き方との一致を優先しました。  
理由: 状態の表示 (ラベル) は語として大文字で始め、文の中では通常の形容詞として小文字にするのが、英語の文書で一般的です。文の中の 13 か所はすでに小文字で、A では大文字の 2 か所と括弧の小文字の 1 か所を直すだけです。

**Related**

[Q-039](#q-039-bl-087-片方の言語にだけある内容の扱い)

### Q-039 BL-087 片方の言語にだけある内容の扱い

**Status**

解決済み

**Question**

日本語版と英語版の片方にだけある内容を、どちらに合わせますか。

**Context**

日本語版と英語版の 14 組の文書を照合し、片方にだけある内容が、次のとおり見つかりました (code span を手がかりにした照合で、言い回しだけの差は全文を突き合わせていません)。

- 英語版にだけある内容: `env_init` の案内の文 (`docs/en/reference.md:531`)、`container.md` の細部 (`:22-23`、`:45`、`:59` の `docker restart`、`:87`、`:96`)、`user-guide.md:161` の `/tmp/remote-hands-<uid>`、`reference.md:396` の変換の条件と `stderr_encoding`
- 日本語版にだけある内容: `vscode-remote-ssh.md:107-108` の文、`user-guide.md:159` の `%TEMP%` の例、`docs/README.md:48` (英語版の `:22` にある「クライアント経由プロキシによる」がない)
- 言い回しの違い: `user-guide.md:220-221` (日本語版は「操作ログを出力している場合は」、英語版は「if needed」)、`README.md:10`、`:211`、`:31`、`:232` の括弧書き、`vscode-remote-ssh.md` の箇条書きの見出しの取り違え (日本語版 `:235-237` と英語版 `:233-235`)

`AGENTS.md` は、日本語版を正本とし、英語版に同じ変更を反映するよう定めています。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 差のある箇所ごとに、内容をコードや実際の動作と照合し、正しい内容を日本語版に書いてから英語版に反映する。誤っている内容は、どちらの版からも削除する
- [ ] B: 日本語版を正本として、英語版を日本語版に合わせる (英語版にだけある内容は削除する)
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。片方の言語にだけある内容は、箇所ごとにコードや実際の動作と照合し、正しい内容を日本語版に書いてから英語版に反映する。誤っている内容は両方の版から削除する。

**Recommendation**

推奨: A  
優先した基準: 文書が現在の仕様を正しく示すことを優先しました。  
理由: 英語版にだけある内容の多く (`docker restart`、`env_init` の案内、`stderr_encoding`) は、コードで確かめられる正しい内容です。B は、正しい内容を消します。A でも、日本語版を先に直す順序は `AGENTS.md` のとおりです。

**Related**

[Q-038](#q-038-bl-087-英語版の状態の語の書き方)

### Q-040 BL-088 全角の記号の言い換え

**Status**

解決済み

**Question**

`docs/ja/reference.md:1032` の「コピー＆削除」の全角の「＆」を、どう直しますか。

**Context**

切れたアンカーは、対策元の記載どおり 2 か所です (`docs/ja/remote-dns.md:23` と `docs/ja/coding-agents.md:109` の `#code-server-の拡張エージェントホストへの適用`。正しくは `#code-server-の拡張エージェント-ホストへの適用`)。これは判断が要らないため、そのまま直します。全角の記号は、日本語版と英語版の文書、両方の `README.md`、すべての `SKILL.md`、`internal/tools/help/*.md` を走査し、「＆」(U+FF06) の 1 か所だけが見つかりました。全角の括弧、コロン、空白はありません。リンクの検査を CI に加えることは、CI の機能の追加になるため、この Q の対象にしていません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 「コピーと削除」に直す
- [ ] B: 半角の「&」にして「コピー & 削除」にする
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。全角の記号を使った表記を「コピーと削除」に直す。

**Recommendation**

推奨: A  
優先した基準: 記号より語を使う、ユーザーの文章規約 (修飾や記号を減らす) を優先しました。  
理由: 日本語の文の中では、記号よりも「と」のほうが読み手に意味が明確です。リンクの検査は、この案件の残課題一覧に記録します。

### Q-041 BL-092 SKILL.md から文書への参照の形

**Status**

解決済み

**Question**

`SKILL.md` から文書を参照する形を、パスの記載のままにしますか、相対リンクにしますか。

**Context**

`SKILL.md` は、文書をリンクではなく、パスと節の題名で参照しています (例: `remote-hands-connect` の `SKILL.md:128` の「Creating a password file」)。参照先のファイルと節は、1 つを除いてすべて存在します。`remote-hands-code-server` の `SKILL.md:142` の「"Extensions" in `docs/en/code-server.md`」に一致する見出しはありません (候補は「Default settings and extensions」、「Fetching extensions」、「Installing additional extensions」)。スキルのディレクトリは、リポジトリの外に複製して使われる場合があり、その場合は相対リンクが切れます。

BL-092 のほかの 2 点は判断が要らないため、対策元の恒久対応案のとおりに直します。`remote-hands-vscode-remote-ssh` の `SKILL.md:107` を、文書の記載 (検証済) に合わせます。`remote-hands-cli` の `SKILL.md:114-120` の、`env_init` の注意の段落を、JSON の例の後ろへ移します。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) パスと節の題名の記載のままにし、一致しない 1 か所を正しい節の題名に直す
- [ ] B: すべて相対リンクに変える
- [ ] C: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:05:47 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。`SKILL.md` から文書への参照はパスと節の題名の形のままにし、一致しない 1 か所を正しい節の題名に直す。

**Recommendation**

推奨: A  
優先した基準: スキルを複製して使う場合にも参照が意味を保つことを優先しました。  
理由: パスと題名の記載は、スキルがリポジトリの外にあっても、どの文書のどの節かが分かります。相対リンクは、複製した場所では切れます。

### Q-042 BL-056 セッションがない場合と割り込みの終了コードの値

**Status**

解決済み

**Question**

[Q-004](#q-004-bl-056-cli-の終了コードの体系) の補足 (0 以外の終了コードは 1〜125 に限り、Windows の `abort()` が使う 3 を避ける) に合わせて、セッションがない・接続が切れた場合と、割り込みの終了コードを、どの値にしますか。

**Context**

Q-004 では、0 成功、1 実行時の失敗、2 使い方の誤りが確定しました。現在の `call` と `tools` は、セッションがない・接続が切れた場合を 3、割り込み (Ctrl+C を受けて接続先の呼び出しを取り消した場合) を 130 にしています (`internal/cli/cli.go:23-30`、`docs/ja/reference.md:1747`)。130 は、POSIX のシェルが SIGINT で終わったプロセスに付ける値 (128 + 2) と同じで、補足の範囲 (1〜125) の外です。

値を分けておくと、エージェントや呼び出し元のスクリプトは、終了コードだけで「セッションを起動し直す」「利用者が止めた」「ツールが失敗した」を区別できます。決めた体系は、開発ガイドの設計上の約束に書いておくと、新しいサブコマンドを加えるときに同じ値を使えます。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) セッションがない・接続が切れた場合を 4、割り込みを 5 にする。終了コードの体系 (0、1、2、4、5 の意味と、1〜125 に限り 3 を使わない規則) を、開発ガイドの設計上の約束に書く
- [ ] B: セッションがない・接続が切れた場合を 4 にし、割り込みは 1 (実行時の失敗) に含める。規則は A と同じく開発ガイドに書く
- [ ] C: セッションがない・接続が切れた場合を 4 にし、割り込みは 130 のまま (シェルの慣例に合わせる例外) にする
- [ ] D: その他
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (Git ユーザー名、検討用 Markdown 上のチェック)
回答日時: 2026-12-05 08:16:54 JST (ファイルの保存時点)

**Assessment**

A の選択を確認した。補足の記載はない。セッションがない・接続が切れた場合を 4、割り込みを 5 にする。終了コードの体系 (0 成功、1 実行時の失敗、2 使い方の誤り、4 セッションがない・接続が切れた、5 割り込み) と、0 以外の値を 1〜125 に限り 3 を使わない規則を、開発ガイドの設計上の約束に書く。[Q-004](#q-004-bl-056-cli-の終了コードの体系) の補足の規則と一致し、Q-004 もこの回答で解決済みとする。

**Recommendation**

推奨: A  
優先した基準: Q-004 の補足の規則 (1〜125、3 を使わない) と、LADR-006 の (1) 特例を作らない、を優先しました。  
理由: A は、現在区別している 3 つの場合 (失敗、セッションなし、割り込み) を、規則の範囲の中で区別したまま残します。B は、割り込みと失敗を終了コードで区別できなくなります。C は、規則に例外を 1 つ作ります。4 と 5 は、ほかの値と同じく、このプログラムが自分で決める値で、OS や Go の実行時が使う値 (Windows の `abort()` の 3) とは重なりません。

**Related**

[Q-004](#q-004-bl-056-cli-の終了コードの体系)、[Q-005](#q-005-bl-056-ヘルプの出力先と終了コード)

### Q-043 BL-056 シグナルで停止したサーバーと中継の終了コード

**Status**

解決済み

**Question**

`--mcp` のサーバー、`bridge`、前面の `session start` が SIGINT・SIGTERM で止まったときの終了コードを、どうしますか。

**Context**

Q-042 では、割り込み (5) を「Ctrl+C を受けて接続先の呼び出しを取り消した場合」と定義しました。サーバーと中継は、MCP クライアントやエージェントが SIGTERM などで止めるのが通常の終わり方で、変更前も終了コード 0 でした。BL-056 の実装中に、設計の「すべてのサブコマンドで 5 割り込み」をこの場合に当てはめるかが決まっていないことが分かりました。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 0 のまま (通常の終わり方として扱う)
- [ ] B: 5 にする (シグナルでの停止も割り込みとして扱う)
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (エージェントの選択式の質問への回答)
回答日時: 2026-12-05 12:44:11 JST (回答の受領時点)

**Assessment**

A の選択を確認した。シグナルでの停止を通常の終わり方として 0 にする。PR #96 の実装と `reference.md` の「ヘルプと終了コード」の表は、この形で書いた。

**Recommendation**

推奨: A  
理由: B では、エージェントがサーバーを止めるたびに 0 以外になり、失敗と区別できなくなります。

**Related**

[Q-004](#q-004-bl-056-cli-の終了コードの体系)、[Q-042](#q-042-bl-056-セッションがない場合と割り込みの終了コードの値)
### Q-044 BL-056 ssh・scp のラッパー自身の失敗の終了コード

**Status**

解決済み

**Question**

`remote-hands ssh`・`remote-hands scp` のラッパー自身の失敗 (`ssh` が見つからない、入れ子が深すぎるなど) の終了コード 255 を、1〜125 の規則に合わせますか。

**Context**

255 は `ssh` 自身の失敗と同じ値で、VS Code などは 255 を `ssh` の接続の失敗として扱います。Q-004 の補足の規則 (0 以外は 1〜125) とは合いません。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) 255 のまま (ssh の慣例に合わせる例外とし、文書に書く)
- [ ] B: 1 に変える (ssh 自身の終了コードはそのまま返す)
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (エージェントの選択式の質問への回答)
回答日時: 2026-12-05 12:44:11 JST (回答の受領時点)

**Assessment**

A の選択を確認した。ラッパー自身の失敗は 255 のままとし、`reference.md` と開発ガイドに、終了コードの体系の唯一の例外として書く。

**Recommendation**

推奨: A  
理由: ラッパーは ssh・scp の代わりとして呼ばれるため、呼び出し元は ssh の終了コードの慣例で判断します。

**Related**

[Q-004](#q-004-bl-056-cli-の終了コードの体系)、[Q-042](#q-042-bl-056-セッションがない場合と割り込みの終了コードの値)
### Q-045 BL-056 connect の -h

**Status**

解決済み

**Question**

`remote-hands connect` の `-h` を、ヘルプの要求にしますか。

**Context**

`connect.c` の `-h` は「プロキシを環境変数 `HTTP_PROXY` から取る」意味です。変更前の `remote-hands connect` は、未対応のオプションとして誤りにしていました。ほかのサブコマンドでは `-h` はヘルプです。

**Answer**

選択方式: 単一選択

- [ ] A: (推奨) 誤りのまま (connect.c と同じ引数を書いた ProxyCommand が、黙ってヘルプを出して成功することを避ける)
- [x] B: ヘルプにする
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (エージェントの選択式の質問への回答)
回答日時: 2026-12-05 12:44:11 JST (回答の受領時点)

**Assessment**

B の選択を確認した。`connect -h` はヘルプを標準出力に出して 0 で終わる。`ssh-proxy.md` と `reference.md` に、`connect.c` の `-h` の意味ではないことを書く。

**Recommendation**

推奨: A  
理由: connect.c の -h を書いた設定の誤りに気付きやすくするためでした。ユーザーは、サブコマンドの間でヘルプの指定をそろえることを選びました。

**Related**

[Q-004](#q-004-bl-056-cli-の終了コードの体系)、[Q-042](#q-042-bl-056-セッションがない場合と割り込みの終了コードの値)

### Q-046 BL-116 race の実行で続けて失敗する公平性のテスト

**Status**

解決済み

**Question**

BL-085 の PR #101 で、ubuntu の race の実行の `TestMCPAndDataShareTheLink` が 3 回続けて失敗しました。どう進めますか。

**Context**

テストは、大きな MCP のメッセージを送り続ける間に、ストリームのデータが書き込み全体のどれだけを占めるかを確かめます。race の実行でのしきい値は 1/20 で、実測は 1/22〜1/31 でした。PR #101 は文書だけの変更です。BL-116 は範囲外の残課題で、既知の不安定なテストとして再実行してきました。

**Answer**

選択方式: 単一選択

- [x] A: (推奨) テストを直す PR を先に出す (race の実行では比率を検査せず、データが流れることだけを確かめる)
- [ ] B: もう一度再実行する
- [ ] C: ここで止める
- [ ] X: 意図不明 (詳細な質問内容に再生成すること)

その他の回答 / 補足:

回答者: Tetsuo Honda (エージェントの選択式の質問への回答)
回答日時: 2026-12-05 (回答の受領時点)

**Assessment**

A を確認した。BL-116 を範囲に加え、`fair_test.go` で race の実行のしきい値をフロー制御の 1 ウィンドウ (64[KiB]) を超える量にする。公平性の比率の検査は race なしの実行 (1/5) に残す。

**Recommendation**

推奨: A  
理由: 再実行を続けても同じ判断を繰り返すだけで、race の実行の速度の揺れは比率の検査に向かないためです。

**Related**

[Q-045](#q-045-bl-056-connect-の--h)