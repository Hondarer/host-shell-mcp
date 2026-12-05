<!--
生成元: agree-before-implement スキル
文書種別: 最終仕様 (design)
最終更新日時: 2026-12-04 17:38:31 JST
最終更新エージェント: claude code / セッション ID: session_01KJc53UEPtP1wYgwi5Bc6WA
稼働 OS: Windows
上流文書: 261204-remediation-phase4-overview.md (全体管理文書)、261204-remediation-phase4-discussion.md (検討用 Markdown)、261204-remediation-phase4-lightadr.md (簡易 ADR)、261204-remediation-phase3-backlog.md (対策元の残課題一覧)。いずれも削除されている場合があります。
下流文書: 261204-remediation-phase4-backlog.md (この案件の残課題一覧)。未作成の場合や、削除されている場合があります。
再開手順: このファイルを開いたエージェントは、作業の前に agree-before-implement スキルを読み込んでください。全体管理文書の作業 WBS の `← **CURRENT**` の項目から再開します。この最終仕様は、第 2 ゲートで承認を受けるまで、対象成果物の変更の根拠にしないでください。承認後は、「作業の進め方」の順序と、各課題の仕様に従って実施します。最終更新エージェントのセッション情報や稼働 OS・最終更新日時が参照可能であれば再開時のコンテキストや環境差分の把握に利用し、別エージェントや別環境・別 OS からの引き継ぎ、担当変更によりセッションが見つからない場合も異常とせず、文書の記載から継続してください。
-->

# 261204 残課題対策 第 4 期 最終仕様

## 目的と範囲

前案件の残課題一覧 (68 件) のうち、中優先度の不具合 6 件 (BL-026、BL-027、BL-034、BL-035、BL-036、BL-037) と、低優先度の小規模な不具合 6 件 (BL-028、BL-041、BL-042、BL-043、BL-044、BL-107) の計 12 件を、回帰テストと文書の更新を付けて対策します。範囲外の 56 件は、この案件の残課題一覧へ転記します。

各課題の方針は、理想の最終形を優先し、既存の呼び出し方やファイルの形式との互換性は維持せず、最終製品の構成が美しい状態を保つ基準で定めています。構成の美しさは、同じ仕組みを 1 か所で持つこと、名前と意味をほかのツールや OS とそろえること、部品の責務を分けることで判断し、作業の手間や変更量は判断の理由にしません。

利用者から見て互換性のない変更は、次のとおりです。

- `net_request_http` の `body_bytes` は、本文全体の大きさが分かる場合だけ返します。`save_to` は、2xx 以外の応答でエラーになります (BL-035)。
- `svc_control` の時間切れは、Windows でもエラーではなく、`in_progress: true` の結果になります (BL-037)。
- `remote-hands call` は、スキーマに合わない引数を、ツールを呼ばずに終了コード 2 で拒否します (BL-041)。
- 接続中のセッションへの `call` と `tools` は、待たずに終了コード 3 で失敗します (BL-027)。
- 新版の `bridge` は、`fs_stat` が `follow` に対応しない旧版の接続先では、転送を有効にしたままでは起動しません (`--no-transfer` なら起動できます。BL-107)。

> [!NOTE]
> この仕様の行番号と関数名は、読み取りによる調査に基づきます。各課題の実装の前に、対象のコードを読み直します。不具合の課題は、回帰テストを先に書き、修正前の実装で失敗することを確かめてから修正します。Linux と macOS に固有の動作は、テストだけを `main` に載せた一時的な draft PR で修正前の失敗を確かめます。実装がこの仕様と合わない場合は、書き込みを止めて、ユーザーに確認します。

## 作業の進め方

### ブランチとマージ

