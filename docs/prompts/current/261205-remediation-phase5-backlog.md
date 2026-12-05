<!--
生成元: agree-before-implement スキル
文書種別: 残課題一覧 (backlog)
最終更新日時: 2026-12-05 23:16:41 JST
最終更新エージェント: claude code / セッション ID: session_01KJc53TghejTcdM2Hgr8NEL
稼働 OS: Windows
上流文書: 261205-remediation-phase5-overview.md (全体管理文書)、261205-remediation-phase5-discussion.md (検討用 Markdown)、261205-remediation-phase5-lightadr.md (簡易 ADR)、../past/261204-remediation-phase4-backlog.md (対策元の残課題一覧)。いずれも削除されている場合があります。
下流文書: この残課題一覧を対策する継続作業が開始された場合は、その全体管理文書・検討用 Markdown・最終仕様・残課題一覧のパスを追記します。未作成の場合や、削除されている場合があります。
再開手順: このファイルを開いたエージェントは、作業の前に agree-before-implement スキルを読み込んでください。この残課題一覧は、../past/261204-remediation-phase4-backlog.md の未対処の 43 件と、261205-remediation-phase5 の作業中に判明した 6 件 (BL-113〜BL-118) を、まとめたものです。このファイルの残課題を参照して新たな成果物の作成または更新を始めるときは、元案件の再開とは別の作業として扱います。その開始には agree-before-implement を原則として使い、新しい全体管理文書と検討用 Markdown から開始してください。継続作業によってこのファイルの残課題を対策する場合は、このファイルや各項目の記載を削除することなく、継続作業の開始時から各段階において、このファイルのメタ情報、各項目の状態、および経緯と対処を随時更新してください。各課題の「確認方法」が「推定」または「読解 (未実行)」の項目は、対策の前に再現を確かめてください。転記した項目の行番号は転記元の時点のもので、ずれている場合があります。
-->

# 261205 残課題対策 第 5 期 残課題一覧

ファイル名: `261205-remediation-phase5-backlog.md`

## 案件の識別

案件名: `261205-remediation-phase5`
作成日: `2026-12-05`
整理状態: 整理済み

この文書は、案件 `261205-remediation-phase5` で対策しなかった残課題の一覧です。次の 2 つから成ります。