- 課題ごとに、`main` から `fix/bl-NNN-<要点>` のブランチを作り、1 ブランチで 1 課題、1 コミットとします。
- 課題は 1 件ずつ、次の順序で進めます。前の課題のマージが完了してから、次のブランチを更新後の `main` から作ります。作業 WBS の小項目は、着手の直前に実施中にします。
- 各ブランチは、`gh pr create` で PR を作り、CI (`ci.yml`) の全ジョブが成功した後、`gh pr merge --merge --delete-branch` でマージ コミットを作り、ブランチを削除します。この一連の作業は、エージェントが行います。
- CI が失敗した場合は、同じブランチで修正して再度 push します。変更と無関係な既知の不安定なテスト (BL-108 の `TestNegotiationRules` など) による失敗に限り、失敗したジョブを再実行します。原因が仕様の判断を要する場合は、作業を止めて、ユーザーに確認します。
- 検討文書 (`docs/prompts/current/` の `261204-remediation-phase4-*`) と対策元の一覧の更新は、全課題のマージの後に `docs/remediation-phase4-records` のブランチで 1 回だけコミットし、同じ方法でマージします。

### 課題の順序

接続先の小さな変更から進め、同じパッケージを変更する課題を続け、変更の大きい多重化チャネル (BL-026) を最後に置きます。

| 順 | 課題 | ブランチ | 主な変更先 |
| --- | --- | --- | --- |
| 1 | BL-107 | `fix/bl-107-remote-link-roots` | `internal/tools/files.go`、`internal/bridge/transfer.go` |
| 2 | BL-042 | `fix/bl-042-until-range` | `internal/tools/exec.go` |
| 3 | BL-043 | `fix/bl-043-atomic-owner-mode` | `internal/tools/atomic*.go` |
| 4 | BL-044 | `fix/bl-044-windows-tree-pids` | `internal/proc/proc_windows.go`、`internal/tools/admin_windows.go` |
| 5 | BL-041 | `fix/bl-041-call-schema` | `internal/cli`、`go.mod` |
| 6 | BL-028 | `fix/bl-028-session-lock` | `internal/session` |
| 7 | BL-027 | `fix/bl-027-connecting-session` | `internal/session`、`internal/cli` |
| 8 | BL-034 | `fix/bl-034-fsops-cancel-space` | `internal/tools/fsops.go` |
| 9 | BL-035 | `fix/bl-035-http-body` | `internal/tools/net_http.go` |
| 10 | BL-036 | `fix/bl-036-log-scan` | `internal/tools/admin*.go` |
| 11 | BL-037 | `fix/bl-037-svc-wait-actions` | `internal/tools/admin*.go` |
| 12 | BL-026 | `fix/bl-026-fair-writer` | `internal/channel`、`internal/bridge`、`cmd/remote-hands` |

Table: 課題の順序

### 各課題に共通の要件

- 動作や仕様を変える課題は、`docs/ja/` を先に編集し、同じコミットで `docs/en/` へ反映します。ツールのヘルプ (`internal/tools/help/*.md`) とスキーマの説明 (`jsonschema` タグ)、スキルの `SKILL.md` も、実装と同じコミットで更新します。
- 文書には、現在の最終的な仕様、検証状況 (検証済 / 未検証、方法と環境)、制限だけを書きます。作業の日付や経緯、以前の動作は書きません。
- ファイルは、UTF-8、BOM なし、LF で書きます。ビルドの確認には `go build ./...` または `go vet ./...` を使います。
- 各課題のコミットの前に、`go vet ./...` (Windows、Linux、macOS 向け)、`gofmt -l cmd internal`、`go test ./...` を実行します (Windows)。
- 多重化チャネルの通信の形式 (フレームの種類、チャネルの版、機能の名前) は変えません。新版と旧版の `remote-hands` は、どの組み合わせでも接続できます。

## 課題ごとの仕様

### BL-107 接続先のパスがリンクの場合の転送

- `fs_stat` の入力に `follow` (真偽値、既定は偽) を加えます。真の場合は `os.Stat` でリンクをたどった先の情報を返します (`stat -L` と同じ)。`link_target` は、`follow` によらず、パスがシンボリック リンクの場合に返します。
- bridge の `remoteStat` は、`follow: true` で `fs_stat` を呼びます。bridge の起動時の確認 (`transfer.init`) で、接続先の `fs_stat` の入力スキーマに `follow` がなければ、必要なツールがない場合と同じく、接続先の更新が必要という理由で起動を止めます (`--no-transfer` なら起動できます)。転送の処理には、旧版のための分岐を置きません (Q-020)。
- `transfer_pull` の `remote_path` と `transfer_push` の `remote_path` が接続先でディレクトリへのリンクの場合、リンク先のディレクトリを転送します (`fs_manifest` は前案件で起点のリンクをたどるようになっています)。
- テスト: bridge のテストで、接続先側のパスをディレクトリへのリンク (Unix はシンボリック リンク、Windows はジャンクション) にして、`transfer_pull` と `transfer_push` が成功することを確かめます。`fs_stat` の `follow` の単体のテストと、`follow` に対応しない接続先で bridge が理由を示して起動を止めるテストを加えます。
- 文書: `docs/ja/reference.md` (と英語版) の `fs_stat` と転送の節、`help/files.md`、`help/transfer.md`。

### BL-042 job の until の照合の範囲

- `waitForOutput` の照合は、`offset` からリングに残っている出力の全体を読みます (1[MiB] の固定の上限をなくし、リングの大きさを上限にします)。
- テスト: `--max-output` を大きくした構成で、リングの 1[MiB] より後ろに現れる文字列を `until` で待ち、一致することを確かめます (修正前は時間切れ)。
- 文書: `help/jobs.md` に、`until` がリングに残る出力全体を照合することを書きます。

### BL-043 atomic の書き込みの所有者と権限

- 一時ファイルを、`os.CreateTemp` (権限 0600) と `Chmod` ではなく、`O_CREATE|O_EXCL` と目的の権限で作ります。新規作成は `perm` (既定 0644) を渡し、umask は OS が適用します。既存のファイルの置き換えは、元のファイルの権限を渡したうえで、umask で欠けた分を `Chmod` で戻します。
- 既存のファイルの置き換えでは、一時ファイルの実際の所有者とグループを `Stat` で確かめ、元のファイルと違えば `Chown` で合わせます (setgid のディレクトリで、グループが変わらないようにします)。合わせられない場合は、今までどおり「cannot keep the owner」で失敗します。
- テスト (Unix): umask 022 と 077 で、`atomic` の有無による新規作成の権限が同じになることを確かめます。setgid のディレクトリで、元と違うグループのファイルを `atomic` で置き換え、グループが保たれることを確かめます (利用者が 2 つ以上のグループに属する場合だけ実行し、属さない場合はスキップします)。
- 文書: `docs/ja/reference.md` (と英語版) の `atomic` の説明。

### BL-044 Windows の proc_kill の tree の結果

- `internal/proc` の Windows のツリーの終了 (`SignalGroup` の `kill`) を、終了させた PID の一覧を返す関数 (`KillTree(pid) ([]int, error)`) にまとめ、`SignalGroup` もそれを使います。子孫の判定 (作成時刻による PID の再利用の防止) は、今までどおりです。
- Windows の `proc_kill` の `tree: true` は、`KillTree` が返したすべての PID を `signaled` に返します。
- テスト (Windows): 子と孫を持つプロセスを `proc_kill` の `tree: true` で終了させ、`signaled` に 3 つの PID が含まれることを確かめます (修正前は根の PID だけ)。
- 文書: `docs/ja/reference.md` (と英語版) の `proc_kill` の `signaled` の説明から、OS による違いの記述をなくします。

### BL-041 call の引数の検査