- [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の 59 件のうち、この案件で対策した 16 件 (BL-055、BL-056、BL-057、BL-058、BL-059、BL-060、BL-061、BL-081、BL-082、BL-083、BL-084、BL-085、BL-086、BL-087、BL-088、BL-092) を除く 43 件。課題 ID は、転記元の一覧のものを維持します。各項目の本文は、転記元からそのまま転記し、「継続作業での経緯と対処」だけを書き換えました。行番号などの参照は、転記元の時点のものです。この案件の変更で、一部の行番号、名前 (オプション名、引数名など) や記述は変わっています。
- この案件の作業中に判明した 6 件 (BL-113〜BL-118)。このうち BL-116 は、ユーザーの判断 (Q-046、LADR-023) により、この案件で対策しました。

対策した 16 件の最終状態と対処は、転記元の一覧の各項目の「継続作業での経緯と対処」にあります。

### この案件で容認した限界

次の事項は、対策せずに文書へ明記した限界、または合意した互換性のない変更です。課題ではありません。

- オプション名、ツールの引数名、出力のフィールド名の変更には、互換のための別名を残していません。旧版の `bridge` と接続先の組み合わせでは、転送の開始時に入力スキーマで拒否します (LADR-007、LADR-011、LADR-012)。
- bridge の宛先の CIDR の規則は、インターネット向けプロキシを経由する接続では、プロキシ側の名前解決を検査できません (LADR-011)。
- `ssh`・`scp` のラッパー自身の失敗の終了コードは、`ssh` と同じ 255 で、CLI の終了コードの体系 (1〜125) の例外です (Q-044、LADR-008)。

## 残課題一覧

区分の欄には、スキルの区分に続けて課題の種別を記載しています。「次フェーズから転記」は、転記元の一覧から転記した項目で、未対策です。

| 課題 ID | 題名 | 区分 | 優先度 / 影響度 | 状態 |
| --- | --- | --- | --- | --- |
| BL-039 | ジョブの終了理由が分からない | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-045 | 転送の再開と更新時刻による比較 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-046 | 読み取り後に変更されたファイルの上書き防止 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-047 | ファイルと検索の小機能 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-048 | ネットワーク ツールの TLS 引数の統一と接続先の指定 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-049 | 転送とプロキシの接続別の情報 | 作業中摘出 / 機能追加 | 低 | 次フェーズから転記 |
| BL-050 | remote-dns の診断手段 | 作業中摘出 / 機能追加 | 低 | 次フェーズから転記 |
| BL-051 | 名前解決アダプターの接続先リゾルバーへのフォールバック | 作業中摘出 / 機能追加 | 低 | 次フェーズから転記 |
| BL-052 | 経路プロキシの 407 で提示された認証方式を示す | 作業中摘出 / 機能追加 | 低 | 次フェーズから転記 |
| BL-053 | 終了したセッションの理由を CLI から確認する | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-054 | bridge と接続先の版ずれの検出と互換性の記述 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-062 | 危険度の高い処理の回帰テスト不足 | 作業中摘出 / テスト | 中 | 次フェーズから転記 |
| BL-066 | VS Code スキルが既存の VS Code Server を巻き込む | 作業中摘出 / 安全性 | 中 | 次フェーズから転記 |
| BL-068 | code-server スキルの更新と削除の経路 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-069 | connect スキルの削除と状態確認 | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-070 | Windows クライアントの取得処理のプロキシ設定と再試行 | 作業中摘出 / 不具合 | 低 | 次フェーズから転記 |
| BL-071 | スキル間で重複したヘルパーのずれ | 作業中摘出 / 整理 | 中 | 次フェーズから転記 |
| BL-072 | 版・ポート範囲・説明の重複 | 作業中摘出 / 整理 | 中 | 次フェーズから転記 |
| BL-074 | PowerShell が既定シェルの Windows と macOS 接続先の扱い | 作業中摘出 / 機能追加 | 中 | 次フェーズから転記 |
| BL-075 | connect スキルのスクリプトの堅牢性 | 作業中摘出 / 安全性 | 中 | 次フェーズから転記 |
| BL-076 | スキルのテスト不足 | 作業中摘出 / テスト | 中 | 次フェーズから転記 |
| BL-078 | Go ツールチェーンの固定と依存更新の仕組み | 作業中摘出 / CI | 中 | 次フェーズから転記 |
| BL-079 | リリース物の検証手段と権限 | 作業中摘出 / CI | 中 | 次フェーズから転記 |
| BL-080 | Makefile の前提と .gitignore | 作業中摘出 / CI | 低 | 次フェーズから転記 |
| BL-089 | 文書規約に合わない記述 | 作業中摘出 / 文書 | 中 | 次フェーズから転記 |
| BL-090 | 検証済みの範囲と制限の節 | 作業中摘出 / 文書 | 中 | 次フェーズから転記 |
| BL-091 | リファレンスの構成と体裁 | 作業中摘出 / 文書 | 低 | 次フェーズから転記 |
| BL-093 | 改名に伴う更新手順と旧名の略称 | 作業中摘出 / 文書 | 中 | 次フェーズから転記 |
| BL-094 | リポジトリ単位の文書 | 作業中摘出 / 文書 | 中 | 次フェーズから転記 |
| BL-095 | 複数箇所で管理している記述 | 作業中摘出 / 整理 | 低 | 次フェーズから転記 |
| BL-096 | 未検証の項目の受け皿 | 作業中摘出 / 検証 | 中 | 次フェーズから転記 |
| BL-097 | 制限事項のうち未実装のもの | 作業中摘出 / 機能追加 | 低 | 次フェーズから転記 |
| BL-098 | 過去の記録に残る持ち越し先のない項目 | 過去 backlog からの転記 / 検証 | 中 | 次フェーズから転記 |
| BL-099 | session の確認で、端末の先行入力の破棄を実際の端末で確認する | 作業中摘出 / 検証 | 中 | 次フェーズから転記 |
| BL-100 | Windows の ownerdir が他の利用者の所有するフォルダーを拒否することを確認する | 作業中摘出 / 検証 | 中 | 次フェーズから転記 |
| BL-101 | OpenSSH 8.4 の実機で ssh-pass の既定の無効を確認する | 作業中摘出 / 検証 | 低 | 次フェーズから転記 |
| BL-102 | deploy.sh の Windows の分岐を検証する | 作業中摘出 / 検証 | 中 | 次フェーズから転記 |
| BL-106 | 時間に依存するテストが CI の負荷で不安定になるおそれがある | 作業中摘出 / テスト | 低 | 次フェーズから転記 |
| BL-108 | TestNegotiationRules が CI で間欠的に失敗する | 作業中摘出 / テスト | 低 | 次フェーズから転記 |
| BL-109 | sudo のコマンドの終了のうち未検証の範囲 | 作業中摘出 / 検証 | 中 | 次フェーズから転記 |
| BL-110 | svc_control の新しい操作と時間切れのうち未検証の範囲 | 作業中摘出 / 検証 | 中 | 次フェーズから転記 |
| BL-111 | MCP とデータの公平な送信を実際の遅い SSH 経路で未検証 | 作業中摘出 / 検証 | 低 | 次フェーズから転記 |
| BL-112 | remotedns のテストが手元の Windows で待ち受けに失敗することがある | 作業中摘出 / テスト | 低 | 次フェーズから転記 |
| BL-113 | ポート転送の宛先の拒否の規則がない | 作業中摘出 / 機能追加 | 低 | 未着手 |
| BL-114 | 出力の truncated の意味がツールによって違う | 作業中摘出 / 整理 | 低 | 未着手 |
| BL-115 | 文書のリンクの検査が CI にない | 作業中摘出 / CI | 低 | 未着手 |
| BL-116 | TestMCPAndDataShareTheLink が race の下で間欠的に失敗する | 作業中摘出 / テスト | 低 | 対応済み |
| BL-117 | プロジェクトの名前を backscratcher-mcp に変える | ユーザー要望 / 名称変更 | 未定 | 未着手 |
| BL-118 | TestWindowUpdatesAreCoalesced が race の下で間欠的に失敗する | 作業中摘出 / テスト | 低 | 未着手 |

## BL-039 ジョブの終了理由が分からない

### 概要と問題点

- **現状の事象**: ジョブの `Status` には、タイムアウトや強制終了を示すフィールドがありません (`internal/jobs/jobs.go:66-80`)。`exec_run` の `proc.Result` には、`timed_out` と `cancelled` があります。`Stop` は `j.signaled` を設定しません (`jobs.go:439-445`)。`job_stop` の既定の `kill` は `Stop` へ回り (`internal/tools/exec.go:464-465`)、他のシグナルは、名前を記録する `Signal` へ回ります (`jobs.go:430-434`)。`jobs.go:187-190` は `ExitError` を捨てるため、`error` も空です。`job_start timeout_sec=600` のビルドが時間切れで終了させられると、`running:false, exit_code:-1` (Windows は 1) になり、異常終了やメモリ不足による強制終了と区別できません。既定のシグナルで `job_stop` した後は、スキーマが「job_stop で最後に送ったシグナル」としている `signal` がありません。
- **本来あるべき姿**: ジョブの状態から、終了の理由 (時間切れ、利用者による停止、自然な終了) が分かります。

### 経緯と見送り理由

- **摘出契機**: 管理・ネットワーク・プロセスのレビュー。確認方法は読解です。`jobs.go:439-445` は再読済みです。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/jobs/jobs.go`、`internal/tools/exec.go` の `job_read`・`job_list`・`job_stop`
- **放置した場合のリスク**: エージェントが、タイムアウトを延ばすべき場面で、原因の調査に時間を使います。

### 推奨される対応策

- **恒久対応案**: ジョブに終了の理由 (`timed_out`、`stopped`) を記録し、`Status` で公開します。kill の経路で、`signaled = "kill"` を設定します。
- **参考情報**: `internal/jobs/jobs.go:66-80`、`:187-190`、`:430-445`、`internal/tools/exec.go:464-465`

## BL-045 転送の再開と更新時刻による比較

### 概要と問題点

- **現状の事象**: 転送は、最初の単位を、常に `mode: overwrite` で位置 0 から送ります (`internal/bridge/transfer.go:402-408`)。エラーが起きると、部分ファイルを削除します (`transfer.go:415-417`、`:426`)。ファイルごとに、手元の全体のハッシュを計算し (`transfer.go:314`、`:504`)、`fs_manifest` は、接続先のツリーの全体のハッシュを計算します (`transfer.go:671-673`)。マニフェストに、更新時刻はありません (`internal/wire/wire.go:19-24`)。5[GB] のファイルの 95[%] で SSH が切れると、最初からやり直しになります。bridge は切断で終了するため、孤立した部分ファイルも残ります。変更のない 10[GB] のツリーを再び同期すると、20[GB] を読みます。小さなファイルは、1 つあたり少なくとも 3 回のツール呼び出しの往復がかかります。空のディレクトリとシンボリック リンクを送らないことは、文書化された制限です。更新時刻の保持と、余分なファイルの削除もありません。
- **本来あるべき姿**: 途中で切れた転送は、続きから再開できます。変更のないファイルは、内容を読まずに省略できます。

### 経緯と見送り理由

- **摘出契機**: 多重化チャネルと bridge のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。機能追加であり、仕様の合意が必要です。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/bridge/transfer.go`、`internal/wire/wire.go`、`internal/tools/search.go` の `fs_manifest`、`fs_write` の `offset`
- **放置した場合のリスク**: 不安定な回線で、大きなファイル (code-server のアーカイブは約 225[MiB]) の転送が完了しません。同期のたびに、両端で全ファイルを読みます。

### 推奨される対応策

- **恒久対応案**: 失敗時に部分ファイルを残し、`fs_manifest` の SHA-256 が手元の先頭部分のハッシュと一致する場合に、続きから送ります (`fs_write` は、既に `offset` を受け付けます)。`ManifestEntry` に更新時刻を加えて保持し、サイズと更新時刻による簡易な比較を選べるようにします。
- **参考情報**: `internal/bridge/transfer.go:314`、`:402-426`、`:504`、`:671-673`、`internal/wire/wire.go:19-24`、[リファレンス](../../ja/reference.md) の「手元との転送 (bridge)」

## BL-046 読み取り後に変更されたファイルの上書き防止

### 概要と問題点

- **現状の事象**: `FsEditInput` (`internal/tools/edit.go:30-39`) と `FsWriteInput` (`internal/tools/files.go:410-422`) に、期待するハッシュや更新時刻の引数がありません。`FsReadOutput` (`files.go:209-221`) は、`mod_time` も `sha256` も返しません (`fs_edit` の出力には `sha256` があります。`edit.go:62`)。エージェントが `fs_read` した後に、ビルドや別のセッションがファイルを更新すると、`fs_write` の全体の書き換えは、黙って上書きします。`fs_edit` も、`old_string` が一致すれば、他の変更に気付きません。一般的なコーディング エージェントの編集と書き込みのツールは、読んだ後に変更されていれば失敗します。
- **本来あるべき姿**: 読み取りの時点から変更されたファイルへの書き込みを、呼び出し側が検出できます。

### 経緯と見送り理由

- **摘出契機**: ファイル・検索・実行ツールのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/tools/files.go`、`internal/tools/edit.go`、[リファレンス](../../ja/reference.md) の `fs_read`・`fs_write`・`fs_edit`
- **放置した場合のリスク**: 接続先で並行して動く処理や利用者の変更を、エージェントが気付かずに消します。

### 推奨される対応策

- **恒久対応案**: `fs_read` の出力に `mod_time` を加えます (全体を読んだ場合は、`sha256` も加えます)。`fs_edit` と `fs_write` に、`expect_sha256` または `expect_mod_time` を追加し、不一致なら、書き込まずにエラーにします。
- **参考情報**: `internal/tools/edit.go:30-39`、`:62`、`internal/tools/files.go:209-221`、`:410-422`

## BL-047 ファイルと検索の小機能

### 概要と問題点

- **現状の事象**: エージェントが日常的に使う、次の小機能がありません。1 つ目は、末尾の読み取りです。`fs_read` の `f.ReadAt(buf, start)` は、負の `offset` をエラーにします (`internal/tools/files.go:359`)。`job_read` は、末尾の読み取りに対応しています (`internal/tools/exec.go:369-371`)。`internal/tools/help/files.md:15` は、`fs_stat` との 2 回の呼び出しを案内しています。2 つ目は、ファイル単位の除外です。除外の glob がなく、`exclude_dirs` は、既定値を置き換えます (`internal/tools/search.go:102-103`、`internal/tools/help/search.md:9`)。`*.min.js` を除外できず、`max_matches` を消費します。`exclude_dirs:["node_modules"]` と書くと、`.git` の中も検索されます。3 つ目は、`search_find` の詳細です。返すのは `paths` だけで、種別、サイズ、更新時刻がありません (`search.go:486-490`)。4 つ目は、既存ファイルのモードの変更です。`perm` は新規作成時だけで (`files.go:417`)、既存のファイルのモードを変える手段が、`fs_*` にありません。exec グループを外した構成では、スクリプトに実行権限を付けられません。
- **本来あるべき姿**: ログの末尾の確認、不要なファイルの除外、検索結果の属性の取得、実行権限の付与が、それぞれ 1 回の呼び出しでできます。

### 経緯と見送り理由

- **摘出契機**: ファイル・検索・実行ツールのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/tools/files.go`、`internal/tools/search.go`、`internal/tools/help/files.md`、`help/search.md`
- **放置した場合のリスク**: 往復の回数とコンテキストの消費が増えます。exec グループを外した制限付きの構成の使い勝手が下がります。

### 推奨される対応策

- **恒久対応案**: `fs_read` に負の `offset` を、`search_grep` と `search_find` に除外の glob を、`search_find` に詳細の出力を、既存のファイルへの `perm` の適用 (または `fs_chmod`) を追加します。`exclude_dirs` を既定値への追加に変える場合は、互換性に注意します。BL-031 の `offset` と合わせて設計します。
- **参考情報**: `internal/tools/files.go:359`、`:417`、`internal/tools/search.go:102-103`、`:486-490`、`internal/tools/exec.go:369-371`

## BL-048 ネットワーク ツールの TLS 引数の統一と接続先の指定

### 概要と問題点

- **現状の事象**: TLS の指定が、3 つのネットワーク ツールで異なります。`clientTLS` (`ca_cert`、クライアント証明書) を使うのは、`net_request_http` だけです (`internal/tools/net_tls.go:27-54`)。`handshakeTLS` が受け取るのは、`insecure` と `ServerName: host` だけです (`net_tls.go:57-58`)。`net_exchange` が公開するのは、`tls` と `insecure` だけです (`internal/tools/net_exchange.go:28-29`)。`net_check` は、常に `insecure=true` を使い (`internal/tools/net_check.go:104`)、その後、システムのルート証明書だけで検証します (`net_tls.go:90-93`)。特定のバックエンドが `www.example.com` に対して返す証明書を確かめるために `net_check targets=["10.0.0.5:443"]` を呼ぶと、SNI に「10.0.0.5」を送り、既定の証明書と検証エラーを受け取ります。プライベート CA や相互 TLS のサービスには、`net_exchange` では `insecure` なしで到達できません。`net_request_http` に、接続先を上書きする指定がないため、名前の背後の 1 台への HTTPS には、`insecure` が要ります。STARTTLS (SMTP、IMAP、PostgreSQL) と、`net_check`・`net_exchange` の UDP もありません。
- **本来あるべき姿**: 3 つのツールが、同じ TLS の引数 (`insecure`、`ca_cert`、`client_cert`、`client_key`、`server_name`) を受け付けます。接続するアドレスと、検証する名前を、別々に指定できます。

### 経緯と見送り理由

- **摘出契機**: 管理・ネットワーク・プロセスのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/tools/net_tls.go`、`net_http.go`、`net_exchange.go`、`net_check.go`
- **放置した場合のリスク**: 負荷分散の背後の個別のノードや、プライベート CA の環境の診断で、`insecure` を使うしかなく、証明書の問題を切り分けられません。

### 推奨される対応策

- **恒久対応案**: TLS の引数を、1 つの埋め込みの構造体にまとめ、1 つの関数で、3 つのツールの設定を作ります。`net_request_http` に `connect_to` を追加します。STARTTLS と UDP は、需要に応じて検討します。
- **参考情報**: `internal/tools/net_tls.go:27-58`、`:90-93`、`internal/tools/net_exchange.go:28-29`、`internal/tools/net_check.go:104`

## BL-049 転送とプロキシの接続別の情報

### 概要と問題点

- **現状の事象**: `forward_status` と `proxy_status` のイベントが持つのは、開始時の結果だけで、`Info` が持つのは、件数だけです (`internal/forward/bridge.go:22-40`、`internal/clientproxy/gateway.go:33-38`)。`Relay` は、`io.Copy` のバイト数を捨て、終了のイベントもありません (`internal/channel/relay.go:75`)。転送にはアイドルの時間制限がないため、枠が埋まったとき (BL-024)、利用者は、どの接続がアイドルか止まっているか、どれだけ開いているか、どれだけ運んだかを知る手段がありません。
- **本来あるべき姿**: 状態のツールで、開いている接続ごとの宛先、経過時間、転送量、終了の原因が分かります。

### 経緯と見送り理由

- **摘出契機**: 多重化チャネルと bridge のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。この案件の BL-058 で、状態のツールのイベントは 1 つの接続に最終結果の 1 つとなり、`connection_id` と `side` を持つようになりました。開いている接続ごとの経過時間、転送量、終了の原因は、引き続きありません。

### 影響範囲とリスク

- **影響対象**: `internal/channel/relay.go`、`internal/forward/bridge.go`、`internal/clientproxy/gateway.go`、`forward_status`、`proxy_status`
- **放置した場合のリスク**: 転送の枠の枯渇や遅延の原因を、利用者もエージェントも特定できません。

### 推奨される対応策

- **恒久対応案**: `Relay` が、方向ごとのバイト数と、終了の原因を返すようにします。終了のイベントを記録し、`Snapshot` に、開いている接続 (ID、宛先、経過時間、バイト数) を載せます。
- **参考情報**: `internal/channel/relay.go:75`、`internal/forward/bridge.go:22-40`、`internal/clientproxy/gateway.go:33-38`

## BL-050 remote-dns の診断手段

### 概要と問題点

- **現状の事象**: remote-dns は、チャネル上の機能のうち、どちらの端にも診断の手段がない、唯一の機能です。bridge 側のリゾルバーには、履歴、ログ、状態のいずれもありません (`internal/remotedns/resolver.go:20-37`)。接続先側の `internal/remotedns/target.go` は、操作ログを使いません (`internal/clientproxy/target.go:229-244` と `internal/forward/target.go:90-92` は使います)。bridge の初期化応答の案内は、DNS に触れません (`internal/bridge/bridge.go:405-423`)。接続先のプログラムが `EAI_AGAIN` を受け取っても、bridge 側のリゾルバーの時間切れ (3[s])、NXDOMAIN、ストリームの上限のどれが原因かを区別できません。唯一の手段は、接続先の標準エラーへの `REMOTE_HANDS_DNS_TRACE` です。接続先が手元のネットワークの名前を引いた記録も残りません。
- **本来あるべき姿**: 名前解決の結果と失敗の理由を、ツールと操作ログで確認できます。

### 経緯と見送り理由

- **摘出契機**: 多重化チャネルと bridge のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。この案件の BL-058 で、接続先側の同時接続数の上限による拒否を操作ログ (`remote_dns_limit`) に、bridge 側のストリームの上限による拒否を bridge の標準エラーに記録するようになりました。名前解決の結果と失敗の理由を確かめる手段は、引き続きありません。

### 影響範囲とリスク

- **影響対象**: `internal/remotedns/resolver.go`、`internal/remotedns/target.go`、`internal/bridge/bridge.go`
- **放置した場合のリスク**: 閉鎖環境での CLI 型エージェントや拡張機能の通信の不調を、切り分けられません。接続先から手元のネットワークへの名前の問い合わせを、後から確認できません。

### 推奨される対応策

- **恒久対応案**: `channel.History` と `Snapshot` を使った `dns_status` ツール (名前、アドレス族、結果) と、接続先側の操作ログのイベントを追加します。
- **参考情報**: `internal/remotedns/resolver.go:20-37`、`internal/remotedns/target.go`、[接続元を使う名前解決](../../ja/remote-dns.md)

## BL-051 名前解決アダプターの接続先リゾルバーへのフォールバック

### 概要と問題点

- **現状の事象**: `LD_PRELOAD` のアダプターは、数値のアドレス、`localhost`、`AI_NUMERICHOST` だけを、本来の `getaddrinfo` へ回します (`internal/remotedns/assets/preload.c:64-68`)。`ERR NONAME` は、`EAI_NONAME` を返します (`preload.c:76`)。`--remote-dns` を指定すると、`exec_run` と `job_start` のすべての子プロセスが、接続先の `/etc/hosts` や内部の DNS だけにある名前を引けなくなります。または、手元のネットワークにある同名のホストを、黙って受け取ります。`docs/ja/remote-dns.md:318`、`:320` に、制限として記載があります。
- **本来あるべき姿**: 手元で解決できなかった名前は、接続先のリゾルバーで解決を試みます (選択式)。

### 経緯と見送り理由

- **摘出契機**: 多重化チャネルと bridge のレビュー。確認方法は読解です。文書化された制限で、解除の候補です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/remotedns/assets/preload.c`、`--remote-dns` を指定した接続先のすべての子プロセス
- **放置した場合のリスク**: `--remote-dns` を有効にすると、接続先の内部の名前に依存するビルドやテストが失敗します。

### 推奨される対応策

- **恒久対応案**: `ERR NONAME` のときに、元の引数で `real_gai` を呼んでから失敗にします。接続先の DNS が応答しない場合に、その時間切れが加わるため、起動オプションで選べる形にします。
- **参考情報**: `internal/remotedns/assets/preload.c:64-76`、`docs/ja/remote-dns.md:317-320`

## BL-052 経路プロキシの 407 で提示された認証方式を示す

### 概要と問題点

- **現状の事象**: `remote-hands connect` は、応答のヘッダーを `debugf(2, ...)` にだけ渡し (`internal/routeproxy/routeproxy.go:335`)、407 のときは、常に「rejected the credentials of USER (407)」を出力します (`routeproxy.go:347-350`)。`docs/ja/ssh-proxy.md:207` は、原因を、誤ったユーザー名またはパスワードとしています。社内のプロキシが Negotiate や NTLM だけを提示する場合 (未対応であることは、`ssh-proxy.md:243` に記載)、利用者は「rejected the credentials」を見て、パスワードを繰り返し入力し、アカウントがロックされる可能性があります。本当の原因は、`-dd` を付けたときだけ見えます。
- **本来あるべき姿**: プロキシが Basic を提示していない場合は、提示された方式と、対応していないことを、エラーで示します。

### 経緯と見送り理由

- **摘出契機**: クライアント側 CLI のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/routeproxy/routeproxy.go`、`docs/ja/ssh-proxy.md`・`docs/en/ssh-proxy.md` のトラブルシューティングの表
- **放置した場合のリスク**: 対応していない認証方式のプロキシで、原因が分からないまま、認証の失敗を重ねます。

### 推奨される対応策

- **恒久対応案**: `readResponse` で、`Proxy-Authenticate` の方式を集めます。Basic が含まれない場合は、「proxy offers only Negotiate, NTLM; remote-hands connect supports Basic」のように報告し、トラブルシューティングの表に行を追加します。
- **参考情報**: `internal/routeproxy/routeproxy.go:335`、`:347-350`、`docs/ja/ssh-proxy.md:207`、`:243`

## BL-053 終了したセッションの理由を CLI から確認する

### 概要と問題点

- **現状の事象**: セッションが終了した後、CLI には、理由へたどる経路がありません。`NotRunningError` の文面は固定です (`internal/session/session.go:121-123`)。`State` (`session.go:48-61`) に、ログのフィールドがありません。`internal/session/cmd.go:171` は、次の開始のときに `NAME.log` を切り詰めます。`list()` (`session.go:168-176`) は、残ったソケットを黙って飛ばします。`session logs` も `session dir` もありません (`ssh-pass` には `dir` があります)。夜間に ssh が切れると、すべての `call` が、終了コード 3 と「no session ... start one with ...」になります。原因 (「remote remote-hands disconnected」や、ssh 自身のエラー) は `NAME.log` にありますが、エージェントは、OS ごとに異なるディレクトリを推測する必要があります (文書の 230 行目は、そこを見るよう案内しています)。再び開始すると、ログは消えます。
- **本来あるべき姿**: セッションが終了した理由を、CLI のコマンドで確認できます。再び開始しても、直前のログが失われません。

### 経緯と見送り理由

- **摘出契機**: クライアント側 CLI のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/session/session.go`、`internal/session/cmd.go`、`.agents/skills/remote-hands-cli/SKILL.md`、`docs/ja/cli-without-mcp.md`
- **放置した場合のリスク**: MCP を使えないエージェントが、切断の原因を把握できず、同じ失敗を繰り返します。

### 推奨される対応策

- **恒久対応案**: `session logs [--name]` (少なくとも `session dir`) を追加し、`State` にログのパスを載せます。`NAME.log` があるときは、`NotRunningError` に、ログの場所と最後の行を含めます。`session list` は、残った項目を削除するか、報告します。開始時は、直前のログを別名で残します。
- **参考情報**: `internal/session/session.go:48-61`、`:121-123`、`:168-176`、`internal/session/cmd.go:171`

## BL-054 bridge と接続先の版ずれの検出と互換性の記述

### 概要と問題点

- **現状の事象**: bridge と接続先が比べるのは、チャネルのプロトコルの版 (`const version = 1`、`internal/channel/protocol.go:16`。確認は `internal/channel/hello.go:24`) だけで、製品の版は比べません。bridge は、接続先の版を中継するだけです (`internal/bridge/bridge.go:242`、`:447-451`)。`docs/ja/port-forward.md:107` と `docs/ja/client-proxy.md:21` は、「両端の版が異なると起動時エラーになる」としており、コードより厳しい記述です。`session status` は、`version` と `remote_version` を公開していますが (`internal/session/session.go:55-56`)、文書化されていません。[運用ガイド](../../ja/operations.md) の「更新」の節 (`docs/ja/operations.md:247-253`) は、接続先のバイナリの置き換えだけを扱い、手元の bridge と、スキルの `bin/` を一緒に更新する必要があるかどうかを述べていません。`remote-hands-connect` のスキルは、bridge のバイナリを `~/.local/bin/remote-hands` へ複製することを勧めており (`SKILL.md:225`)、スキルを更新して `deploy.sh` が接続先を更新しても、複製した手元の bridge は古いままで、不一致を報告するものがありません。改名のコミット `75b5143` は、チャネルのメソッドの接頭辞を、`version` を 1 のまま変えています (`internal/channel/protocol.go:11-16`)。
- **本来あるべき姿**: bridge と接続先の版が異なる場合、利用者に分かる形で知らせます。どの組み合わせが動作するかを、文書が正確に述べます。

### 経緯と見送り理由

- **摘出契機**: 多重化チャネルと bridge のレビュー、スキルのレビュー、文書のレビュー。確認方法は読解です。`protocol.go:16` は再読済みです。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/channel/hello.go`、`internal/bridge/bridge.go`、`internal/session/session.go`、`docs/ja/port-forward.md`、`docs/ja/client-proxy.md`、`docs/ja/operations.md` と、それぞれの英語版
- **放置した場合のリスク**: 片側だけを更新した構成で、原因の分かりにくい不具合が起きます。チャネルの版を上げずに互換性のない変更を入れると、ネゴシエーションで検出されません。

### 推奨される対応策

- **恒久対応案**: bridge が、接続先の版と自身の版の違いを、初期化応答の案内か標準エラーで警告します。互換性の方針 (チャネルの版が同じなら動作する、など) を文書に書き、`port-forward.md` と `client-proxy.md` の記述を実装に合わせます。互換性のない変更では、チャネルの版を上げる規則を、開発ガイドに加えます。BL-069 の状態確認と合わせます。
- **参考情報**: `internal/channel/protocol.go:11-16`、`internal/channel/hello.go:15-62`、`internal/bridge/bridge.go:242`、`:447-451`、`internal/session/session.go:55-56`、`docs/ja/port-forward.md:107`、`docs/ja/client-proxy.md:21`、`docs/ja/operations.md:247-253`

## BL-062 危険度の高い処理の回帰テスト不足

### 概要と問題点

- **現状の事象**: 終了処理、ポリシー、フラグ、チャネル、クライアント側の権限に、テストのない処理があります。プロセスとジョブでは、`internal/jobs/jobs_test.go` にあるのは `TestInitialStdinOrder` (と PTY のテスト 1 つ) だけで、`internal/proc/exit_test.go:56` は、終了させた親の直接の子だけを確認します。フラグでは、`cmd/remote-hands/init_test.go` が、`--init-*` のフラグだけを確認します。ポリシーでは、`internal/server/features_test.go:239-294` が、許可ホストの拒否を 1 つだけテストし (拒否されたホストへのリダイレクト、`proxy` 引数、CIDR 規則はなし)、`:296-359` に、読み取り専用の `net_exchange` のケースがありません。チャネルでは、`internal/channel/channel_test.go` に、書き込み待ちがある状態での相手の `close`、制御用キューへの負荷、MCP とデータの公平性、キャンセルされた `Listen` のテストがありません。bridge では、`internal/bridge/bridge_test.go:130-283` (`TestTransfer`、`TestLocalPolicy`、`TestTransferParallel`) が、実サーバーだけを接続先に使い、悪意のあるマニフェストやリンクの起点を使いません。規則のテストに、別表記のケースがありません。クライアント側では、Windows のセッション ディレクトリの保護に、自動の確認がありません (`internal/ownerdir/ownerdir_test.go:18-20` は、Windows では検査の前に戻り、`internal/session/session_test.go:209-211` は、`TestDirPermissions` を省きます。文書は、Windows の ACL を、手動での確認だけとしています)。OpenSSH 8.4 での前置のない問い合わせ、先行入力、余った引数、接続中の停止のテストもありません。
- **本来あるべき姿**: この文書の不具合の課題のそれぞれに、再発を検出するテストがあります。

### 経緯と見送り理由

- **摘出契機**: 管理・ネットワーク・プロセス、多重化チャネルと bridge、クライアント側 CLI の各レビュー。確認方法は読解です。チャネルと bridge の不具合 (BL-001、BL-015、BL-023〜BL-026、BL-032) は、30〜80 行の短いインメモリのテストで再現できました。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/jobs`、`internal/proc`、`cmd/remote-hands`、`internal/server`、`internal/channel`、`internal/bridge`、`internal/policy`、`internal/ownerdir`、`internal/session`、`internal/sshpass` のテスト
- **放置した場合のリスク**: この領域の後戻りが、CI で検出されません。

### 推奨される対応策

- **恒久対応案**: 各課題の対策と同時に、テストを追加します。優先するのは、`parseFlags` の位置引数の拒否 (BL-007)、先頭の終了後に残るプロセスと孫プロセスに対する `StopAll` と終了 (BL-020)、許可外のホストへのリダイレクトと `proxy` 引数 (BL-005)、`exec_sudo` と `timeout_sec` (BL-021。CI には、パスワードなしの sudo があります) の 4 つです。続いて、`log_query` の grep の範囲 (BL-036)、2xx 以外の応答での `save_to` (BL-035)、チャネルと bridge の再現テスト、Windows の DACL の確認 (BL-009) を追加します。
- **参考情報**: `internal/jobs/jobs_test.go`、`internal/proc/exit_test.go:56`、`cmd/remote-hands/init_test.go`、`internal/server/features_test.go:239-359`、`internal/channel/channel_test.go`、`internal/bridge/bridge_test.go:130-283`、`internal/ownerdir/ownerdir_test.go:18-20`、`internal/session/session_test.go:209-211`、`internal/routeproxy/perm_windows_test.go`

## BL-066 VS Code スキルが既存の VS Code Server を巻き込む

### 概要と問題点

- **現状の事象**: VS Code Remote - SSH のスキルは、`~/.vscode-server` の全体と、一時ディレクトリの `code-*`・`vscode-*` を、自分のものとして扱います。`start.sh:26` は、開始のたびに `cleanup.sh` を実行します。`cleanup.sh:12-14` は、`$HOME/.vscode-server` の配下のすべてのプロセスを終了させ、`:23-24` は、利用者の `TMPDIR` の `code-*`・`vscode-*` を削除し、`:28-31` は、`rm -rf ~/.vscode-server` を行います。`place.sh:34-45` は、他のすべての `Stable-*` と `code-*` を削除します。`SKILL.md:93` と `:125` に説明はありますが、既存の `~/.vscode-server` を確認する手順はありません。利用者が、同じアカウントで通常の Remote - SSH を既に使っている場合、`start.sh` のたびに、そのセッションと端末が終了し、`--prune` は、別の VS Code クライアントのサーバーの版を削除し、`--purge` は、拡張機能とデータを削除します。別の問題として、`TMPDIR` の掃除は、`~/.vscode-server` のプロセスだけを確認するため、`XDG_RUNTIME_DIR` が未設定のとき、同梱の code-server のスキルや、デスクトップ版の VS Code のソケットを削除する可能性があります。
- **本来あるべき姿**: スキルは、自分が配置したものだけを停止・削除します。既存の利用を検出した場合は、利用者に確認します。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。終了と削除の範囲は、読解で確認しました。code-server のソケットとの衝突は、推定です。開発ガイドは、`cleanup.sh` の範囲を広げないよう注意しています (`docs/ja/development.md:314`)。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-vscode-remote-ssh/scripts/linux/` の `start.sh`、`cleanup.sh`、`place.sh`、`SKILL.md`
- **放置した場合のリスク**: 利用者の、既存の VS Code Remote の作業と、拡張機能のデータを失わせます。

### 推奨される対応策

- **恒久対応案**: `place.sh` が、所有を示す印を書きます。`SKILL.md` の手順 1 で、既存の `~/.vscode-server` や、動作中のサーバーを検出し、利用者に確認します。`--purge` と `--prune` は、スキルが配置した版に限定します。
- **参考情報**: `.agents/skills/remote-hands-vscode-remote-ssh/scripts/linux/start.sh:26`、`cleanup.sh:12-31`、`place.sh:34-45`、`SKILL.md:93`、`:125`、`docs/ja/development.md:314`

## BL-068 code-server スキルの更新と削除の経路

### 概要と問題点

- **現状の事象**: code-server のスキルに、更新と、古い版の削除の経路がありません。導入先は `code-server-${CODE_SERVER_VERSION}` (`scripts/lib/common.sh:19`) で、`install.sh:45-70` は、新しい版を古い版の隣に導入します。削除するのは、`uninstall.sh:21` だけです。`SKILL.md:78-93` は、約 225[MiB] のアーカイブを、`<kit>/packages/` から削除しません (VS Code Remote - SSH のスキルは、`SKILL.md:80` で削除し、`place.sh --prune` もあります)。`start.sh:60-66` は、`/tmp/remote-hands-code-server-<uid>` を作ることがありますが、`uninstall.sh:24-31` は、それを削除しません。`SKILL.md:144-149` は、クライアント側の `~/.config/remote-hands-code-server/<target>/config.yaml` (パスワードを含みます) と `packages/` に触れません。`version.env` を上げた後、各接続先には、古い導入 (約 683[MiB])、`-remote-dns-v1` の複製、古いアーカイブが残り、`install` は、さらに 768[MiB] の空きを要求します。
- **本来あるべき姿**: 版の更新と、不要になったファイルの削除 (接続先とクライアントの両方) の手順が、スキルにあります。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-code-server/` の `SKILL.md`、`scripts/linux/install.sh`、`uninstall.sh`、`start.sh`、`scripts/windows/` の対応するスクリプト、[code-server の導入](../../ja/code-server.md)
- **放置した場合のリスク**: 版を上げるたびに、接続先のディスクを 1[GiB] 近く使い続けます。パスワードを含む設定が、クライアントに残ります。

### 推奨される対応策

- **恒久対応案**: `SKILL.md` に「版の更新の後」の節と、`install --prune` (または、他の版の削除) を追加します。導入の後に、配布物のアーカイブを削除します。`--purge` と `SKILL.md` の削除の手順を、一時ディレクトリのソケットのフォルダーと、クライアント側の複製まで広げます。
- **参考情報**: `.agents/skills/remote-hands-code-server/scripts/lib/common.sh:19`、`scripts/linux/install.sh:45-70`、`uninstall.sh:21-31`、`start.sh:60-66`、`SKILL.md:78-93`、`:144-149`

## BL-069 connect スキルの削除と状態確認

### 概要と問題点

- **現状の事象**: `remote-hands-connect` のスキルに、削除と状態確認のスクリプトがありません。削除は文章での説明で (`SKILL.md:290-293`)、エージェントが、OS ごとに削除のコマンドを組み立てます。`remote.sh` の上で `rm`・`Remove-Item` を即興で組み立てるため、`.new` の残りと、名前解決アダプターを見落とします。`deploy.sh:37`、`:170` は、版を `bin/VERSION` から報告し、`:162` で grep する `--version` の出力からは報告しません。版ずれの検出がないこと (`SKILL.md:225` の、手元への複製の勧め) は、BL-054 に記載しています。
- **本来あるべき姿**: 削除と状態確認が、スクリプトで、漏れなく実行できます。`deploy` の結果は、接続先の実際の版を示します。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-connect/SKILL.md`、`scripts/deploy.sh`、`scripts/remote.sh`
- **放置した場合のリスク**: 接続先に、`.new` の残りやアダプターが残ります。版の食い違いに気付かないまま、利用を続けます。

### 推奨される対応策

- **恒久対応案**: `uninstall.sh ROUTE [PATH]` と、手元の bridge、`bin/VERSION`、接続先の `--version` の値を出力して違いを示す状態確認のモードを追加します。`deploy` の結果に、接続先の実際の `--version` を出力します。
- **参考情報**: `.agents/skills/remote-hands-connect/SKILL.md:225`、`:290-293`、`scripts/deploy.sh:37`、`:162`、`:170`

## BL-070 Windows クライアントの取得処理のプロキシ設定と再試行

### 概要と問題点

- **現状の事象**: Windows のクライアントの取得処理は、プロキシの設定元が異なる 2 つの HTTP の実装を使います。`.agents/skills/remote-hands-code-server/scripts/windows/download.ps1:78-81` は、Open VSX への問い合わせに `Invoke-RestMethod` を使い、`:89`、`:173` は、アーカイブ、ハッシュ、VSIX に `System32\curl.exe` を使います。`.agents/skills/remote-hands-vscode-remote-ssh/scripts/client/fetch.ps1:45`、`:50` は、`Invoke-RestMethod`・`Invoke-WebRequest` を、再試行なしで使います。`fetch.sh:43`、`:51` は、`--retry 3` を使います。`resolve_extensions.py:12-13` は、`HTTPS_PROXY` に従うとしています。プロキシを `HTTPS_PROXY` だけに設定した Windows のクライアントでは、PowerShell 5.1 のコマンドレットがそれを無視するため、すべての拡張機能が省かれ (BL-067 により、その状態が残ります)、`fetch.ps1` は失敗します。システムのプロキシだけを設定した環境では、`curl.exe` が、アーカイブを取得できません。
- **本来あるべき姿**: 1 つのスクリプトの中の取得は、同じプロキシの設定に従い、sh と PowerShell の実装が、同じ再試行を行います。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。2 つの実装を使っていることは、読解で確認しました。プロキシの動作は推定で、実行していません。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-code-server/scripts/windows/download.ps1`、`.agents/skills/remote-hands-vscode-remote-ssh/scripts/client/fetch.ps1`
- **放置した場合のリスク**: プロキシのある環境の Windows のクライアントで、取得の一部だけが失敗します。

### 推奨される対応策

- **恒久対応案**: 両方のスクリプトで、すべての要求に `curl.exe` を使い、`ConvertFrom-Json` で解析します。または、コマンドレットに、`HTTPS_PROXY` から `-Proxy` を渡します。どのプロキシの設定が使われるかを、文書に記載します。
- **参考情報**: `.agents/skills/remote-hands-code-server/scripts/windows/download.ps1:78-89`、`:173`、`.agents/skills/remote-hands-vscode-remote-ssh/scripts/client/fetch.ps1:45-50`、`fetch.sh:43`、`:51`

## BL-071 スキル間で重複したヘルパーのずれ

### 概要と問題点

- **現状の事象**: 同じ補助の処理が、3 つのスキルにあり、内容がずれています。`die` と `require_cmd` は、`remote-hands-code-server/scripts/lib/common.sh:31-41` (bash、`local` を使用) と、`remote-hands-vscode-remote-ssh/scripts/linux/common.sh:33-42` (POSIX) にあります。`sha256sum` と `shasum` の切り替えは、`deploy.sh:39-45`、code-server の `common.sh:43-49`、`fetch.sh:23-29` の 3 つの複製があります。`fetch.sh` の複製は `--quiet` を加えており、BusyBox の `sha256sum` は、これを拒否します。空き容量は、`deploy.sh:68-71` と `install.sh:56-60` が、`df -Pk | tail | tr | cut` と数値の確認を使い、VS Code の `common.sh:53-57` は、確認なしの `awk NR==2` を使います。glibc のローダーの表は、`deploy.sh:130-133` と code-server の `common.sh:71-76` にあり、VS Code Remote - SSH のスキルには、スクリプトでの glibc の確認が、まったくありません。安全でないディレクトリの確認 (`ls -ldn` の解析) は、`deploy.sh:54-57` と code-server の `start.sh:60-82` にあります。動作中のプロセスの検出は、code-server の `common.sh:98-108` が、余分なツールを避けるために `/proc` を走査し、VS Code の `common.sh:59-61` は、`procps` に依存します (BL-065)。POSIX の単一引用符のエスケープは、`remote.sh:31-33` と `probe.sh:27` にあります。拡張機能の解決と、semver の範囲の処理は、`resolve_extensions.py` と `download.ps1` に、2 回実装されています。
- **本来あるべき姿**: 共通の補助は、1 つの正本があり、各スキルの複製は、正本と一致します。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。BL-065 と BL-070 は、このずれの実例です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-connect/scripts/`、`.agents/skills/remote-hands-code-server/scripts/`、`.agents/skills/remote-hands-vscode-remote-ssh/scripts/`
- **放置した場合のリスク**: 1 つの複製の修正が、他の複製に届きません。BusyBox の接続先や、macOS のクライアントで、片方だけが失敗します。

### 推奨される対応策

- **恒久対応案**: 正本となる POSIX の補助のファイルを 1 つ決め、各スキルへ複製します (配布物は、単体で動く必要があります)。CI で、複製が一致することを確認します。VS Code のプロセスの検出を、`/proc` の走査へ移します。
- **参考情報**: `.agents/skills/remote-hands-connect/scripts/deploy.sh:39-45`、`:54-57`、`:68-71`、`:130-133`、`remote.sh:31-33`、`probe.sh:27`、`.agents/skills/remote-hands-code-server/scripts/lib/common.sh:31-49`、`:71-76`、`:98-108`、`.agents/skills/remote-hands-vscode-remote-ssh/scripts/linux/common.sh:33-61`、`scripts/client/fetch.sh:23-29`

## BL-072 版・ポート範囲・説明の重複

### 概要と問題点

- **現状の事象**: 版、ポートの範囲、説明の段落が、SKILL.md とデータのファイルに繰り返されています。`4.144.0` は、`version.env:8-9`、`:16` のほか、`remote-hands-code-server/SKILL.md:131` と、`scripts/linux/remote-dns/manifest.json:3-4`、`:7` (アーカイブの SHA の複製) に固定されています。開発ガイドの更新の手順 (`docs/ja/development.md:286-290`) は、`version.env` と文書だけを挙げています。code-server を上げると、remote-dns のモードは「unsupported code-server / VS Code version」で止まり、`SKILL.md` は、古い複製のディレクトリを指したままになります。glob の `80[0-7]?` は、code-server の `SKILL.md:51-55`、`:121` と、connect の `SKILL.md:340` に直接書かれており、範囲そのものは `version.env:10-11` にあります。「MCP なしでは、各ツールを `remote-hands call TOOL` で実行する」という段落は、code-server の `SKILL.md:10`、VS Code Remote - SSH の `SKILL.md:9`、coding-agents の `SKILL.md:10`、cli の `SKILL.md:83` にあります。プロキシの区別の段落は、connect の `SKILL.md:100-112`、code-server の `SKILL.md:43`、VS Code Remote - SSH の `SKILL.md:43`、coding-agents の `SKILL.md:16` にあります。`defaults/extensions.txt:1` は、版が「resolved during image build」としています。SKILL.md にないスクリプトのオプションは、`HSVR_SSHD_PORT`、`HSVR_SSHD`、`HSVR_PLACE_MIB` (VS Code の `common.sh:10-11`、`:21`) と、`fetch.sh` の `OUT_DIR` の引数です。ポート 2222 が使用中のとき、エージェントには、内側の sshd を移す、文書化された方法がありません。
- **本来あるべき姿**: 版とポートの範囲は 1 か所で定義され、他は、そこから導くか、一致を検査されます。スクリプトのオプションは、SKILL.md に記載されます。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/` の各 `SKILL.md`、`remote-hands-code-server/version.env`、`scripts/linux/remote-dns/manifest.json`、`defaults/extensions.txt`、`docs/ja/development.md` の code-server の版の更新の手順
- **放置した場合のリスク**: code-server の版の更新で、remote-dns の専用コピー モードが動かなくなります。説明の段落が、スキルの間でずれます。

### 推奨される対応策

- **恒久対応案**: `manifest.json` が `version.env` と一致することを確認するテストを追加します。`SKILL.md` の版の直接の記述を、`<version>` に置き換えます。`HSVR_*` の上書きを文書化します。共有する段落は、1 つのスキルに置き、他は、それを参照します。開発ガイドの更新の手順に、`manifest.json` を加えます。
- **参考情報**: `.agents/skills/remote-hands-code-server/version.env:8-16`、`SKILL.md:10`、`:43`、`:51-55`、`:121`、`:131`、`scripts/linux/remote-dns/manifest.json:3-7`、`defaults/extensions.txt:1`、`.agents/skills/remote-hands-connect/SKILL.md:100-112`、`:340`、`.agents/skills/remote-hands-vscode-remote-ssh/scripts/linux/common.sh:10-11`、`:21`、`docs/ja/development.md:286-290`

## BL-074 PowerShell が既定シェルの Windows と macOS 接続先の扱い

### 概要と問題点

- **現状の事象**: `detect.sh:23` (`echo %OS% %PROCESSOR_ARCHITECTURE%`)、`:29-30` と、`deploy.sh:50`、`:190-195` (cmd 向けに引用した `powershell -Command "..."`) は、Windows の sshd の `DefaultShell` が PowerShell の場合に動作しません。connect の `SKILL.md:170`、`:186-187` は、利用者に `DefaultShell` の変更を依頼するよう、エージェントに指示します。`probe.sh:26-30` は、既に、PowerShell の引用に対応しています。また、`detect.sh:14-20` に `Darwin` の分岐がなく、Mac を接続先にすると、Windows の PowerShell の案内で終わります。
- **本来あるべき姿**: `DefaultShell` が cmd でも PowerShell でも、配置できます。対応していない OS は、その旨を示すエラーになります。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-connect/scripts/detect.sh`、`deploy.sh`、`SKILL.md`
- **放置した場合のリスク**: よくある Windows の OpenSSH の構成で、配置ができず、管理者による sshd の設定の変更が必要になります。Mac を指定した利用者は、Windows のシェルに関する案内を受け取ります。

### 推奨される対応策

- **恒久対応案**: Windows のコマンドを、`powershell -EncodedCommand <base64 の UTF-16LE>` で送ります (cmd でも PowerShell でも、同じように解釈されます)。`Darwin*` の分岐を追加し、macOS は bridge だけの対応であることを示します。
- **参考情報**: `.agents/skills/remote-hands-connect/scripts/detect.sh:14-30`、`deploy.sh:50`、`:190-195`、`probe.sh:26-30`、`SKILL.md:170`、`:186-187`

## BL-075 connect スキルのスクリプトの堅牢性

### 概要と問題点

- **現状の事象**: 次の 4 点があります。1 つ目は、`probe.sh:54-56` が、標準エラーを、`2>` のリダイレクトで `${TMPDIR:-/tmp}/remote-hands-probe.$$` に書くことです。名前が予測でき、共有のクライアントでは、リダイレクトがシンボリック リンクをたどります。2 つ目は、`remote.sh:83` が、後続の中継の名前を、前の中継のシェルが評価するコマンドへ、引用なしで埋め込むことと、`:96` が、最初のホストの先頭の `-` を拒否しないことです。`t;cmd` や `-oProxyCommand=...` のような経路の要素が、実行されます。3 つ目は、`deploy.sh:159` が、空白と引用符だけを拒否する一方で、パスを、`:62`、`:80`、`:89`、`:162` で、引用なしでリモートのシェルの文面に埋め込むことです。`;`、`$(...)`、`&`、`|` が通ります。4 つ目は、`deploy.sh:54-57` が、グループが書き込めるすべての親ディレクトリを拒否することです。利用者ごとのグループを使う RHEL 系のシステムでは、既存の `~/.local/bin` が、通常 775 のため、connect の `SKILL.md:96` が複数利用者のホスト向けに勧める場所が、`unsafe directory` で失敗します。この文面は、`SKILL.md:184-190` の一覧にありません。
- **本来あるべき姿**: 一時ファイルは安全に作られ、経路とパスは、検証または引用されます。正当なディレクトリは、拒否されません。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。最初の 3 点は読解、4 点目 (umask 002 の場合) は推定です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-connect/scripts/probe.sh`、`remote.sh`、`deploy.sh`、`SKILL.md`
- **放置した場合のリスク**: 利用者やエージェントが、外部から得た経路やパスをそのまま渡すと、手元または中継でコマンドが実行されます。RHEL 系で、推奨の場所への配置が失敗します。

### 推奨される対応策

- **恒久対応案**: `mktemp` を使います。中継の名前を `q` で引用し、`-` で始まる要素を拒否します。`REMOTE_PATH` を、許可する文字の集合に限定します。グループが利用者自身の主グループである、グループ書き込み可のディレクトリを受け入れるか、`chmod g-w` での対処を、文書に記載します。
- **参考情報**: `.agents/skills/remote-hands-connect/scripts/probe.sh:54-56`、`remote.sh:83`、`:96`、`deploy.sh:54-57`、`:62`、`:80`、`:89`、`:159`、`:162`、`SKILL.md:96`、`:184-190`

## BL-076 スキルのテスト不足

### 概要と問題点

- **現状の事象**: `.agents/skills/remote-hands-connect/tests/` にあるのは、`probe.test.sh` だけです。`deploy.sh`、`detect.sh`、`remote.sh` と、すべての `.ps1` を参照するテストはありません。`resolve_extensions.py` の `satisfies` (38〜65 行) と、`download.ps1` の `Test-EngineRange` (52〜76 行) のテストもありません。Windows (Node 24.12) で `node --test .agents/skills/remote-hands-code-server/tests/remote-dns.test.mjs` を実行すると、7 件中 7 件が、`scripts/linux/remote-dns/patch.mjs:29` の `TypeError: process.getuid is not a function` で失敗します。`language-packs.test.mjs` は、8 件中 8 件が成功します。`docs/ja/development.md:14` は、Windows を開発の OS として挙げ、`:284` は、プラットフォームの注記なしで、このコマンドを示しています。
- **本来あるべき姿**: 経路の解析と引用、配置の流れ、版の範囲の判定に、テストがあります。文書に載せたテストのコマンドは、挙げた開発の OS で成功するか、対象外であることを示します。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。node のテストは、実行で確認しました。その他は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-connect/tests/`、`.agents/skills/remote-hands-code-server/tests/`、`scripts/linux/remote-dns/patch.mjs`、`docs/ja/development.md`
- **放置した場合のリスク**: `remote.sh` の経路の解析と引用、`safe_dir`、候補の切り替え、`deploy.sh` の Windows 向けのアップロードのコマンドが、気付かれずに壊れます。

### 推奨される対応策

- **恒久対応案**: `probe.test.sh` と同じ形の、スタブを使う sh のテストを、`remote.sh` のコマンドの組み立てと、`deploy.sh` の流れに追加します。2 つの版の範囲の実装に、表を使うテストを追加します。`remote-dns.test.mjs` は、win32 で省きます。
- **参考情報**: `.agents/skills/remote-hands-connect/tests/probe.test.sh`、`.agents/skills/remote-hands-code-server/tests/remote-dns.test.mjs`、`language-packs.test.mjs`、`scripts/linux/remote-dns/patch.mjs:29`、`scripts/lib/resolve_extensions.py:38-65`、`scripts/windows/download.ps1:52-76`

## BL-078 Go ツールチェーンの固定と依存更新の仕組み

### 概要と問題点

- **現状の事象**: `go.mod:3` は `go 1.26.0` で、`toolchain` の行がありません。`ci.yml:23-25` と `release.yml:42-44` は、`go-version-file: go.mod` を使います。`.github/` にあるのは 3 つのワークフローだけで、dependabot や renovate の設定はありません。`govulncheck` のステップもありません。この開発機のツールチェーンは、go1.27.4 です。タグ付きのバイナリ (HTTP プロキシ、CONNECT、TLS を運ぶ経路を含みます) は、誰かが `go.mod` を手で編集するまで、1.26 の最初の標準ライブラリで出荷され、後のパッチ リリースを含みません。`golang.org/x/net` や go-sdk に脆弱性が見つかっても、知らせるものがありません。直接の依存の 5 つには、新しい版があります (「基準時点の状態」を参照)。
- **本来あるべき姿**: リリースは、サポートされている最新のパッチの Go でビルドされます。依存と、アクションの更新、既知の脆弱性は、自動で検出されます。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。`setup-go` が `1.26.0` を厳密に解決することは、文書化された動作に基づく判断で、実行していません。依存の新しい版は、`go list -m -u` で確認しました。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `go.mod`、`.github/workflows/ci.yml`、`release.yml`、`.github/` の設定
- **放置した場合のリスク**: 標準ライブラリや依存の、修正済みの脆弱性を含むバイナリを、配布し続けます。

### 推奨される対応策

- **恒久対応案**: `toolchain` の行を追加するか、`check-latest` 付きの明示した `go-version` を使います。gomod と github-actions の dependabot を追加し、CI で `govulncheck` を実行します。
- **参考情報**: `go.mod:3`、`.github/workflows/ci.yml:23-25`、`.github/workflows/release.yml:42-44`

## BL-079 リリース物の検証手段と権限

### 概要と問題点

- **現状の事象**: リリースのアーカイブに、チェックサム、来歴、署名がありません。`release.yml:13-14` は、`types: [published, edited]` で起動し、`:65` は、`gh release upload ... --clobber` で上書きします。Release のノートを編集すると、両方のアーカイブが、異なるバイト列 (tar・zip のタイムスタンプ) に置き換わります。閉鎖環境の利用者は、ダウンロードを検証できません。`release.yml:19-20` は、ワークフローの単位で `contents: write` を与えており、`:45-53` の `go test` と `make release` のステップにも及びます。リポジトリのテストのコードが、Release を書き換えられるトークンを持つジョブで動きます。アクションの参照は、タグです (`actions/checkout@v7` など)。`README.md` に、チェックサムへの言及はありません。`docs/ja/development.md:235` は、既に、コード署名を検討するよう述べています。
- **本来あるべき姿**: 利用者が、ダウンロードしたアーカイブを検証できます。ビルドとテストは、書き込みの権限のないジョブで動きます。公開済みのアーカイブは、意図せず置き換わりません。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。確認方法は読解です。`release.yml` は再読済みです。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.github/workflows/release.yml`、`Makefile` の `release`、`README.md`、`docs/ja/development.md` のリリースの節
- **放置した場合のリスク**: 接続先でコマンドを実行できるバイナリを、検証の手段なしで配布します。Release の編集のたびに、同じタグのアーカイブの内容が変わります。

### 推奨される対応策

- **恒久対応案**: `SHA256SUMS` のアセットと、`actions/attest-build-provenance` を公開します。読み取り専用のジョブでビルドし、`contents: write` を持つ別のジョブでアップロードします。`edited` を外すか、アセットがある場合は、再ビルドを省きます。アクションは、コミットの SHA で固定します。
- **参考情報**: `.github/workflows/release.yml:12-24`、`:39-65`、`docs/ja/development.md:183-205`、`:235`

## BL-080 Makefile の前提と .gitignore

### 概要と問題点

- **現状の事象**: `Makefile` は、POSIX のシェルを前提にしています。`:3` (`CGO_ENABLED=0 go build` の環境変数の前置)、`:37-39`、`:42-43`、`:68-75`、`:86` (`mkdir -p`、`cp`、`rm -rf`、`tar`、`zip`)、`:1` (`2>/dev/null`) です。`docs/ja/development.md:10-14` が、Linux、macOS、Windows に対して挙げるのは、Go と GNU make だけです。PATH に `sh.exe` がない Windows の GNU make は、cmd.exe に切り替わり、`make build` が、環境変数の前置で失敗します。`Makefile:77-78` の `test` は、`go test ./...` で、`-race` も、スキルのテストもありません。CI が実行すべきものを、開発者が 1 つのコマンドで実行できません。`.gitignore:22-23` は `/prompts/` を無視しますが、このディレクトリは存在せず、履歴にもありません (記録は `docs/prompts/` にあります)。`.claude/` は、ローカルの除外だけで無視されています。
- **本来あるべき姿**: 開発環境の要件が、実際の前提と一致します。CI と同じ検査を、1 つのコマンドで実行できます。`.gitignore` に、使われていない項目がありません。

### 経緯と見送り理由

- **摘出契機**: スキルのレビュー。`Makefile` の内容と文書は、読解で確認しました。cmd.exe での失敗は、`make` の実行を控えたため、実行していません。`.gitignore` の `/prompts/` は、再確認しました。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `Makefile`、`.gitignore`、`docs/ja/development.md`・`docs/en/development.md` の開発環境の節
- **放置した場合のリスク**: Windows の開発者が、文書どおりの環境で、ビルドできません。

### 推奨される対応策

- **恒久対応案**: 開発ガイドに、`sh` の要件 (Git for Windows または MSYS2) を記載するか、`CGO_ENABLED`・`GOOS`・`GOARCH` を、make の変数として export します。`make check` (`gofmt -l`、`vet`、`test -race`、node と sh のスキルのテスト) を追加します。`/prompts/` を削除し、`.claude/` を追加します。
- **参考情報**: `Makefile:1-3`、`:37-43`、`:68-78`、`:86`、`.gitignore:22-23`、`docs/ja/development.md:10-14`

## BL-089 文書規約に合わない記述

### 概要と問題点

- **現状の事象**: `AGENTS.md` の「Documentation policy」に合わない記述があります。1 つ目は、検証済・未検証以外の状態の語です。`docs/ja/vscode-remote-ssh.md:247` の「一部検証済」、`:251`、`:253`、`:256` の「検証済 (制限)」、`:260` の「検証済 (WSL)」(英語版は「Partly verified」、「Verified (limitation)」)、`docs/ja/operations.md:136` の「検証していません」、`docs/ja/coding-agents.md:212` の「確認していません」です。2 つ目は、置き換えられた動作の記述です。`docs/ja/code-server.md:253` の「(旧既定の拡張機能 20 件を含む測定)」と、`:257` の「旧既定の 20 件 (144 MB) でも 3〜4 秒」です (英語版は `:253`、`:257`)。Windows の `install` の時間は、古い測定値ということになります。3 つ目は、検証済みの範囲の文面にある、時系列や、誰が何をしたかの記述です。`docs/ja/vscode-remote-ssh.md:258` の「そのあと、エージェントが SKILL.md の手順に従って…」、`docs/ja/remote-dns.md:291` の「(tester を Administrators から外した状態)」、`:177` の「(検証では … を観測)」、`docs/ja/coding-agents.md:155`、`:193`、`:212`、`docs/ja/user-guide.md:552` の「2 つの場合の結果は同じでした」、`docs/ja/cli-without-mcp.md:245` の「利用者が操作」です。4 つ目は、利用者向けの文書の中の、保守の手順や、将来の作業の記述です。`docs/ja/coding-agents.md:245-247` の「### 検証の記録」(本文で、`docs/prompts/past/` の名前を挙げています。リンクではありません)、`:92` の「検証対象の確定時に追記します」、`:8` の「まだ含まれていません」、`:185` の「確定していません」、`docs/ja/remote-dns.md:307-312` (開発者向けのテストのコマンド) です。
- **本来あるべき姿**: 文書は、現在の最終仕様として、ユース ケース、手順、検証済みの範囲 (検証済・未検証)、制限だけを記載します。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。1 つ目と 2 つ目は読解で確認しました。3 つ目は、規約の境界の判断を含み、推定です。4 つ目は、文面は読解で確認し、規約に合わないかどうかは推定です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `docs/ja/` と `docs/en/` の `vscode-remote-ssh.md`、`operations.md`、`coding-agents.md`、`code-server.md`、`remote-dns.md`、`user-guide.md`、`cli-without-mcp.md`
- **放置した場合のリスク**: 状態の語がばらつき、未検証の項目を機械的に集められません。古い測定値が、現在の仕様として読まれます。

### 推奨される対応策

- **恒久対応案**: 状態を、検証済・未検証の 2 値にし、条件は、内容の列に書きます。古い測定値は、現在の既定で測り直すか、削除します。経緯の記述は、検証の方法と環境の記述に書き換え、経緯そのものは、`docs/prompts/` に残します。
- **参考情報**: 「現状の事象」に挙げた各行、`AGENTS.md` の「Documentation policy」

## BL-090 検証済みの範囲と制限の節

### 概要と問題点

- **現状の事象**: 検証済みの範囲の節がない文書があります。`docs/ja/port-forward.md` には、検証に関する記述が、まったくありません (「検証」という語が 0 件)。`docs/ja/reference.md` には、制限事項 (`:1849`) はありますが、検証済みの範囲がありません。`docs/ja/operations.md` には、どちらもありません。検証の記述が、節ではなく本文の中にある文書は、`docs/ja/user-guide.md:212`、`:552`、`:623-630`、`docs/ja/client-proxy.md:51`、`:79`、`docs/ja/code-server.md:37-41`、`:104`、`:159-169`、`:191` です。制限の節がない文書は、`code-server`、`coding-agents`、`container`、`port-forward`、`client-proxy`、`operations`、`user-guide` です。また、検証済みの範囲の表に、共通のひな形がありません。少なくとも 7 つの配置と、3 つの見出しの名前があります。`docs/ja/cli-without-mcp.md:239` (項目 | 方法・環境 | 状態)、`docs/ja/session-env.md:144` (対象 | 状態 | 方法と環境)、`docs/ja/vscode-remote-ssh.md:239` (項目 | 状態 | 内容)、`docs/ja/remote-dns.md:258` (状態の列なし) と `:279`、`docs/ja/coding-agents.md:195`、`docs/ja/container.md:19` (「対象と検証状況」)、`docs/ja/code-server.md:37` (「対象環境」) です。OS、アーキテクチャー、機能をまとめた一覧表はありません。arm64 は 6 つの文書で、Windows Server は 3 つの文書で、macOS のクライアントは 4 つの文書で、未検証です。
- **本来あるべき姿**: 機能ごとの文書が、同じ形の、検証済みの範囲と制限の節を持ちます。全体の検証の状況を、1 か所で把握できます。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。節と配置は、読解で確認しました。`port-forward.md` に「検証」がないことは、再確認しました。共通のひな形と一覧表は、提案です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。ポート転送は、検証の実施も必要です。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `docs/ja/` と `docs/en/` の全文書、`AGENTS.md` の「Documentation policy」(ひな形を定める場合)
- **放置した場合のリスク**: ポート転送が、どの環境で確かめられたのかを、利用者が判断できません。未検証の項目が、文書に散らばり、把握できません (BL-096)。

### 推奨される対応策

- **恒久対応案**: 検証済みの範囲の表のひな形 (対象、状態、方法と環境) を 1 つ決め、各文書に、検証済みの範囲と制限の節を設けます。`port-forward.md` には、自動テストと実機での検証の範囲を記載します。OS × アーキテクチャー × 機能の一覧表を、`docs/README.md` か、利用ガイドに置くことを検討します。
- **参考情報**: 「現状の事象」に挙げた各行

## BL-091 リファレンスの構成と体裁

### 概要と問題点

- **現状の事象**: 次の構成と体裁の問題があります。1 つ目は、リファレンスの節の構造の誤りです。`exec_run` の出力の表、注記、例 (`docs/ja/reference.md:552-584`) が、「### セッション環境」(`:521`) の下にあり、`exec_run` の引数 (`:501-519`) から切り離されています (英語版も同じです)。同じ注釈の見出しを持つ行が、2 つあります (`:322-323`)。2 つ目は、リファレンス (1859 行) が、複数の読者を対象にしていることです。運用者 (起動とポリシー `:36-232`、操作ログ `:1796-1847`)、MCP のクライアントの開発者 (`:234-328`)、ツールの入出力 (`:413-1544`)、クライアント側のサブコマンド (`:1546-1689`)、実装の内部 (`:1691-1794`。PowerShell のローダー、`__capture-env` の補助、Job Object) です。3 つ目は、`docs/ja/session-env.md` と `docs/en/session-env.md` に、他の 13 文書にある「この文書が正本です」の NOTE の見出しがなく、表に `Table:` のキャプションがないことです (`:44`、`:77`、`:102`、`:144`)。4 つ目は、ひな形があれば解消する、散らばった体裁の違いです。`Figure:` のキャプションが `session-env.md` にだけあること、`:` で終わる擬似的な見出し (`docs/ja/remote-dns.md:301`、`:307`、`docs/ja/user-guide.md:174`、`:186`、`:196`)、2 つの SKILL.md の番号付きの見出しです。
- **本来あるべき姿**: リファレンスの節が、内容と一致します。文書の体裁が、そろいます。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。構造と体裁は、読解で確認しました。分割の候補 (ツールのリファレンス、サブコマンドのリファレンス、内部の実装を開発ガイドへ) は、提案です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `docs/ja/reference.md`、`docs/ja/session-env.md`、`docs/ja/remote-dns.md`、`docs/ja/user-guide.md` と、それぞれの英語版、番号付きの見出しを持つ SKILL.md
- **放置した場合のリスク**: `exec_run` の出力の説明が、見つけにくくなります。リファレンスの保守の負担が増え続けます。

### 推奨される対応策

- **恒久対応案**: `exec_run` の出力を、`exec_run` の節へ戻します。`session-env.md` に、NOTE と `Table:` のキャプションを加えます。擬似的な見出しを、通常の見出しか本文に直します。リファレンスの分割は、リンクの変更を伴うため、別途、方針を決めます。
- **参考情報**: `docs/ja/reference.md:322-323`、`:501-584`、`docs/ja/session-env.md:44`、`:77`、`:102`、`:144`、`docs/ja/remote-dns.md:301`、`:307`、`docs/ja/user-guide.md:174`、`:186`、`:196`

## BL-093 改名に伴う更新手順と旧名の略称

### 概要と問題点

- **現状の事象**: `host-shell` から `remote-hands` への改名について、更新の手順がありません。コミット `75b5143` (2026-12-02) は、「No compatibility with the old names is kept」としています。改名より前のタグが 13 個あり (`v20261030.0.0` から `v20261129.0.0`)、改名を含むタグは、`v20261202.0.0` だけです。現在のツリーは、旧名に触れないため、以前のリリースを導入した利用者は、案内を得られません。コミットが変えたものは、環境変数 (`HOST_SHELL_*` から `REMOTE_HANDS_*`)、操作ログ・セッション・SSH パスワードの保存先のディレクトリ、配置のパスと、code-server・VS Code のスキルの導入先のディレクトリ、MCP のサーバー名と、ヘルプのリソースの URI、名前解決アダプターのファイル名と、リリースのアーカイブ名、チャネルのメソッドの接頭辞 (`version` は 1 のまま。`internal/channel/protocol.go:11-16`) です。`docs/ja/operations.md:247-253` の「更新」は、バイナリの置き換えだけを扱います。また、旧名の略称が残っています。`host-shell`・`hostshell`・`host_shell`・`HOST_SHELL` の検索は、`docs/prompts` の外では 0 件ですが、次の略称があります。例のユーザー名 `hsagent` (`docs/ja/operations.md:71`、`:114`、`:118`、`:125`、`:132`、`:140`、`:147`、`:164`、`:165`、`:180`、`:181`、`:184`。英語版も同じ)、文書化された環境変数 `HSVR_SSHD_PORT` (`docs/ja/vscode-remote-ssh.md:128`) と、スキルのスクリプトの全体にある `HSVR_*`・`HSCS_*` の変数、利用者の初期化のシェルに入るシェル変数 `hs_status` (`internal/proc/capture.go:21`)、CI のユーザー `hstest` (`.github/workflows/ci.yml:55-60`)、Mermaid のノードの ID の `HS`・`hs` (`README.md:54`、`:255`、`docs/ja/ssh-proxy.md:29`、`docs/ja/user-guide.md:39`、`:72`、`:562`) です。改名の作業 (コミット `66417d1`、`75b5143`) には、`docs/prompts` に記録がなく、これらの残りを受けるバックログもありません。
- **本来あるべき姿**: 以前の版の利用者が、改名後の版へ移るために必要な変更 (再登録、環境変数、保存先の移動、古い配置物の削除) を、文書で確認できます。略称は、新しい名前に合わせるか、残す理由が明確です。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。コミットとタグは、読解で確認し、タグと改名のコミットの関係は、`git tag --contains` で再確認しました。以前のタグに対応する Release が公開されているかどうかは、確認していません。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。略称の変更は、環境変数名の互換性に関わります。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `docs/ja/operations.md`・`docs/en/operations.md` の「更新」、`docs/ja/vscode-remote-ssh.md`、スキルのスクリプトの `HSVR_*`・`HSCS_*`、`internal/proc/capture.go`、`.github/workflows/ci.yml`、README と文書の Mermaid の図
- **放置した場合のリスク**: 以前の版から更新した利用者の環境で、古い環境変数が無視され、保存済みのパスワードやセッションが見つからず、古い配置物が残ります。チャネルのメソッドの接頭辞が変わったため、片側だけの更新では、接続できません。

### 推奨される対応策

- **恒久対応案**: 運用ガイドの「更新」に、改名をまたぐ更新の手順 (両端の同時の更新、MCP の再登録、環境変数の読み替え、保存先の移動または再登録、古い配置物の削除) を記載します。略称は、新しい名前に合わせるか、変えない場合は、その判断を記録します。`hs_status` のように、利用者のシェルに入る名前は、衝突しにくい名前にします。
- **参考情報**: コミット `66417d1`、`75b5143`、`internal/channel/protocol.go:11-16`、`docs/ja/operations.md:71-184`、`:247-253`、`docs/ja/vscode-remote-ssh.md:128`、`internal/proc/capture.go:21`、`.github/workflows/ci.yml:55-60`

## BL-094 リポジトリ単位の文書

### 概要と問題点

- **現状の事象**: リポジトリの単位の文書が、不足しています。変更履歴 (CHANGELOG) や、リリース ノートがありません。`SECURITY.md` (脆弱性の報告の手順) がありません。遠隔でのコマンドの実行を提供するツールとしては、必要性が高い文書です。`CONTRIBUTING` がありません (`AGENTS.md` と開発ガイドが、一部を補っています)。`README.md` は、ライセンスを述べていません (`LICENSE` は MIT です)。ルートのファイルは、`.gitignore`、`AGENTS.md`、`LICENSE`、`Makefile`、`README.md`、`go.mod`、`go.sum` だけです。
- **本来あるべき姿**: 利用者が、版ごとの変更と、脆弱性の報告先、ライセンスを、リポジトリの入口で確認できます。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: リポジトリのルート、`README.md`
- **放置した場合のリスク**: 脆弱性を見つけた人が、非公開で報告する方法を知ることができません。互換性のない変更 (BL-093) を、利用者が、リリースから読み取れません。

### 推奨される対応策

- **恒久対応案**: `SECURITY.md` (報告先と、対応する版の範囲) を追加します。変更履歴を、Release のノートか、`CHANGELOG.md` で管理し、互換性のない変更を明記します。README に、ライセンスの節を加えます。
- **参考情報**: リポジトリのルートのファイルの一覧、`LICENSE`

## BL-095 複数箇所で管理している記述

### 概要と問題点

- **現状の事象**: 同じ内容が、複数の場所で、並行して管理されています (現時点では一致していますが、ずれる可能性があります)。1 つ目は、オプションの表です。接続先のオプションは、`docs/ja/reference.md:61-93`、`port-forward.md:76-80`、`session-env.md:77-81`、`operations.md:85-92`、`.agents/skills/remote-hands-connect/SKILL.md:69-77` にあります。bridge のオプションは、`reference.md:1578-1589`、`port-forward.md:55-61`、`client-proxy.md:19-24` にあります。さらに、`cmd/remote-hands/main.go:135-167` と `internal/bridge/bridge.go:74-99` の、フラグのヘルプの文字列があります。2 つ目は、登録のコマンドと表の、文書と SKILL.md の間での重複です。`claude mcp add` は、`remote-hands-connect/SKILL.md` に 9 回、`README.md` に 4 回、`container.md` に 5 回、`user-guide.md` に 3 回、`ssh-password.md` と `ssh-proxy.md` に各 2 回 (言語ごと) 現れます。コンテナーの経路の表と、4 行の登録のコマンドは、`docs/ja/container.md:35-39`、`:66-69` と、`SKILL.md:267-271`、`:284-287` で同じです。既定の配置の表は、`docs/ja/user-guide.md:150-153` と `SKILL.md:85-88` で同じです。3 つのプロキシの表は、`docs/ja/ssh-proxy.md` と `SKILL.md:104-108` で同じです。3 つ目は、3 か所以上で述べられている事実です。セッションのディレクトリ (`reference.md:1685`、`cli-without-mcp.md:212-216`、`remote-hands-cli/SKILL.md:139`)、`call` の終了コード (`reference.md:1682`、`cli-without-mcp.md:117-123`、`remote-hands-cli/SKILL.md:78`、`internal/cli/cli.go:24-30`)、操作ログのパス (`reference.md:1802-1805`、`operations.md:211-214`)、対応する OS (`reference.md:1858`、`development.md:226-230`、`user-guide.md:116-118`)、Copilot の許可ホスト (`coding-agents.md:116`、`vscode-remote-ssh.md:143`)、「sshd の no-port-forwarding では制限されない」という注意 (`README.md:203`、`:404`、`operations.md:112`、`client-proxy.md:8`、`port-forward.md:165`) です。4 つ目は、一覧の重複です。文書の索引は、4 回あります (`README.md:179-195`、`:380-396`、`docs/README.md:9-25`、`:35-51`)。ツールの一覧は、`README.md:106-121`、`:307-322`、`reference.md:415-460`、`help/overview.md:13-40` にあり、派生の一覧が、`reference.md:126-132`、`:321-324`、`operations.md:191-196`、`user-guide.md:321-337` にあります。「ツールの追加」の確認の一覧 (`docs/ja/development.md:130-138`) が挙げるのは、リファレンスとヘルプだけです。`operations.md:191-196` は、既に、`reference.md:324` が破壊的とする `env_init` を、省いています。
- **本来あるべき姿**: 同じ内容は、1 か所を正本とし、他は、そこを参照するか、一致を検査されます。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。確認方法は読解です。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `README.md`、`docs/README.md`、`docs/ja/` と `docs/en/` の各文書、`.agents/skills/` の各 `SKILL.md`、`internal/tools/help/overview.md`
- **放置した場合のリスク**: オプションやツールを追加するたびに、更新の漏れが生じます (BL-084 と、`operations.md` の `env_init` は、その実例です)。

### 推奨される対応策

- **恒久対応案**: オプションとツールの一覧は、リファレンスを正本にし、他の文書は、必要な行だけを載せて、リファレンスへリンクします。「ツールの追加」の確認の一覧に、README、`help/overview.md`、`operations.md`、`user-guide.md` を加えます。ツールの一覧と、オプションの一覧について、コードと文書の一致を確認するテストを検討します。
- **参考情報**: 「現状の事象」に挙げた各行

## BL-096 未検証の項目の受け皿

### 概要と問題点

- **現状の事象**: `docs/ja` に、未検証と記載された項目が、約 40 件ありますが、`docs/prompts/current/` に、それを受けるバックログがありませんでした。項目は、次のとおりです。
    - `user-guide.md:212`: Windows の接続先への、標準入力でのバイナリの転送 (手作業の手順と `deploy.sh`) の、Windows Server、arm64、他の版の Win32-OpenSSH
    - `user-guide.md:552`: Windows の、管理者でない接続ユーザーの、ドメイン ユーザー、Windows Server、arm64
    - `client-proxy.md:51`: Basic 以外の認証 (NTLM など) を求める、インターネット側のプロキシ
    - `client-proxy.md:79`: Windows の接続先のクライアントのうち、PowerShell 7 (pwsh) と、`curl.exe`・PowerShell 5.1 以外の HTTP クライアント
    - `code-server.md:40`: Linux arm64 の接続先の実機 (取得、ハッシュ、選択だけを検証済)
    - `code-server.md:167`: Linux arm64 での、表示言語の機能
    - `coding-agents.md:159`、`:225`: `chat.utilityModel`・`chat.utilitySmallModel`
    - `coding-agents.md:163`、`:212`、`:226`: 実際の Azure OpenAI のエンドポイント (ダミーのエンドポイントだけを使用)
    - `coding-agents.md:201`: 期限切れの後の、Copilot CLI の認証
    - `coding-agents.md:206`: 複数の MCP の接続を持つ Copilot CLI
    - `coding-agents.md:232`: agy、Claude Code、Codex、Grok の、取得元の確認、接続先への配置、認証、推論 (手元の `--version` だけ)
    - `coding-agents.md:193`: 通常の TCP の SSH の経路 (確認は、ProxyCommand 経由の `podman exec -i`)
    - `container.md:22`: Docker Engine (Podman の docker 互換の CLI だけ)
    - `container.md:23`: kubectl・Kubernetes (コマンドの書式だけ)
    - `operations.md:136`、`session-env.md:152`: `env_init`・`env_clear` を非公開にした場合の、起動時の初期化の失敗
    - `session-env.md:151`: `authorized_keys` の `command=` による `--init-*` の固定
    - `session-env.md:154`: SSH 経由の Linux の実機
    - `session-env.md:155`: arm64
    - `session-env.md:156`: SSH 経由の Windows の接続先
    - `session-env.md:157`: macOS の実機
    - `cli-without-mcp.md:244`: CLI 経由での、ブラウザーの code-server、手元の VS Code の接続、CLI 型エージェントの認証と推論
    - `cli-without-mcp.md:247`: Windows の手元から、ssh 経由の接続先
    - `cli-without-mcp.md:248`: 自動テストを超える、macOS の手元
    - `ssh-password.md:206`: macOS のクライアントの接続
    - `ssh-proxy.md:237`: macOS の端末でのパスワードの入力
    - `ssh-proxy.md:243`: NTLM のプロキシの手前に置く、cntlm 形式のローカルのプロキシ
    - `remote-dns.md:295`: Windows の接続先での、Copilot CLI・Copilot Chat
    - `remote-dns.md:296`: Windows Server、arm64 (Windows の remote-dns)
    - `remote-dns.md:303`: `web_fetch` 以外の、Copilot SDK の内部と、拡張ホストの中で直接、名前解決する拡張機能
    - `remote-dns.md:304`: arm64 での、専用コピー モード
    - `remote-dns.md:305`: ブラウザーの Web 拡張機能
    - `vscode-remote-ssh.md:47`、`:264`: arm64 の接続先
    - `vscode-remote-ssh.md:177`: VS Code の `update.mode` との組み合わせ
    - `vscode-remote-ssh.md:235`: `ssh -T` を通る経路 (使ったのは `podman exec -i` だけ)
    - `vscode-remote-ssh.md:246`: 接続中に求められる、版の更新
    - `vscode-remote-ssh.md:247`: `start.sh --commit` (自動テストだけ)
    - `vscode-remote-ssh.md:259`: 既定の 3 時間の猶予での、サーバーの終了
    - `vscode-remote-ssh.md:260`: macOS での `fetch.sh`
    - `vscode-remote-ssh.md:263`: Linux・macOS の VS Code での `ssh-key.sh`
    - どこにも記載がないもの: ポート転送 (`port-forward.md` に、検証済みの範囲がありません) と、arm64 の接続先での主なツール (arm64 のバイナリは配布されています。`user-guide.md:131`、`:133`)
- **本来あるべき姿**: 未検証の項目のそれぞれについて、検証する、対象外として文書に明記する、のどちらかが決まっています。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。確認方法は読解です (`docs/ja` の「未検証」を、すべて集めました)。行番号は、基準のコミットのものです。
- **今回の見送り理由**: 読み取りのみのレビューのため、検証していません。多くは、実機 (arm64、Windows Server、macOS) や、外部のサービスが必要です。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `docs/ja/` と `docs/en/` の、各文書の検証済みの範囲
- **放置した場合のリスク**: 配布している arm64 のバイナリや、macOS の bridge が、実機で確かめられないまま、利用されます。未検証の項目が、いつまでも残ります。

### 推奨される対応策

- **恒久対応案**: 項目を、環境ごと (arm64、Windows Server、macOS、外部のサービス) にまとめ、検証の計画を立てます。CI で確かめられるもの (arm64 のランナーでの `go test`、macOS での `fetch.sh` など) は、CI に加えます。検証しないと決めた項目は、制限として、文書に記載します。BL-090 の一覧表と合わせて管理します。
- **参考情報**: 「現状の事象」に挙げた各行、BL-098

## BL-097 制限事項のうち未実装のもの

### 概要と問題点

- **現状の事象**: `docs/ja` の制限の記述のうち、設計上の境界ではなく、未実装の機能と読めるものがあります。レビューの担当の判断による分類は、次のとおりです。
    - 未実装と読めるもの
        - `port-forward.md:39`: TCP だけで、Unix ソケットと UDP の転送がない (過去のバックログで「容認」)
        - `ssh-proxy.md:243`: SOCKS・TELNET、NTLM・Negotiate・Digest、プロキシへの TLS、リダイレクトがない (過去に「対処不要」でクローズ)
        - `ssh-proxy.md:244`: 最初の中継より先の、プロキシがない (クローズ)
        - `ssh-proxy.md:245`、`ssh-password.md:216`: プロキシのパスワードへの SSH_ASKPASS と、OS の資格情報の保存先がない (クローズ)
        - `remote-dns.md:317` の一部: 逆引きと `gethostbyname` がない
        - `vscode-remote-ssh.md:277`: Linux の glibc だけで、Windows の接続先がない
        - `container.md:27`: Windows のコンテナーに対応しない
        - `coding-agents.md:8` (と、`.agents/skills/remote-hands-coding-agents/SKILL.md:8`、`:30`): CLI ごとの、検証済みの導入の手順がなく、「scaffold」である
        - `coding-agents.md:92`: agy・Grok の配布元を「追記します」としている (未了の作業)
    - 不足と読めるもの
        - `remote-dns.md:102`: 接続先が強制終了されると、次の起動か再起動まで、設定が残る (方針は未決定)
        - `vscode-remote-ssh.md:153`、`:275`: VS Code Server に remote-dns がなく、Web Fetch が失敗する (code-server には、専用コピー モードがあります)
        - `vscode-remote-ssh.md:276`: VS Code Server が、`cleanup.sh` まで、セッションより長く残る (「接続中だけリソースを占有」の原則との差)
        - `vscode-remote-ssh.md:228`: `/tmp/mcp-*/mcp.sock` が掃除されない
        - `container.md:87-96`: シェルのないコンテナーは、手作業の複写が必要で、スクリプトを使えない
        - `user-guide.md:621`: `wsl.exe` の経路では、スキルのスクリプトを使えない
        - `session-env.md:166`、`reference.md:1857`: 環境のツールを非公開にした場合に、回復の手段がない
        - `ssh-password.md:214`: 鍵のパスフレーズ、ワンタイム パスワード、パスワード変更の問い合わせに答えない (一部は意図、一部は不足)
    - 設計上の境界、または、避けられないもの
        - `ssh-password.md:213`: 照合がポートを無視する (設計の簡略化)
        - `ssh-password.md:212`: 入れ子の 2 段目では、保存済みパスワードを使えない
        - `remote-dns.md:317` の一部: musl、静的バイナリ、Node の `dns.resolve*` (`LD_PRELOAD` の性質)
        - `remote-dns.md:174`: Windows の DNS サーバーは、A・AAAA (と CNAME) だけに答える
        - `remote-dns.md:236`: ブラウザーの Web 拡張機能と、独自の DNS の API は対象外
        - `vscode-remote-ssh.md:272`: `scp -O` を止められない
        - `vscode-remote-ssh.md:274`: 版の固定が、文書化されていない変数に依存する (受け入れたリスク)
        - `code-server.md:45`: Windows の arm64 は未対応 (上流)
        - `code-server.md:78`: UNC のフォルダーは未対応で、Windows では、フォルダーの URL で回避する (上流の回避策)
        - `session-env.md:161`、`:162`、`cli-without-mcp.md:259`: 運ぶのは環境変数だけで、環境は、すべての呼び出し元で共有される
        - `cli-without-mcp.md:256`、`:258`: 確認は、フォアグラウンドのセッションだけで、切り離したセッションは、対話の認証ができない
        - `reference.md:1851-1854`: pty は `job_start` だけ、UTF-8 以外の文字コードを区別しない、管理ツールは Linux と Windows だけ
        - `client-proxy.md:45`: 規則は、解決後の IP ではなく名前に一致し、CIDR はない
- **本来あるべき姿**: 未実装と不足の項目について、実装する、または、制限として維持する、の判断が、記録されています。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。記述は読解で確認しました。分類は、レビューの担当の判断で、ユーザーの決定ではありません。括弧の中の「容認」「クローズ」は、過去のバックログでの扱いです。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。過去にクローズした項目を再び扱うかどうかは、ユーザーの判断が必要です。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: 各機能の実装と、`docs/ja/`・`docs/en/` の制限の記述
- **放置した場合のリスク**: 利用者が必要とする構成 (NTLM のプロキシ、Unix ソケットの転送、Windows の接続先での VS Code Remote など) への対応の判断が、機会ごとの個別の検討になります。

### 推奨される対応策

- **恒久対応案**: 「不足と読めるもの」を優先して、扱いを決めます。特に、`remote-dns.md:102` (強制終了の後に設定が残る) と、`vscode-remote-ssh.md:276` (切断後もサーバーが残る) は、製品の原則に関わります。「未実装と読めるもの」は、需要に応じて判断します。BL-051 と BL-052 は、この一覧の一部への、具体的な対応です。
- **参考情報**: 「現状の事象」に挙げた各行、`docs/prompts/past/261031-port-forward-backlog.md`、`docs/prompts/past/261113-ssh-proxy-backlog.md`

## BL-098 過去の記録に残る持ち越し先のない項目

### 概要と問題点

- **現状の事象**: `docs/prompts/past/` の記録に、持ち越し、見送り、未確認として記録され、受け皿のバックログがない項目があります。レビューの時点で、`docs/prompts/current/` は空でした。バックログのファイルにある項目は、次のとおりです。
    - `261101-code-server-backlog.md:23`、`:53`: BL-001 の arm64 の実機の確認。「容認」とされ、後続のバックログへは、明示的に転記されていません。文書では、未検証のままです (`code-server.md:40`、`:167`)。
    - `261101-code-server-backlog.md:141`: Docker Engine と kubectl は、一部だけ確認。どのバックログにも入っていません。文書は `container.md:22-23` です。
    - `261103-vscode-remote-ssh-backlog.md:7`、`:59`、`:156`: 「接続中の版の更新要求」は、未検証のままクローズ。文書は `vscode-remote-ssh.md:246` です。
    - `261103-vscode-remote-ssh-backlog.md:157`: Copilot CLI が、「ide を待ち続ける」(VS Code の連携)。どの文書にもありません。
    - `261103-vscode-remote-ssh-backlog.md:111`: `update.mode` による緩和は、未検証。文書は `:177` です。
    - `261103-vscode-remote-ssh-backlog.md:212-214`: arm64 の接続先、macOS のクライアント (`fetch.sh` の shasum、`ssh-key.sh`)、Linux の VS Code での `ssh-key.sh`。文書は `:260`、`:263`、`:264` です。
    - `261103-vscode-remote-ssh-backlog.md:238`: 既定の 3 時間の猶予。文書は `:259` です。
    - `261031-port-forward-backlog.md:23`: BL-001 の、Unix ソケット・UDP の転送。「容認」(需要に応じて)。持ち越し先はなく、制限として文書化されています。
    - `261113-ssh-proxy-backlog.md:23-26`: BL-003 から BL-006 (SOCKS・TELNET、Basic 以外の認証、後段の中継のプロキシ、資格情報の保存先)。所有者の判断で、「クローズ (対処不要)」。持ち越し先は、ありません。BL-004 が提案した cntlm での検証は、未検証のままです (`ssh-proxy.md:243`)。
    - すべて解決済みで、持ち越しがないもの: `261031-todo`、`261031-port-forward` の BL-002 から BL-004、`261101-code-server` の BL-002 から BL-004、`261101-code-server-followup`、`261101-session-socket-ci`、`261118-cli-session`、`261128-session-init`
- バックログのファイルがない作業の記録 (未解決の項目が、「残課題」「未確認の項目」「未検証」の節にあるもの) は、次のとおりです。
    - `261105-windows-remote-dns-configure-design.md:56-57`: IPv6 だけの環境と、単一ラベルの名前。どの文書にもありません。
    - `261105-windows-remote-dns-volatile-design.md:50`: 接続先が強制終了された場合の、即時の後始末 (「方針の判断が必要」)。差は、`remote-dns.md:102` に記載されています。
    - `261105-windows-standard-user-validation.md:68`: パスワード認証でのログオンの場合。文書にありません (`user-guide.md:552` が挙げるのは、他の不足だけです)。
    - `261105-windows-ssh-stdin-validation.md:73`、`:75`: 読み取りが止まる場所と、`findstr` では止まらない理由、pwsh 7 の動作。文書にありません。
    - `261105-windows-remaining-validation.md:61`: 統合ターミナルの、最初の表示が遅い原因。文書にありません。
    - `261105-byok-certstore-utility-validation.md:40`: Linux の、エディター内の Chat での、ユーティリティ モデル。文書は、Windows だけを検証済とし (`coding-agents.md:224`)、Linux を未検証として記載していません。
    - `261105-copilot-byok-validation.md:53`: code-server のターミナルでの、BYOK を使う、対話モードの Copilot CLI。文書にありません。
    - `261105-wsl-byok-validation.md:45`: `wsl.exe` の経路への、`remote.sh`・`deploy.sh` の対応。文書化されているのは、制限だけです (`user-guide.md:621`)。
    - `261118-cli-session-validation.md:89`: Windows での、Enter だけによる拒否は、未確認。文書にありません (軽微)。
    - `261128-session-init-validation.md:101-103`: `command=` による固定、環境のツールを非公開にした場合の失敗 (自動テストもなし)、Linux・arm64・SSH 経由の Windows・macOS。文書にはあります (`session-env.md:151-157`) が、バックログは「残課題なし」としています。
    - `261104-windows-remote-dns-design.md:64-65`: Windows での Copilot CLI・Chat、Windows Server・arm64。文書にはあります (`remote-dns.md:295-296`) が、バックログはありません。
    - `261103-copilot-chat-remote-dns-validation.md:44-45`: SDK の内部と、拡張ホストでの名前解決。文書にはあります (`remote-dns.md:303`) が、バックログはありません。
    - `261114-ssh-pass-validation.md:100`: macOS のクライアント。「確かめないことにした (利用者の判断)」。文書にあります (`ssh-password.md:206`)。判断により、クローズ済みです。
    - 改名の作業 (コミット `66417d1`、`75b5143`) には、`docs/prompts` に記録がなく、その残り (BL-093) にも、バックログがありませんでした。
- 構造の面では、過去の約 20 の作業のうち、`-backlog.md` を持つのは 9 つです。残りは、未解決の項目を、設計や検証の記録に置いています。`AGENTS.md` の、記録を `past/` へ移す規則は、バックログを前提に書かれており、これらの項目を対象にしていません。
- **本来あるべき姿**: `AGENTS.md` の規則のとおり、作業の記録が `past/` へ移るのは、バックログのすべての項目が解決するか、別のバックログへ持ち越された後です。未解決の項目は、最新のバックログで把握できます。

### 経緯と見送り理由

- **摘出契機**: 文書のレビュー。`*-backlog.md` は全文を読み、その他の記録は、「持ち越し」「見送り」「未対応」「保留」「TODO」などの語で検索して確認しました (`past/` は、約 2.3 万行あります)。確認方法は読解です。過去の記録は、当時の断面であり、現在のコードや文書と異なる場合があります。
- **今回の見送り理由**: 読み取りのみのレビューのため、対策していません。`past/` の記録は更新しない規則のため、この課題に転記して引き継ぎます。「容認」や「クローズ」とされた項目を再び扱うかどうかは、ユーザーの判断が必要です。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `docs/prompts/past/` の各記録が扱った機能 (code-server、VS Code Remote - SSH、Windows の remote-dns、Windows の標準ユーザー、Windows の SSH の標準入力、BYOK、WSL、CLI のセッション、セッション環境)、`AGENTS.md` の「Updating」
- **放置した場合のリスク**: 過去の作業で分かっていた未確認の事項が、どのバックログからも見えなくなります。特に、文書にも記載のない項目 (Copilot CLI の ide 待ち、IPv6 だけの環境、単一ラベルの名前、パスワード認証のログオン、pwsh 7 の動作、Linux のユーティリティ モデル、対話モードの BYOK) は、記録を読み直さない限り、忘れられます。

### 推奨される対応策

- **恒久対応案**: この課題の項目を、BL-096 の未検証の項目と突き合わせ、検証する、制限として文書に書く、対処しない、のいずれかを、項目ごとに決めます。文書に記載のない項目は、未検証または制限として、該当する文書に追記します。`AGENTS.md` の規則に、バックログを持たない作業の、未解決の項目の扱い (設計や検証の記録の「残課題」を、バックログへ転記してから `past/` へ移す) を加えることを検討します。
- **参考情報**: `docs/prompts/past/` の、上に挙げた各ファイルと行、`AGENTS.md` の「Updating」、BL-093、BL-096、BL-097

## BL-099 session の確認で、端末の先行入力の破棄を実際の端末で確認する

### 概要と問題点

BL-008 の対策で、質問の表示前に端末の未読の入力を破棄する (Linux は `tcflush`、macOS は `TIOCFLUSH`、Windows は `FlushConsoleInputBuffer`) ようにしました。自動テストは、偽の端末の入力キューと、読み取り済みの行を時刻で捨てる処理を検証しています。実際の端末 (PTY、Windows の ConPTY とコンソール) で先行入力が破棄されることは、確認していません。

- **現状の事象**: `internal/session/confirm_stale_test.go` は、`prompter.flush` を差し替えた偽の端末で検証しており、`flush_linux.go`、`flush_darwin.go`、`flush_windows.go` の呼び出し自体は実行していません。
- **本来あるべき姿**: 実際の端末で、質問の前に入力した `y` が承認にならないことを、OS ごとに確認します。

### 経緯と見送り理由

- **摘出契機**: 261203-review-remediation の BL の対策で、検証できなかった範囲として判明しました。
- **今回の見送り理由**: 実機または追加の環境が必要で、この案件の範囲 (回帰テストと CI による検証) を超えるためです。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/session/flush_*.go`、`remote-hands session` で `--confirm` を使う利用者
- **放置した場合のリスク**: 破棄の呼び出しが効かない環境では、読み取り済みの行を捨てる処理だけが防御になり、読み取りが始まる前に端末にたまった入力が最初の質問で承認になる可能性が残ります。

### 推奨される対応策

- **恒久対応案**: Linux (PTY を使う自動テスト)、macOS、Windows の実機で、`session` を前面で起動して `fs_remove` の確認の前に `y` と Enter を入力する手順を確認します。PTY を使うテストを CI に加えられるかも検討します。

## BL-100 Windows の ownerdir が他の利用者の所有するフォルダーを拒否することを確認する

### 概要と問題点

BL-009 の対策で、Windows の `ownerdir.Ensure` は、既存のフォルダーの所有者が本人 (または Administrators) でない場合と、本人・SYSTEM・Administrators・作成者所有者以外に許可がある場合を拒否します。自動テストは、許可を加えたフォルダー (Everyone、Users、Authenticated Users) の拒否だけを検証しており、別の利用者が所有するフォルダーは検証していません (テスト用の別アカウントがありません)。

- **現状の事象**: 所有者の検査 (`restrict_windows.go` の `check`) の拒否側が、実機で実行されていません。
- **本来あるべき姿**: 別の利用者が所有するフォルダーを `REMOTE_HANDS_SESSION_DIR` に指定したときに、エラーになることを確認します。

### 経緯と見送り理由

- **摘出契機**: 261203-review-remediation の BL の対策で、検証できなかった範囲として判明しました。
- **今回の見送り理由**: 実機または追加の環境が必要で、この案件の範囲 (回帰テストと CI による検証) を超えるためです。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/ownerdir/restrict_windows.go`、複数の利用者がいる Windows マシン
- **放置した場合のリスク**: 所有者の検査に不具合があると、別の利用者が先に作ったフォルダーがセッションの置き場所として使われます。

### 推奨される対応策

- **恒久対応案**: 2 つ目のローカル アカウントでフォルダーを作成し、所有者を変えずに 1 つ目のアカウントから指定して拒否されることを確認します。テストのために `SetNamedSecurityInfo` で所有者を変更できる場合は、自動テストにします。

## BL-101 OpenSSH 8.4 の実機で ssh-pass の既定の無効を確認する

### 概要と問題点

BL-004 の対策で、OpenSSH 8.4 を 8.5 より前として扱い、既定で無効にしました。版の判定は自動テストで検証していますが、実際の 8.4 のクライアント (Debian 11 の 8.4p1 など) では確認していません。

- **現状の事象**: `internal/sshpass` の `TestModeFor` が、`ssh -V` の出力の文字列で判定を検証しているだけです。
- **本来あるべき姿**: 8.4 の実機で、既定では保存済みのパスワードを渡さず、`REMOTE_HANDS_SSH_ASKPASS_LEGACY=1` のときにパスワード認証の問い合わせにだけ答えることを確認します。

### 経緯と見送り理由

- **摘出契機**: 261203-review-remediation の BL の対策で、検証できなかった範囲として判明しました。
- **今回の見送り理由**: 実機または追加の環境が必要で、この案件の範囲 (回帰テストと CI による検証) を超えるためです。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/sshpass`、OpenSSH 8.4 のクライアントの利用者
- **放置した場合のリスク**: 8.4 に固有の動作 (`SSH_ASKPASS_REQUIRE` の解釈と、`DISPLAY` の設定の併用) による不具合を見逃します。

### 推奨される対応策

- **恒久対応案**: Debian 11 のコンテナーなどで、偽装した問い合わせ (`alice@hop1's password:`) を送る試験用のサーバーに対して確認します。

## BL-102 deploy.sh の Windows の分岐を検証する

### 概要と問題点

BL-063 の対策で、`deploy.sh` の Linux の分岐は、期待するハッシュを `.new` の照合に使うようにし、途切れた転送を模した自動テストを加えました。Windows の分岐 (PowerShell の `Get-FileHash` による照合と `Remove-Item`) も同じ方針で変更しましたが、自動テストも実機での確認もありません。

- **現状の事象**: `upload_cmd` と `remove_cmd` の `windows)` の分岐を実行するテストがありません。
- **本来あるべき姿**: Windows の接続先 (Windows 11、OpenSSH for Windows) で、途切れた転送が配置済みの実行ファイルを置き換えず、`.new` が残らないことを確認します。

### 経緯と見送り理由

- **摘出契機**: 261203-review-remediation の BL の対策で、検証できなかった範囲として判明しました。
- **今回の見送り理由**: 実機または追加の環境が必要で、この案件の範囲 (回帰テストと CI による検証) を超えるためです。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `.agents/skills/remote-hands-connect/scripts/deploy.sh`、Windows の接続先への配置
- **放置した場合のリスク**: 分岐に構文の誤りがあると、Windows の接続先への配置が失敗します (既存の実行ファイルを壊す方向ではなく、配置が進まない方向の不具合です)。

### 推奨される対応策

- **恒久対応案**: Windows の接続先で `deploy.sh` を実行し、通常の配置、2 回目の「up to date」、転送の途中で接続を切った場合を確認します。PowerShell のコマンド生成部分を関数に切り出して、構文だけでも自動テストにすることを検討します。

## BL-106 時間に依存するテストが CI の負荷で不安定になるおそれがある

### 概要と問題点

- **現状の事象**: 経過時間の上限を確かめるテスト (`internal/server/features_test.go` の 2500[ms]、`internal/server/session_env_test.go` の 1500[ms])、固定の待機を前提にするテスト (`internal/server/session_env_test.go` の待機、`internal/forward/forward_test.go` の 300[ms])、短い期限のテスト (`internal/server/session_env_startup_test.go`、`internal/routeproxy/routeproxy_test.go` の 300[ms] など) があります。BL-105 で対策した 2 つのテストと同じく、CI の負荷によっては失敗する可能性があります。この案件の CI (十数回の実行) では、これらの失敗は観測していません。
- **本来あるべき姿**: テストは、CI の速さに依存せず、条件の成立を待って確かめます。失敗した場合は、原因が分かるメッセージを示します。

### 経緯と見送り理由

- **摘出契機**: BL-105 の調査 (読解)。確認方法は読解です。
- **今回の見送り理由**: 失敗を観測していないため、直したかどうかを確かめる手段がありません (検討用 Markdown の Q-030、LADR-014)。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: 上記のテスト ファイル。CI のすべてのジョブ
- **放置した場合のリスク**: CI が負荷によって失敗し、PR の再実行が必要になります。不安定な失敗が続くと、本物の失敗を見落とすおそれがあります。

### 推奨される対応策

- **恒久対応案**: 失敗を観測した時点で、そのテストを、経過時間の上限ではなく条件の成立を待つ形 (`testutil.WaitFor` など) に直します。固定の待機は、状態の確認に置き換えます。
- **参考情報**: `internal/server/features_test.go:424`、`internal/server/session_env_test.go:226`、`:311`、`internal/server/session_env_startup_test.go:245`、`internal/forward/forward_test.go:240`、`internal/routeproxy/routeproxy_test.go:234` (BL-105 の調査時点の行番号)

## BL-108 TestNegotiationRules が CI で間欠的に失敗する

### 概要と問題点

- **現状の事象**: PR #62 (BL-067。Go のコードの変更なし) の CI の ubuntu-latest で、`internal/channel` の `TestNegotiationRules` が `client channel negotiation: target closed or did not answer ... (io: read/write on closed pipe)` で失敗しました (`channel_test.go:95`)。失敗したジョブの再実行で成功しました。前案件の BL-105 で、このテストの期限と、取り決めの失敗時のエラーの原因を直しましたが、閉じたパイプでの失敗は残っています。
- **本来あるべき姿**: テストが CI の負荷に関わらず安定して成功します。

### 経緯と見送り理由

- **摘出契機**: この案件の CI (PR #62、run 47243954477) で観測。
- **今回の見送り理由**: この案件の範囲外で、1 回の観測のため原因を特定していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/channel/channel_test.go` の `TestNegotiationRules`、CI
- **放置した場合のリスク**: 無関係な PR の CI が失敗し、再実行が要ります。

### 推奨される対応策

- **恒久対応案**: 失敗したケース (どの規則の組み合わせか) をログで特定し、相手が閉じる前に取り決めの応答を読み終える順序になっているかを確かめます。BL-106 (時間に依存するほかのテスト) とまとめて扱えます。
- **参考情報**: `internal/channel/channel_test.go:95`、前案件の BL-105、BL-106

## BL-109 sudo のコマンドの終了のうち未検証の範囲

### 概要と問題点

- **現状の事象**: BL-021 で、sudo で起動したコマンドを sudo 経由の kill で終了させ、終わらない場合は `left_running` と `pid` を返すようにしました。CI で検証したのは、パスワードなしの sudo でのタイムアウト、キャンセル、接続の終了だけです。パスワードが必要な sudo (`sudo -A` での kill)、`use_pty` が有効な sudo、`left_running` を返す経路は、自動テストがなく未検証です。
- **本来あるべき姿**: これらの経路の動作が、テストまたは実機で確かめられ、文書の検証状況に反映されています。

### 経緯と見送り理由

- **摘出契機**: BL-021 の実装 (PR #61)。
- **今回の見送り理由**: CI のランナーはパスワードなしの sudo で、`use_pty` と、kill できない root のプロセスを作れないためです。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/proc` の `Elevation`、`wait`、`Groups`、`exec_sudo`、`sudo` を指定した管理ツール
- **放置した場合のリスク**: パスワードが必要な接続先や `use_pty` の接続先で、root のコマンドが残る可能性があります。

### 推奨される対応策

- **恒久対応案**: パスワードを要求する利用者を作るコンテナー (`REMOTE_HANDS_TEST_SUDO_PASSWORD` のテストと同じ方法) と、`Defaults use_pty` を設定したコンテナーで、`internal/server/sudo_kill_test.go` のテストを実行します。`left_running` は、kill のコマンドを差し替えたテストで確かめます。
- **参考情報**: `internal/proc/proc.go` の `wait`、`internal/proc/groups_unix.go` の `elevatedKill`、`docs/ja/reference.md` の「終了のさせ方」、PR #61

## BL-110 svc_control の新しい操作と時間切れのうち未検証の範囲

### 概要と問題点

- **現状の事象**: BL-037 (PR #82) で加えた操作と時間切れのうち、自動テストで確かめたのは、Linux の `wait_sec` の時間切れ (`systemctl` を差し替えた試験)、`--user` の `daemon-reload` (CI の ubuntu-latest)、Windows の待ちの時間切れの判定 (`waitServiceState` の単体)、停止中のサービスへの `pause` の失敗 (Windows) です。Linux のシステム ユニットへの `mask`、`unmask`、`reset-failed` と、Windows の `pause` と `continue` の成功の経路 (管理者の権限と、一時停止を受け付けるサービスが要る)、実際のサービスでの時間切れ (`in_progress`) は確かめていません。
- **本来あるべき姿**: 各操作の成功と時間切れが、実機または CI で確かめられています。

### 経緯と見送り理由

- **摘出契機**: 261204-remediation-phase4 の BL-037 の作業 (CI の環境に、root で操作できるシステム ユニットと、一時停止を受け付けるサービスがない)。
- **今回の見送り理由**: CI と手元の環境では確かめられないため。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/tools/admin_linux.go` と `internal/tools/admin_windows.go` の `controlService`
- **放置した場合のリスク**: 確かめていない経路に不具合があっても気づけません。

### 推奨される対応策

- **恒久対応案**: Linux は試験用のユニットを `--user` で用意し、`mask`、`unmask`、`reset-failed` を CI で確かめます。Windows は管理者の実機で、一時停止を受け付けるサービス (例: `LanmanServer`) の `pause` と `continue` を確かめます。
- **参考情報**: PR #82、`internal/tools/admin_svc_linux_test.go`、`internal/tools/admin_svc_windows_test.go`

## BL-111 MCP とデータの公平な送信を実際の遅い SSH 経路で未検証

### 概要と問題点

- **現状の事象**: BL-026 (PR #83) の、送ったバイト数による公平な送信と、進まない書き込みの監視は、速度を抑えたパイプの試験 (`internal/channel/fair_test.go`) で確かめました。実際の遅い SSH 経路での、`transfer_push` とポート転送の共存と、30[s] を超える 1 つのメッセージの書き込みは確かめていません。race detector の下では、データの次のフレームを待つ時間 (1[ms]) に間に合わないことが多く、データの割合は約 8% に下がりました (試験の下限は 1/20)。
- **本来あるべき姿**: 実際の遅い経路で、転送中もポート転送と MCP の応答が止まらないことが確かめられています。

### 経緯と見送り理由

- **摘出契機**: 261204-remediation-phase4 の BL-026 の作業。
- **今回の見送り理由**: 帯域を絞った SSH の実機の環境がないため。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。

### 影響範囲とリスク

- **影響対象**: `internal/channel/channel.go` の書き込み側、`internal/channel/meter.go`、`internal/bridge/bridge.go` の `process`
- **放置した場合のリスク**: CPU の負荷が高い環境では、データの割合が公平な値より下がる場合があります。

### 推奨される対応策

- **恒久対応案**: 帯域を絞った経路 (例: `tc` で制限した SSH) で、大きな `transfer_push` の最中のポート転送の速度と MCP の応答時間を測ります。データの割合が下がる場合は、ストリームが次のフレームを書き込みの完了を待たずに積める形 (送信の先読み) を検討します。
- **参考情報**: PR #83、`internal/channel/fair_test.go`

## BL-112 remotedns のテストが手元の Windows で待ち受けに失敗することがある

### 概要と問題点

- **現状の事象**: 手元の Windows 11 で `go test ./...` を実行した際に、`internal/remotedns` の `TestStubUDPAnswers` と `TestStubTCPAndClose` が `listen tcp 127.0.0.1:<port>: bind: An attempt was made to access a socket in a way forbidden by its access permissions.` で失敗しました。再実行では成功しました。Windows の予約ポートの範囲 (除外ポートの範囲) に当たった可能性があります (推定)。
- **本来あるべき姿**: テストが環境に関わらず安定して成功します。

### 経緯と見送り理由

- **摘出契機**: 261204-remediation-phase4 の BL-026 の作業中の手元の実行 (Windows 11 Pro for Workstations、ビルド 26300)。
- **今回の見送り理由**: この案件の範囲外で、1 回の観測のため原因を特定していません。CI では観測していません。
- **継続作業での経緯と対処**: [261204-remediation-phase4-backlog.md](../past/261204-remediation-phase4-backlog.md) の同じ課題 ID から転記しました (それより前の経緯は転記元を参照)。この案件 (261205-remediation-phase5) では、範囲外 (LADR-001) のため対策していません。この案件の記録の PR #103 の CI (run 47528956632) で、windows-latest のランナーでも同じ事象 (`listen tcp 127.0.0.1:49819: bind: An attempt was made to access a socket in a way forbidden by its access permissions.`) で `TestStubUDPAnswers`、`TestStubTCPAndClose`、`TestStubLimit` が失敗し、失敗したジョブを再実行しました。

### 影響範囲とリスク

- **影響対象**: `internal/remotedns/stub_test.go`
- **放置した場合のリスク**: 手元の確認で、無関係な失敗が出ることがあります。

### 推奨される対応策

- **恒久対応案**: テストが選ぶポートの決め方 (空きポートを調べてから待ち受け直す手順など) を確かめ、ポート 0 で直接待ち受ける形にします。
- **参考情報**: `internal/remotedns/stub_test.go:101`、`internal/remotedns/stub_test.go:155`

## BL-113 ポート転送の宛先の拒否の規則がない

### 概要と問題点

- **現状の事象**: bridge の HTTP プロキシには、許可の規則 (`--proxy-allow-host`) と拒否の規則 (`--proxy-deny-host`) があります。ポート転送には、許可の規則 (BL-059 の後の名前で `--forward-local-allow-host`、`--forward-remote-allow-host`) だけがあります (`internal/bridge/bridge.go`)。
- **本来あるべき姿**: 未定 (整理の段階で詳細化します)。

### 経緯と見送り理由

- **摘出契機**: この案件の BL-059 の調査 (Q-021 の作成時)。確認方法は読解です。
- **今回の見送り理由**: 機能の追加で、この案件の範囲 (構成の整理) の外のため。
- **継続作業での経緯と対処**: なし (未着手)

## BL-114 出力の truncated の意味がツールによって違う

### 概要と問題点

- **現状の事象**: `fs_read` の `truncated` は、要求した長さがサーバーの上限で削られたこと、または変換後の大きさが上限に達したことを示します (`internal/tools/files.go:441-446`、`:466`)。`net_exchange` の `truncated` は、受信が要求の `max_bytes` に達したことを示します (`internal/tools/net_exchange.go:115`)。`search_grep`、`proc_list`、`svc_list` などは、件数の上限で一覧を切ったことを示します。
- **本来あるべき姿**: 未定 (整理の段階で詳細化します)。

### 経緯と見送り理由

- **摘出契機**: この案件の BL-060 の調査 (上限の手書きの確認時)。確認方法は読解です。
- **今回の見送り理由**: 対策元の BL-060 の記載の外で、出力の意味の変更になるため。
- **継続作業での経緯と対処**: なし (未着手)

## BL-115 文書のリンクの検査が CI にない

### 概要と問題点

- **現状の事象**: 文書のアンカーと相対リンクの切れを確かめる検査が CI にありません。この案件の BL-088 の調査で、GitHub の見出しの規則に合わないアンカーが 2 つ見つかりました。
- **本来あるべき姿**: 未定 (整理の段階で詳細化します)。

### 経緯と見送り理由

- **摘出契機**: この案件の BL-088 の調査 (Q-040 の作成時)。
- **今回の見送り理由**: CI の機能の追加で、この案件の範囲の外のため。
- **継続作業での経緯と対処**: なし (未着手)

## BL-116 TestMCPAndDataShareTheLink が race の下で間欠的に失敗する

### 概要と問題点

- **現状の事象**: `internal/channel/fair_test.go` の `TestMCPAndDataShareTheLink` が、ubuntu の `go test -race ./...` で失敗しました (PR #92 の CI、run 47456082181)。3 秒間に送ったバイト数 8085008 のうち、ストリームのデータが 360448 で、race のときの下限 (全体の 1/20 = 404250) を下回りました。PR #92 は文書だけの変更で、同じ CI の macOS と Windows、ほかの PR の ubuntu では成功しています。BL-061 の PR #94 の CI (run 47466444399) でも、ubuntu の race で同じテストが失敗しました (8236983 バイトのうちストリームのデータが 180224)。PR #94 は `internal/channel` を変更していません。BL-056 の PR #96 の CI (run 47473084894 の再実行) でも、ubuntu の race で失敗しました (9155308 バイトのうちストリームのデータが 327680)。BL-059 の PR #99 の CI (run 47494204931) でも、ubuntu の race で失敗しました (7800933 バイトのうち 344064)。BL-058 の PR #100 の CI (run 47496461654) でも、ubuntu の race で失敗しました (7822864 バイトのうち 360448)。文書だけを変えた BL-085 の PR #101 の CI (run 47524871271) でも、ubuntu の race で失敗しました (9308568 バイトのうち 393216)。同じ run の失敗したジョブの再実行も 2 回続けて失敗しました (8937026 バイトのうち 360448、8718230 バイトのうち 278528)。しきい値は race の実行で書き込み全体の 1/20 で、実測は 1/22〜1/31 でした。この案件では 4 本の PR で再発しており、コードの変更と関係なく起きます。
- **本来あるべき姿**: race の実行では、goroutine の遅れが実行ごとに大きく揺れるため、公平性の比率を検査しません。データが流れ続けること (フロー制御の 1 ウィンドウを超える量) だけを確かめ、比率 (1/5) は race なしの実行で確かめます。race なしの実行では失敗していないため、公平な送信の偏りではないと判断しました。

### 経緯と見送り理由

- **摘出契機**: この案件の BL-083 の PR #92 の CI。確認方法は CI のログです。
- **今回の見送り理由**: 当初は、この案件の範囲 (構成の整理と文書の修正) の外として、変更と無関係な失敗のジョブを再実行しました。PR #101 で 3 回続けて失敗したため、ユーザーの判断 (Q-046) により、この案件で対処しました。
- **継続作業での経緯と対処**: PR #102 で `fair_test.go` の race のしきい値を変えました。同じ PR で、BL-058 で加えた `TestConnectionEvents` がイベントの順序に依存して ubuntu で失敗したため、順序によらない比較に直しました。PR #102 と、その後の PR #101 の CI はすべて成功しました。

状態: 対応済み

## BL-117 プロジェクトの名前を backscratcher-mcp に変える

### 概要と問題点

- **現状の事象**: プロジェクトの名前は `remote-hands-mcp` です。名前は、リポジトリ名、Go のモジュール パス (`github.com/hondarer/remote-hands-mcp`)、実行ファイル名 (`remote-hands`)、環境変数 (`REMOTE_HANDS_*`)、スキル名 (`remote-hands-*`)、MCP サーバーの登録名、既定の保存先 (`~/.local/state/remote-hands/` など)、文書、リリースの成果物に現れます (読解による概観で、網羅的な調査はしていません)。
- **本来あるべき姿**: ユーザーは、名前を `backscratcher-mcp` に変えたいと考えています。どこまでの名前を変えるか (リポジトリ名とモジュール パスだけか、実行ファイル名、環境変数、スキル名、保存先まで含めるか) と、新しい実行ファイル名などは未定です (整理の段階で詳細化します)。

### 経緯と見送り理由

- **摘出契機**: この案件の BL-061 の作業中に受けた、ユーザーの依頼「`backscratcher-mcp` に改名したいと考えている。backlog に記録しておいてください。」(2026-12-05)。
- **今回の見送り理由**: この案件の範囲 (構成の整理 7 件と文書の修正 9 件) の外で、利用者に見える名前を広く変えるため、方針の決定が要ります。この案件で変える名前 (BL-056、BL-059、BL-060) と重なるため、この案件の完了後に扱うほうが変更の衝突が少なくなります。
- **継続作業での経緯と対処**: なし (未着手)

## BL-118 TestWindowUpdatesAreCoalesced が race の下で間欠的に失敗する

### 概要と問題点

- **現状の事象**: `internal/channel/control_test.go` の `TestWindowUpdatesAreCoalesced` が、ubuntu の `go test -race ./...` で失敗しました (BL-056 の PR #96 の CI、run 47473084894)。1024 個のデータ フレームに対して window フレームが 1024 個で、まとめられていませんでした。同じ CI のほかのジョブでは、1024 個に対して 261 個で成功しています。PR #96 は `internal/channel` を変更していません。
- **本来あるべき姿**: 未定 (整理の段階で詳細化します)。テストの条件が race detector の遅さに対して厳しすぎるのか、window の更新をまとめる処理に偏りがあるのかを切り分けます。

### 経緯と見送り理由

- **摘出契機**: この案件の BL-056 の PR #96 の CI。確認方法は CI のログです。
- **今回の見送り理由**: この案件の範囲 (構成の整理と文書の修正) の外のため。BL-116 と同じく、変更と無関係な失敗として、失敗したジョブを再実行しました。
- **継続作業での経緯と対処**: なし (未着手)