- `remote-hands call` は、統合した引数 (`--json` と `KEY=VALUE`) を、ツールの入力スキーマ全体で検査します。検査器は、MCP の Go SDK がサーバー側で使う `github.com/google/jsonschema-go` です (間接依存から直接依存にします)。スキーマの既定値は適用しません (適用はサーバーが行います)。
- 検査に失敗したら、ツールを呼ばずに、検査器のメッセージを標準エラーに出し、終了コード 2 で終わります。
- `--json` のオブジェクトは、`UseNumber` で数値を値のとおりに読み、送信の前に整数として表せる値は整数にします。
- テスト: 必須の引数がない場合、`--json` で型が違う場合、`--json` に未知のキーがある場合に、ツールを呼ばずに終了コード 2 になることを確かめます (修正前は 1)。9007199254740993 が値のとおりに渡ることを確かめます。
- 文書: `docs/ja/cli-without-mcp.md` と `reference.md` (と英語版) の `call` の検査と終了コードの説明、`remote-hands-cli` スキルの `SKILL.md`。

### BL-028 同じ名前のセッションの同時開始の排他

- `session start` (`serve`) は、既存のセッションへの接続の試行の前に、セッションのディレクトリの `NAME.lock` に排他ロックを取り、セッションの終了まで保持します。Unix は `flock(LOCK_EX|LOCK_NB)`、Windows は `LockFileEx(LOCKFILE_EXCLUSIVE_LOCK|LOCKFILE_FAIL_IMMEDIATELY)` を使います (`golang.org/x/sys`)。
- ロックを取れない場合は、「session "NAME" is already running」で終わります。ロックはプロセスの終了で OS が解放するため、異常終了の後に消す処理は要りません。ロックのファイル自体は削除しません。
- テスト: 同じ名前の `serve` を 2 つ同時に始め、1 つだけが待ち受け、もう 1 つが「already running」で終わることを確かめます。
- 文書: `docs/ja/cli-without-mcp.md` (と英語版) の、セッションのディレクトリのファイルの説明に `NAME.lock` を加えます。

### BL-027 接続中のセッションの停止と呼び出し

- `serve` は、停止の要求 (`session stop`、アイドルの終了) を受けたら、セッションのコンテキストを取り消します。接続中 (`bridge.Open` の途中) でも、接続を取り消して終わります。
- `session start` に `--connect-timeout DURATION` (既定 60[s]、`0` で無制限) を加えます。前景と `--detach` の両方に適用し、時間内に接続できなければ、「session "NAME" did not connect within DURATION」で終わります。`--detach` の親は、子の状態ファイルからこの終了を検知して、同じ文面で終わります。
- 接続中のセッションに MCP の接続が来た場合、セッションは待たずに、`initialize` の要求に「session is connecting」の JSON-RPC のエラーを返して接続を閉じます。`call` と `tools` は、このエラーを終了コード 3 にします。
- テスト: 応答しない接続先のコマンド (`sleep`) で、`session stop` が接続中のセッションを止めること (修正前は 30[s] で失敗)、`--connect-timeout 1s` で終わること、接続中の `call` が終了コード 3 で直ちに終わることを確かめます。
- 文書: `docs/ja/cli-without-mcp.md` と `reference.md` (と英語版) の `session start` のオプション、状態、終了コード。`remote-hands-cli` スキルの `SKILL.md`。

### BL-034 ファイル操作の取り消しと空き容量

- `fs_copy`、`fs_move`、`fs_remove` は、ツールのコンテキストを受け取ります。コピーはファイルの間と、ファイルの書き込みの途中 (一定の大きさごと) で取り消しを確かめます。`fs_remove` の再帰の削除は、項目ごとに確かめます。
- `fs_copy` と、ファイル システムをまたぐ `fs_move` は、コピーの前にコピー元の合計の大きさを数え、`checkSpace` (コピー先の空き容量) で足りなければ、書かずに失敗します。
- コピーが取り消しや失敗で途中で終わった場合は、この呼び出しで新しく作ったファイルとディレクトリを、作った順の逆に削除します。`overwrite` で既存のファイルを置き換えるときは、同じディレクトリの一時ファイルに書いてから名前を変えるため、名前を変える前に止まった場合は元のファイルが残ります。
- ファイル システムをまたぐ `fs_move` は、コピーが完了した後のコピー元の削除では取り消しを確かめません (コピー先とコピー元の両方が欠けた状態を作らないためです)。`fs_remove` の取り消しは、それまでに削除した項目を戻しません。
- テスト: 大きなファイルの `fs_copy` を取り消し、呼び出しが直ちに終わり、コピー先に何も残らないことを確かめます (修正前は最後まで続く)。空き容量を超える大きさを示すため、空き容量の取得をテストで差し替え、書かずに失敗することを確かめます。既存のファイルの置き換えの途中で取り消し、元のファイルが残ることを確かめます。
- 文書: `docs/ja/reference.md` (と英語版) の `fs_copy`、`fs_move`、`fs_remove`、`help/files.md`。

### BL-035 net_request_http の応答本文

- 本文が出力の上限 (`max_bytes`) を超える場合は、上限で受信をやめ、`body_truncated: true` を返します。`body_bytes` は、`Content-Length` が分かる場合だけ、その値を返します (分からない場合は省略します)。
- タイムアウトまでに受信した本文は、出力の新しいフィールド `timed_out: true` とともに返します (状態行とヘッダーを受け取る前のタイムアウトは、今までどおりエラーです)。
- `save_to` は、保存先と同じディレクトリの一時ファイルに書き、完了してから名前を変えます。途中で失敗した場合は、一時ファイルを削除し、保存先は元のままです。
- `save_to` を指定した要求に 2xx 以外の応答が返った場合は、保存せず、「HTTP <状態コード>: not saved to <path>」と本文の先頭 (出力の上限まで) を含めたエラーにします。
- テスト (`httptest`): 上限を大きく超える本文で受信が上限で止まること、`Content-Length` の有無での `body_bytes`、流れ続ける応答のタイムアウトで受信済みの本文が返ること、404 の応答で既存のファイルが変わらずエラーになること (修正前はエラー ページで上書き)、途中で切れた応答で保存先が元のままであることを確かめます。
- 文書: `docs/ja/reference.md` (と英語版) の `net_request_http`、`help/network.md`。

### BL-036 log_query の grep の走査の範囲

- `grep` を指定した `log_query` は、新しい側から 1000 件ずつさかのぼって読み、Go で照合します。`lines` 件の一致が得られるか、`since` (省略時はログの先頭) に達したら止めます。
    - Linux: `journalctl --reverse -o json -n 1000` で読み、2 回目以降は、直前に読んだ最も古い項目の `__CURSOR` を `--cursor` に渡して続けます (その項目は除きます)。
    - Windows: `wevtutil qe /rd:true /c:1000` で読み、2 回目以降は、直前に読んだ最も古い項目より小さい `EventRecordID` を XPath の条件に加えて続けます。
- `log_query` に `timeout_sec` (既定は `--timeout`、上限は `--max-timeout`) を加えます。時間内に走査を終えられなかった場合は、そこまでの一致と、`incomplete: true` を返します。出力には、走査した件数 `scanned` を常に返します。
- `grep` を指定しない場合は、今までどおり `lines` 件だけを読みます。
- テスト: Linux (CI の ubuntu-latest の journal) で、`logger` で書いた一意の印の後に多数の項目を書き、`grep` で印を探して見つかることを確かめます (修正前は新しい側の一部だけを見るため見つからない)。Windows では、`eventcreate` で書いたイベントについて同じことを確かめます。`timeout_sec` を小さくして、`incomplete` が返ることを確かめます。
- 文書: `docs/ja/reference.md` (と英語版) の `log_query`、`help/admin.md`。

### BL-037 管理ツールの待ち時間と操作

- `svc_control` の `wait_sec` (既定 30[s]、上限は `--max-timeout`) を、Linux でも受け付けます。Linux は、`systemctl <action>` をこの時間を上限に実行します。
- 時間切れは、両 OS とも失敗にせず、結果に `in_progress: true` と、その時点の状態 (`svc_status` と同じ内容) を返します。Linux の `systemctl` は時間切れで終了させますが、systemd は操作を続けます。
- `svc_control` の操作に、Linux の `daemon-reload` (`name` なしで呼べ、`name` を指定した場合は誤り)、`mask`、`unmask`、`reset-failed` と、Windows の `pause`、`continue` (`Paused`、`Running` になるまで `wait_sec` 待つ) を加えます。OS に合わない操作は、使える操作を示すエラーにします。
- 管理ツールの実行 (`runTool`) は、呼び出しごとの待ち時間を受け取ります。待ち時間を持たない管理ツールは、今までどおり `--timeout` を使います。
- テスト: Linux の `svc_control` の時間切れは、`systemctl` を差し替えたテスト (待ち続けるスクリプトを前に置いた `PATH`) で、`in_progress: true` が返ることを確かめます。`daemon-reload` は、`--user` で実行できることを CI で確かめます。Windows は、`pause` と `continue` を受け付けない停止中のサービスへのエラーと、時間切れの結果の形を確かめます。
- 文書: `docs/ja/reference.md` (と英語版) の `svc_control`、`help/admin.md`、`help/windows.md`。

### BL-026 MCP のメッセージとデータの送信

#### 書き込みの数え方

- 多重化チャネルの下の接続への書き込みを包む `io.Writer` (`channel.Meter`) を加えます。受け取った書き込みを 64[KiB] ごとに分けて下へ渡し、書き込んだバイト数と、最後に進んだ時刻を記録します。
- 接続先は、標準出力をこの包みで包み、`mcp.IOTransport` で接続します (`StdioTransport` の代わり)。bridge は、`bridge.Command` が返す転送を、SDK の `CommandTransport` から、子プロセスの標準入力をこの包みで包む独自の転送に変えます。子プロセスの終了の手順 (標準入力を閉じ、待ち、終了させる) は、SDK と同じにします。
- `channel.Options` に、この包みを渡すフィールドを加えます。包みがない場合 (テストの接続など) は、書き込み 1 回を 1 つの進みとして扱います。

#### 送信の順序

- 書き込み側は、制御フレームを最優先に送ります (今までどおり)。
- それ以外は、MCP のメッセージ (優先キュー) とデータ (window とストリームのデータ) の 2 つの列とし、両方に送るものがあるときは、それぞれが送ったバイト数 (包みで数えた値) の差が小さくなる方から送ります (バイト数による公平な順番)。片方だけに送るものがあるときは、そのまま送ります。
- window はデータの列の先頭に置きます (受信を止めないため)。

#### 書き込みの監視

- 1 つのメッセージの書き込みが 30[s] で終わらないと閉じる監視をやめ、書き込みの途中で 30[s] の間、包みの記録が進まない場合に、セッションを閉じます。

#### テスト

- 遅い下の接続 (書き込みを一定の速さに抑えた `io.Writer`) で、MCP の大きなメッセージを 4 並列で送り続けながら、ストリームのデータが一定の割合で届くことを確かめます (修正前は 0[B])。
- 30[s] を超える書き込みでも、進み続けていればセッションが閉じないこと、止まった書き込みでは閉じることを、監視の時間を短くしたテストで確かめます。
- 既存の制御フレームと window のテスト (`control_test.go`) が成功することを確かめます。

#### 文書

- `docs/ja/port-forward.md` (と英語版) の、ファイル転送との共存と、遅い回線の扱い。`docs/ja/development.md` の多重化チャネルの送信の規則。

## 範囲外と残課題

- 対策元の 68 件のうち、範囲外の 56 件は、この案件の残課題一覧 (`261204-remediation-phase4-backlog.md`) へ転記します。
- 作業中に判明した事項と、CI で確かめられなかった範囲は、同じ残課題一覧に記録します。

## 全体の受入条件

- 12 本の PR がすべてマージされ、課題のブランチと一時的な PR のブランチが削除されている。
- 各課題のテストが、修正前の実装で失敗し (確かめ方は課題ごとに記録する)、修正後に成功する。CI の全ジョブが成功する。
- 変更した文書に、CI で確かめた後も「未検証」のまま残る記載がない (CI で確かめられない範囲を除く)。
- 対策元の一覧の 12 件の状態と対処が記録され、範囲外の 56 件が、この案件の残課題一覧へ転記されている。
