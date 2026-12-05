<!--
生成元: agree-before-implement スキル
文書種別: 最終仕様 (design)
最終更新日時: 2026-12-05 12:44:26 JST
最終更新エージェント: claude code / セッション ID: session_01KJc53TghejTcdM2Hgr8NEL
稼働 OS: Windows
上流文書: 261205-remediation-phase5-overview.md (全体管理文書)、261205-remediation-phase5-discussion.md (検討用 Markdown)、261205-remediation-phase5-lightadr.md (簡易 ADR)、../past/261204-remediation-phase4-backlog.md (対策元の残課題一覧)。いずれも削除されている場合があります。
下流文書: 261205-remediation-phase5-backlog.md (この案件の残課題一覧)。未作成の場合や、削除されている場合があります。
再開手順: このファイルを開いたエージェントは、作業の前に agree-before-implement スキルを読み込んでください。全体管理文書の作業 WBS の `← **CURRENT**` の項目から再開します。この最終仕様は、第 2 ゲートで承認を受けるまで、対象成果物の変更の根拠にしないでください。承認後は、「作業の進め方」の順序と、各課題の仕様に従って実施します。最終更新エージェントのセッション情報や稼働 OS・最終更新日時が参照可能であれば再開時のコンテキストや環境差分の把握に利用し、別エージェントや別環境・別 OS からの引き継ぎ、担当変更によりセッションが見つからない場合も異常とせず、文書の記載から継続してください。
-->

# 261205 残課題対策 第 5 期 最終仕様

## 目的と範囲

前案件の残課題一覧 (59 件) のうち、Go のコードの構成の整理 7 件 (BL-055、BL-056、BL-057、BL-058、BL-059、BL-060、BL-061) と、判断の要らない文書の修正 9 件 (BL-081、BL-082、BL-083、BL-084、BL-085、BL-086、BL-087、BL-088、BL-092) の計 16 件を対策します。範囲外の 43 件は、この案件の残課題一覧へ転記します。

各課題の方針は、理想の最終形を優先し、既存の呼び出し方やファイルの形式との互換性は維持せず、最終製品の構成が美しい状態を保つ基準で定めています。構成の美しさは、同じ仕組みを 1 か所で持つこと、名前と意味をほかのツールや OS とそろえること、部品の責務を分けることで判断し、作業の手間や変更量は判断の理由にしません。古い名前を別名として残すことはしません。

利用者から見て互換性のない変更は、次のとおりです。

- CLI の終了コードを全サブコマンドで 0、1、2、4、5 にそろえます。セッションがない場合は 3 から 4 に、割り込みは 130 から 5 に変わります。ヘルプの出力先と、セッションを選ぶオプション (`session` の子コマンドの `--name` は `--session`) も変わります (BL-056)。
- bridge と接続先のオプション名が変わります (`--forward-allow-local` は `--forward-local-allow-host`、`--allow-forward-local` は `--permit-forward-local` など)。`sys_get_info` と `forward_status` の出力のフィールド名も変わります (BL-059)。
- ツールの引数と出力の名前が変わります。文字コードは `*_charset`、バイト列の表し方は `<対象のフィールド>_encoding`、上限は `max_<単位>` にそろえます。`net_request_http` の出力の応答本文は `response_body` になります (BL-060)。
- `proxy_status` は、1 つの接続について 1 つのイベントだけを返し、「destination allowed」を返しません。`forward_status` と `proxy_status` のイベントは同じ形になり、`connection_id` と `side` を常に持ちます (BL-058)。
- 新版の `bridge` は、`fs_stat` の `missing_ok` と、`fs_read` と `fs_write` の新しい引数名を持たない旧版の接続先では、転送を有効にしたままでは起動しません (`--no-transfer` なら起動できます。BL-055、BL-060)。
- Windows の ssh-pass は、保存先のディレクトリと保存ファイルが本人限定でない場合に、読み取りを拒否します (BL-057)。

> [!NOTE]
> この仕様の行番号と関数名は、読み取りによる調査に基づきます (`main` の `d4fa6d8`)。各課題の実装の前に、対象のコードを読み直します。実装がこの仕様と合わない場合は、書き込みを止めて、ユーザーに確認します。

## 作業の進め方

### ブランチとマージ

- 課題ごとに、`main` から、コードの課題は `refactor/bl-NNN-<要点>`、文書の課題は `docs/bl-NNN-<要点>` のブランチを作り、1 ブランチで 1 課題、1 コミットとします。
- 課題は 1 件ずつ、次の順序で進めます。前の課題のマージが完了してから、次のブランチを更新後の `main` から作ります。作業 WBS の小項目は、着手の直前に実施中にします。
- 各ブランチは、`gh pr create` で PR を作り、CI (`ci.yml`) の全ジョブが成功した後、`gh pr merge --merge --delete-branch` でマージ コミットを作り、ブランチを削除します。この一連の作業は、エージェントが行います。
- CI が失敗した場合は、同じブランチで修正して再度 push します。変更と無関係な既知の不安定なテスト (BL-108 の `TestNegotiationRules` など) による失敗に限り、失敗したジョブを再実行します。原因が仕様の判断を要する場合は、作業を止めて、ユーザーに確認します。
- 検討文書 (`docs/prompts/current/` の `261205-remediation-phase5-*`) と対策元の一覧の更新は、全課題のマージの後に `docs/remediation-phase5-records` のブランチで 1 回だけコミットし、同じ方法でマージします。

### 課題の順序

文書だけの課題を先に進め、コードの課題は、ほかの課題が使う部品 (`proc`、`ownerdir`、`term`) から始めます。名前を変える課題 (BL-060、BL-059) を、接続のイベントの共通化 (BL-058) の前に置き、BL-058 が新しい名前の上で型をまとめられるようにします。開発ガイドのソース構成を直す BL-085 は、構成が確定した最後に置きます。

| 順 | 課題 | ブランチ | 主な変更先 |
| --- | --- | --- | --- |
| 1 | BL-081 | `docs/bl-081-windows-kill` | `docs/*/reference.md`、`development.md`、`user-guide.md`、`internal/tools/help/windows.md` |
| 2 | BL-088 | `docs/bl-088-anchors` | `docs/ja/remote-dns.md`、`coding-agents.md`、`reference.md` |
| 3 | BL-092 | `docs/bl-092-skill-docs` | `.agents/skills/*/SKILL.md` |
| 4 | BL-086 | `docs/bl-086-output-sizes` | `docs/*/reference.md`、`code-server.md`、`.agents/skills/remote-hands-code-server/` |
| 5 | BL-087 | `docs/bl-087-ja-en` | `docs/ja/`、`docs/en/`、`README.md` |
| 6 | BL-082 | `docs/bl-082-audit-kinds` | `docs/*/reference.md` |
| 7 | BL-083 | `docs/bl-083-session-json` | `docs/*/reference.md`、`cli-without-mcp.md`、`remote-hands-cli` の `SKILL.md` |
| 8 | BL-084 | `docs/bl-084-help-tools` | `internal/tools/help/overview.md`、`internal/tools/tools.go` |
| 9 | BL-061 | `refactor/bl-061-proc-shells` | `internal/proc`、`internal/config`、`internal/tools`、`internal/policy`、手元側の起動の 5 か所 |
| 10 | BL-057 | `refactor/bl-057-ownerdir-term` | `internal/ownerdir`、新しい `internal/term`、`internal/sshpass`、`internal/routeproxy`、`internal/session` |
| 11 | BL-056 | `refactor/bl-056-cli-dispatch` | `cmd/remote-hands`、`internal/cli`、`internal/session`、`internal/sshpass`、`internal/routeproxy` |
| 12 | BL-055 | `refactor/bl-055-stat-missing-ok` | `internal/tools/files.go`、`internal/bridge/transfer.go` |
| 13 | BL-060 | `refactor/bl-060-textenc-names` | `internal/textenc`、`internal/tools`、`internal/proc`、`internal/bridge/transfer.go` |
| 14 | BL-059 | `refactor/bl-059-option-names` | `internal/bridge`、`cmd/remote-hands`、`internal/policy`、`internal/config`、`internal/tools/system.go` |
| 15 | BL-058 | `refactor/bl-058-connection-events` | `internal/channel`、`internal/forward`、`internal/clientproxy`、`internal/remotedns` |
| 16 | BL-085 | `docs/bl-085-dev-guide` | `docs/*/development.md`、`reference.md`、`README.md` |

Table: 課題の順序

### 各課題に共通の要件

- 動作や名前を変える課題は、`docs/ja/` を先に編集し、同じコミットで `docs/en/` へ反映します。ツールのヘルプ (`internal/tools/help/*.md`)、スキーマの説明 (`jsonschema` タグ)、スキルの `SKILL.md` と登録のスクリプト、`README.md` も、実装と同じコミットで更新します。名前を変える課題は、変更の後にリポジトリ全体 (`docs/prompts/` を除く) を古い名前で検索し、残りがないことを確かめます。
- 文書には、現在の最終的な仕様、検証状況 (検証済 / 未検証、方法と環境)、制限だけを書きます。作業の日付や経緯、以前の名前や動作は書きません。
- ファイルは、UTF-8、BOM なし、LF で書きます。ビルドの確認には `go build ./...` または `go vet ./...` を使います。
- コードの課題は、コミットの前に、`go vet ./...` (Windows、Linux、macOS 向け)、`gofmt -l cmd internal`、`go test ./...` を実行します (Windows)。文書だけの課題は、CI の文書の検査 (文字コード、改行、BOM) の成功を確認の方法とします。
- コードの課題は、変わる動作 (終了コード、出力の名前、上限での記録など) をテストで確かめます。現在の動作と違う結果を期待するテストは、変更前の実装で失敗することを手元で確かめます。Linux と macOS に固有の動作 (Unix の権限の検査、macOS の `ps` の起動) は CI の結果で確かめ、変更前の失敗を確かめる必要がある場合は、テストだけを `main` に載せた一時的な draft PR を使います。
- 多重化チャネルの通信の形式 (フレームの種類、チャネルの版、機能の名前 `forward_local`、`forward_remote` など) は変えません。新版と旧版の `remote-hands` は、多重化チャネルとしては接続できます (転送の可否は BL-055 と BL-060 のとおりです)。

## 課題ごとの仕様

### BL-081 Windows のプロセスの終了方法の記述

- `docs/ja/reference.md` の `proc_kill` の `tree` と、終了のさせ方の表、`docs/ja/development.md` のソース構成の `taskkill /T /F` の記述を、実装 (`TerminateProcess` で根を終了させ、子孫を Toolhelp のスナップショットから作成時刻で判定して終了させる) に合わせます。英語版の同じ 3 か所も直します。
- `docs/ja/user-guide.md` (と英語版) と `internal/tools/help/windows.md` の、子孫を終了させる手段の一覧に、`proc_kill` の `tree: true` を加えます。

### BL-088 切れたアンカーと全角の記号

- `docs/ja/remote-dns.md` と `docs/ja/coding-agents.md` の `#code-server-の拡張エージェントホストへの適用` を、`#code-server-の拡張エージェント-ホストへの適用` に直します。
- `docs/ja/reference.md` の「コピー＆削除」を「コピーと削除」に直します。英語版に対応する記号の問題はありません。

### BL-092 SKILL.md と文書の食い違い

- `SKILL.md` から文書への参照は、パスと節の題名の形のままにします。`remote-hands-code-server` の `SKILL.md` の「"Extensions" in `docs/en/code-server.md`」を、内容に合う実在の節の題名に直します。
- `remote-hands-vscode-remote-ssh` の `SKILL.md` の Web Fetch の記述を、文書の記載 (失敗することを検証済) に合わせます。
- `remote-hands-cli` の `SKILL.md` の、導入の「for example in Claude Code:」の直後にある `env_init` の注意の段落を、JSON の例の後ろへ移します。

### BL-086 出力のフィールドと code-server の容量

- `docs/ja/reference.md` (と英語版) に、`svc_list` の `services`、`net_list_interfaces` の `interfaces`、`reg_delete` の出力 (`deleted`)、`sys_get_info` の `session_env` の `initialized_at` を、キー名で書きます。
- code-server の容量は、第三者が管理し版に依存する値のため、正確な値を書かず、100[MiB] 単位で切り上げた概算値で書きます。再測定はしません。
- `docs/ja/code-server.md` (と英語版) の「必要なディスク容量」の表は、Linux と Windows で同じ値の、キット 約 300[MiB]、code-server 本体と拡張機能とユーザー データ 約 700[MiB]、合計 約 1,000[MiB] の 3 行にします。測定の環境と、ファイル サイズの合計か使用量かの区別の記述を削除し、値が概算であることを書きます。必要な空き (約 1[GiB]) と、`install` が確かめる `CODE_SERVER_INSTALL_MIB` (768[MiB]) の記述は残します。
- 「転送サイズと所要時間の目安」の配布アーカイブの大きさを、概算値 (約 300[MiB]) にします。所要時間の値は変えません。
- `version.env` のコメントの容量と、`remote-hands-code-server` の `SKILL.md` の容量 (キット、本体、remote-dns 用の複製の追加分) を、同じ規則の概算値にします。`CODE_SERVER_INSTALL_MIB` の値は変えません。

### BL-087 日本語版と英語版の差分

- 英語版の表のセルと括弧の中の状態の表示は `Verified`、`Unverified` と大文字で始め、文の中の形容詞は小文字 (`is unverified`) にします。
- 片方の言語にだけある内容と、言い回しで意味が違う箇所は、箇所ごとにコードや実際の動作と照合し、正しい内容を日本語版に書いてから英語版に反映します。誤っている内容は、どちらの版からも削除します。対象は、対策元の一覧と調査で見つけた箇所 (`reference.md` の `env_init` の案内と変換の条件、`container.md` の細部、`user-guide.md` の一時ディレクトリの例と操作ログの条件、`vscode-remote-ssh.md` の配置の文と検証環境の箇条書きの見出し、`operations.md` の状態の語、両言語の `README.md` の括弧書き、`docs/README.md` の coding-agents の行) です。
- 照合の結果、コードと合わない内容が見つかった場合は、両言語で直します。仕様の判断を要する場合は、作業を止めて、ユーザーに確認します。

### BL-082 操作ログの記録の種別の表

- `docs/ja/reference.md` (と英語版) の操作ログの表に、`proxy_connect`、`proxy_auth_failed`、`forward_connect`、`forward_listen`、`forward_unlisten` の 5 種別を加えます。すべての種別について、記録するキー名を書きます (`session_env_init` と `session_env_clear` は `result`、`added`、`changed`、`removed`、`variables` など)。
- 表の冒頭の文を、ログがツールの呼び出しと、プロキシとポート転送の通信を記録するものとして直します。
- この後の課題 (BL-058 など) で種別やキーが変わる場合は、その課題の PR で表も直します。

### BL-083 session の状態の JSON のフィールド

- `docs/ja/reference.md` (と英語版) の `session` の節に、`session status`、`session list`、`session start --detach` が出力する JSON のフィールドの表 (`name`、`state`、`pid`、`started`、`mode`、`confirm`、`version`、`remote_version`、`command`、`socket`、`clients`、`idle_timeout`。値の種類と、省略される条件を含む) を置きます。
- `docs/ja/cli-without-mcp.md` (と英語版) は、出力の形をその表へのリンクで示します。`remote-hands-cli` の `SKILL.md` には、エージェントが使う `state` (`connecting`、`ready`) と `name` だけを書きます。

### BL-084 help の一覧とツール グループの説明

- `internal/tools/help/overview.md` の「Tools at a glance」に、`proxy_status`、`proxy_rules_update`、`forward_status`、`forward_open`、`forward_close` と、それぞれを公開する bridge の指定を加えます。
- `internal/tools/tools.go` の `exec` グループの説明に、`env_init` と `env_clear` を加えます。
- テスト: 接続先のツールと bridge のツールのうち登録されうるすべての名前が、一覧に載っていることを確かめるテストを加えます。bridge のツールの名前は、bridge の登録の定義から取ります (テストのために名前の一覧を別に持ちません)。

### BL-061 シェルの一覧と子プロセスの起動の規約

- `internal/proc` に、OS ごとのシェルの表を 1 つ置きます。各行は、名前と系統 (POSIX、cmd、PowerShell) と、起動の引数の作り方を持ちます。`shellCommand`、`WrapCapture`、`IsPowerShell`、`DefaultShell`、シェルの検証、エラー文は、この表から作ります。
- `proc.Shells()` (その OS で使えるシェルの名前の一覧) と `proc.CheckShell(name)` (表にないシェルを、使える名前の一覧を添えたエラーにする) を公開します。`config` の `--init-shell` と `--windows-shell` の検証、`tools` の `env_init` と `exec_run` の検証、`policy` のエラー文は、これを使います。`--windows-shell` は、どの OS でも Windows の表で検証します。
- `env_init` と `exec_run` の `shell` の説明、`--init-shell` と `--windows-shell` のフラグの説明のシェルの一覧は、ツールの登録時やフラグの定義時に表から組み立てます。
- 子プロセスの起動は、接続先側も手元側も `proc` を通します。接続先側の `proc_list` (macOS の `ps`) と remote-dns (Windows の PowerShell) は `proc.Command` に ctx を渡して使います。手元側には、端末を子プロセスに引き継ぐ起動のための関数 (プロセス グループを分けず、標準入出力を引き継ぐ) を `proc` に加え、`bridge` の `ssh` などの起動、`session`、`sshpass` の 3 か所の計 5 か所がそれを使います。
- 開発ガイドの設計上の約束の文面に、2 つの起動の関数の使い分け (接続先で出力を集める起動と、手元で端末を引き継ぐ起動) を書きます。
- テスト: 表にないシェルを各検証が同じエラーで拒否すること、説明文に表のすべてのシェルが現れることを確かめます。手元側の端末の引き継ぎは、既存のテスト (`ssh` のラッパー、`session`、`sshpass`) と手元の Windows での `ssh-pass` を使った接続で確かめ、Linux と macOS は CI で確かめます。

### BL-057 本人限定の権限処理と端末処理の集約

- `internal/ownerdir` を、本人限定のディレクトリとファイルの作成、権限の制限、検査を扱うパッケージに広げます。Windows の DACL の設定は、ディレクトリ用 (`OICI` あり) とファイル用を 1 つの手順にまとめます。アカウント名の取得と Administrators の判定も、ここに 1 つだけ置きます。
- ファイルの権限の検査は、OpenSSH と同じ基準 (所有者が root か本人で、グループと他者の書き込み権がない) と、本人限定の基準 (本人だけが読み書きできる) の 2 つの関数を、別の名前で `ownerdir` に並べます。`connect --password-file` は前者、ssh-pass の保存ファイルは後者を使います。
- 新しい `internal/term` に、端末の判定、`/dev/tty` または `CONIN$` を開く処理、エコーの切り替えとシグナルを受けた復元、入力の破棄、行とパスワードの問い合わせを置きます。`session`、`sshpass`、`routeproxy`、`proc` (Windows のコンソールの判定) は、これを使います。`sshpass` は `routeproxy` を import しなくなります。`ownerdir` と `term` は、ほかの内部パッケージに依存しません。
- Windows でも、ssh-pass の保存先のディレクトリを `ownerdir.Ensure` で作り、保存ファイルを読む前に本人限定の基準で検査します。保存ファイルの DACL は `ownerdir` のファイル用の関数で設定します。DPAPI による暗号化は変えません。
- テスト: OpenSSH の基準と本人限定の基準の違い (グループが読めるファイルを前者は受け付け、後者は拒否する) を、Unix と Windows で確かめます。Windows で、ほかの利用者に書き込み権がある ssh-pass の保存ファイルを拒否することを確かめます。

### BL-056 サブコマンドの振り分けとヘルプと終了コード

- 終了コードは、すべてのサブコマンド (サーバーとしての起動を含む) で、0 成功、1 実行時の失敗、2 使い方の誤り (未知のオプション、値の誤り、未知のサブコマンドやツール、入力スキーマに合わない引数)、4 セッションがない・接続が切れた、5 割り込みとします。0 以外の値は 1〜125 に限り、Windows の `abort()` が使う 3 は使いません。`connect` の使い方の誤りは 2、中継の失敗は 1 です。
- 明示的に求められたヘルプ (`help`、`-h`、`--help`) と版の表示は、標準出力に出して 0 で終わります。使い方の誤りは、標準エラーに誤りの 1 行と短い使い方を出して 2 で終わります。
- `cmd/remote-hands/main.go` に、サブコマンドの表 (名前、関数、1 行の要約) を 1 つ置きます。各サブコマンドの入口の関数は、引数を受け取って終了コードを返す 1 つの形にそろえます。`session` と `ssh-pass` の子コマンドも、同じ表の仕組みで振り分けます。ルートのヘルプは、この表からサブコマンドの一覧を作ります。
- 引数の解析は、共通の部品で行います。共通の部品は、`--help` と `-h` で使い方を標準出力に出して 0、誤りで 2 を返し、オプションと位置引数の順序を問いません (`ssh-pass set a@b --stdin` を受け付けます)。
- 補助役の先行判定 4 つ (sudo 用の askpass、環境の書き出し役、ssh-pass の askpass、`ssh` と `scp` という名前での起動) は、表による振り分けより前に、現在の順序で固定します。`ssh`、`scp` (引数を OpenSSH へそのまま渡す) と `connect` (`connect.c` と同じ形の引数) は、表に載せますが、引数の解析を共通の部品に通しません。`connect` も、ヘルプと `-V` を標準出力に出し、終了コードは上記に従います。
- `remote-hands help [サブコマンド]` と、各サブコマンドの最初の引数の `help` を、ヘルプの要求として受け付けます。`bridge` と `session start` は、起動するコマンドの前 (`--` より前) の位置だけで受け付けます。
- `remote-hands version` と `remote-hands --version` の両方を受け付け、同じ内容を標準出力に出します。
- セッションを選ぶオプションは、すべてのサブコマンドで `--session` にします (`session start`、`session status`、`session stop` の `--name` は `--session` になります)。
- 実装中の確認 (Q-043〜Q-045) により、次を加えます。`--mcp`、`bridge`、前面の `session start` が SIGINT・SIGTERM で止まった場合は 0 とします。`ssh`・`scp` のラッパー自身の失敗は `ssh` と同じ 255 とし、終了コードの体系の唯一の例外として文書に書きます。`connect` の `-h` はヘルプの要求とします。
- テスト: 各サブコマンドについて、ヘルプ、版、使い方の誤り、セッションがない場合の出力先と終了コードを確かめます (現在の値と違うものは、変更前の実装で失敗します)。`ssh-pass` の位置の自由なオプション、`session list --help`、`call help` と `bridge help` がヘルプになることを確かめます。
- 文書: `docs/ja/reference.md`、`cli-without-mcp.md`、`ssh-proxy.md` (と英語版) の終了コード、ヘルプ、`--session`。`remote-hands-cli` ほかのスキルの `SKILL.md`。開発ガイドの設計上の約束に、終了コードの体系と、0 以外を 1〜125 に限り 3 を使わない規則を書きます。

### BL-055 接続先のパスが存在しないことの伝え方

- `fs_stat` の入力に `missing_ok` (真偽値、既定は偽) を加えます。名前と意味は `fs_remove` の `missing_ok` と同じです。真の場合は、パスが存在しないときも成功を返し、出力の `exists` を偽にします。`follow` を指定したリンク切れも、`exists: false` にします。存在する場合は、`exists: true` と今までの情報を返します。
- bridge の `remoteStat` と `checkRemoteSpace` は、`missing_ok: true` で `fs_stat` を呼び、`exists` で存在を判定します。エラーの文面の照合 (`notExist()`) は削除します。
- bridge の起動時の確認 (`transfer.init`) は、転送に必要なツールごとに必要な入力の名前の表を 1 つ持ち (`fs_stat` の `follow` と `missing_ok` など)、接続先の入力スキーマに 1 つでもない場合は、接続先の更新が必要という理由で起動を止めます (`--no-transfer` なら起動できます)。転送の処理には、旧版のための分岐を置きません。
- テスト: `fs_stat` の `missing_ok` の単体のテスト (存在しない、リンク切れ、存在する)。`missing_ok` を持たない接続先で bridge が理由を示して起動を止めるテスト。転送の既存のテストで、存在しない接続先のパスへの `transfer_push` が成功することを確かめます。
- 文書: `docs/ja/reference.md` (と英語版) の `fs_stat` と転送の節、`help/files.md`、`help/transfer.md`。

### BL-060 復号の共通部品と引数名の統一

- `internal/textenc` に、ファイル全体の文字コードの判定と復号の関数 1 つと、行ごとに復号するリーダー 1 つを置きます。`fs_read`、`fs_edit`、`search_grep`、出力の進捗表示、コマンドの出力の変換 (`textenc` の writer) は、これを使います。BOM と UTF-16 の先頭の判定、自動判定で再変換して元に戻るかの確認は、1 つの実装にそろえます。
- base64 と text の変換は、入力の `decodeData` と出力の `encodeData` (auto の判定を含む) を `internal/tools/args.go` に置き、`fs_read`、`fs_write`、`net_exchange`、`net_request_http` が使います。列挙の引数の解析を 1 つの関数にし、「unknown X %q (use a, b, c)」の形で取りうる値を示します。文字コードの名前を `*_encoding` に渡した場合は、文字コードの引数名 (`charset` など) を案内します。上限の手書き (`fs_read`) は `clampMax` を広げて使います。
- 名前を次のとおりにします。文字コードは `charset` と `<対象>_charset`、バイト列の表し方 (text、base64、auto) は `<対象のフィールド>_encoding`、返す量の上限は `max_<単位>` です。

| ツール | 変更前 | 変更後 |
| --- | --- | --- |
| `exec_run`、`job_start`、`exec_sudo`、`env_init` の入力 | `output_encoding`、`stdin_encoding` | `output_charset`、`stdin_charset` |
| 実行系の出力 (`proc.Result`)、`job_read` などの出力 (`jobs.Status`) | `stdout_encoding`、`stderr_encoding`、`output_encoding` | `stdout_charset`、`stderr_charset`、`output_charset` |
| `sys_get_info` の出力 | `console_encoding`、`file_encoding` | `console_charset`、`file_charset` |
| `fs_read`、`fs_write` の入力 | `encoding` | `content_encoding` |
| `fs_read` の出力 | `encoding` | `content_encoding` |
| `net_exchange` の入力 | `receive_encoding` | `received_encoding` |
| `net_request_http` の入力 | `response_encoding` | `response_body_encoding` |
| `net_request_http` の出力 | `body`、`body_encoding`、`body_charset`、`body_bytes`、`body_truncated` | `response_body`、`response_body_encoding`、`response_body_charset`、`response_body_bytes`、`response_body_truncated` |
| `fs_read` の入力 | `length`、`line_count` | `max_bytes`、`max_lines` |
| `log_query` の入力 | `lines` | `max_entries` |
| `proc_list` の入力 | `max` | `max_processes` |
| `forward_status`、`proxy_status` の入力 | `limit` | `max_events` |

Table: BL-060 で変える名前

- `net_request_http` の入力の `body` と `body_encoding`、`net_exchange` の `send_encoding`、`net_check` の `timeout_ms`、そのほかの `max_*` の引数は変えません。
- bridge の転送は、`fs_read` と `fs_write` を新しい名前 (`content_encoding`、`max_bytes`) で呼びます。BL-055 の必要な入力の名前の表に、これらを加えます。
- テスト: 共通の復号部品の単体のテスト (BOM あり・なしの UTF-8、UTF-16、Shift_JIS の自動判定と固定指定、行の境界)。変えた名前で各ツールを呼べること、古い名前が未知の引数として拒否されること、文字コードの名前を `content_encoding` に渡すと案内が返ることを確かめます。
- 文書: `docs/ja/reference.md` (と英語版) の該当するすべてのツール、`help/*.md` (`encoding.md` を含む)、スキルの `SKILL.md`。開発ガイドの設計上の約束に、名前の規則 (`*_charset`、`<対象のフィールド>_encoding`、`max_<単位>`) と、時間の引数の単位の規則 (秒で足りるものは `_sec`、1 秒より細かい指定が要るものは `_ms`) を書きます。

### BL-059 bridge と接続先のオプション名と規則の書式

- オプション名を次のとおりにします。規則のオプションは `<機能>-<向き>-allow-<対象>` の形、接続先の機能の許可のスイッチは `--permit-<機能>` の形です。

| 側 | 変更前 | 変更後 |
| --- | --- | --- |
| bridge | `--forward-allow-local` | `--forward-local-allow-host` |
| bridge | `--forward-allow-remote` | `--forward-remote-allow-host` |
| bridge | `--allow-local-path`、`--allow-local-read-path` | `--transfer-allow-path`、`--transfer-allow-read-path` |
| 接続先 | `--client-proxy` | `--permit-proxy` |
| 接続先 | `--allow-forward-local` | `--permit-forward-local` |
| 接続先 | `--allow-forward-remote` | `--permit-forward-remote` |
| 接続先 | `--allow-forward-remote-port` | `--forward-remote-allow-port` |

Table: BL-059 で変えるオプション名

- `--proxy`、`--proxy-allow-host`、`--proxy-deny-host`、`--forward-local`、`--forward-remote`、`--remote-dns`、接続先の `--allow-host`、`--allow-path`、`--allow-read-path` は変えません。
- 宛先の規則の解釈を `internal/policy` の 1 つの関数にし、bridge の規則 (`--proxy-allow-host`、`--proxy-deny-host`、`--forward-local-allow-host`、`--forward-remote-allow-host`、`proxy_rules_update`) も、接続先の `--allow-host` と同じく、カンマ区切りの複数の規則と CIDR を受け付けます。宛先が TCP の規則では、`unix:` の規則を理由を示して拒否します。
- 出力のフィールド名を、オプション名に合わせます。`sys_get_info` の `forward_local`、`forward_remote` は `permit_forward_local`、`permit_forward_remote` に、`forward_status` の `allow_local`、`allow_remote` は `local_allow_hosts`、`remote_allow_hosts` にします (`proxy_status` の `allow_hosts`、`deny_hosts` は変えません)。
- テスト: 新しい名前でオプションを受け付け、古い名前を未知のオプションとして拒否すること。bridge の規則がカンマ区切りと CIDR を受け付け、`unix:` を拒否すること。出力のフィールド名。
- 文書: オプション名が現れる `docs/ja` と `docs/en` のすべての文書、`README.md`、スキルの `SKILL.md` と登録のスクリプト。開発ガイドの設計上の約束に、オプション名の規則を書きます。

### BL-058 接続の失敗の分類と接続のイベントと同時接続数の上限

- 接続の失敗を理由のコードに分類する処理 (`forward` の `dialCode`、`listenCode`) を `internal/channel` に移し、`forward` と `clientproxy` の両方が使います。HTTP プロキシも、拒否、接続の拒否、時間切れ、名前解決の失敗を区別して記録します。宛先が許可されないことは、`channel` が `policy` を import せず、エラーが持つ `NotAllowed() bool` のメソッドで判定します。`policy` の許可されないことを表すエラーが、このメソッドを持ちます。
- `channel` に、共通の接続のイベントの型を置きます。共通のフィールドは `seq`、`time`、`connection_id`、`side`、`host`、`port`、`result`、`reason` で、ポート転送は `forward_id` と `direction`、HTTP プロキシは `count` だけを加えます。
- 1 つの接続のイベントは、最終結果 (確立、拒否、失敗) の 1 つだけを記録します。`allowed` は接続が確立したことだけを意味し、「destination allowed」のイベントは廃止します。
- `connection_id` は、`channel` にあるセッションで 1 つのカウンターから、接続の試行の開始時に採番します。すべての機能で一意で、ストリームを開く前の拒否 (上限、認証の失敗) でも値を持ち、省略しません。
- `side` は、拒否または失敗がどちら側で決まったかを `bridge` か `target` で示します。理由の文は加工しません (「 by target」の付加をやめます)。
- `channel` に、同時接続数の上限の部品を 1 つ作ります。上限に達したときに呼ぶ記録の関数を、使う側が渡します。HTTP プロキシの待ち受け、remote-dns の接続先側と bridge 側、ポート転送の待ち受け (ローカルと SOCKS) が、同じ値 (`channel.MaxStreams`) で使います。HTTP プロキシの上限での 503 の応答は変えません。
- 上限での拒否は、HTTP プロキシとポート転送は今までどおり状態のイベントと操作ログに、remote-dns は接続先側では操作ログの `limit` の記録 (HTTP プロキシと同じ種別) に、bridge 側では bridge のログ (標準エラー) に記録します。remote-dns の状態のツールなどの診断手段は、範囲外 (BL-050) です。
- テスト: HTTP プロキシの接続の失敗が理由のコードで区別されること。成功した接続と失敗した接続が、それぞれ 1 つのイベントになること。2 つの機能の `connection_id` が重ならず、上限での拒否でも値を持つこと。接続先側の拒否が `side: target` になること。各待ち受けが上限で拒否し、記録の関数が呼ばれること (remote-dns を含む)。
- 文書: `docs/ja/client-proxy.md`、`port-forward.md`、`remote-dns.md`、`reference.md` (と英語版) の状態のツールの出力と上限、操作ログの表、`help/*.md`。

### BL-085 開発ガイドとリファレンスの記述漏れ

- `docs/ja/development.md` (と英語版) のソース構成に、`remote-hands-cli` のスキルと、この案件で加えた `internal/term` を加え、`ownerdir`、`proc`、`channel`、`textenc` の説明を変更後の責務に合わせます。エントリー ポイントの行に、先行判定とサブコマンドの表による振り分けを書きます。
- `docs/ja/reference.md` (と英語版) の、使い方を出力する条件を「`--mcp`、`--version`、サブコマンドのいずれも指定しない場合」にします (BL-056 の後の動作に合わせます)。
- 「ツールの追加」の注釈の補助に `additive()` を加えます。CI の節に、起動の条件の `workflow_dispatch` と、ubuntu の `go test -race` を加えます。
- 版の例は、すべて実在するタグの形式 (`v20261202.0.0`) にします (`development.md`、`README.md`)。開発ガイドのリリースの節に、タグの形式 `vYYYYMMDD.N.N` を書きます。

## 知見の反映計画

検討で決めた規則のうち、今後の追加や変更でも守るべきものを、正本の文書に書きます。各規則は、その規則を導入する課題の PR で書きます。

| 知見 | 反映先 | 課題 |
| --- | --- | --- |
| CLI の終了コードの体系と、0 以外を 1〜125 に限り 3 を使わない規則 | `docs/ja/development.md` の設計上の約束 | BL-056 |
| ヘルプと版は標準出力で 0、使い方の誤りは標準エラーで 2。サブコマンドは表に加える | `docs/ja/development.md` の設計上の約束 | BL-056 |
| 引数と出力の名前の規則 (`*_charset`、`<対象のフィールド>_encoding`、`max_<単位>`) と時間の単位の規則 (`_sec`、`_ms`) | `docs/ja/development.md` の設計上の約束 | BL-060 |
| オプション名の規則 (`<機能>-<向き>-allow-<対象>`、`--permit-<機能>`) | `docs/ja/development.md` の設計上の約束 | BL-059 |
| 子プロセスの起動の 2 つの関数の使い分けと、シェルは `proc` の表に加える | `docs/ja/development.md` の設計上の約束 | BL-061 |
| 本人限定の権限は `ownerdir`、端末の処理は `term` に置く | `docs/ja/development.md` のソース構成 | BL-057、BL-085 |
| 接続のイベントと同時接続数の上限は `channel` の共通の部品を使う | `docs/ja/development.md` の設計上の約束 | BL-058 |
| 転送が使う接続先の入力は、bridge の必要な入力の名前の表で確かめる | `internal/bridge/transfer.go` のコード コメント | BL-055 |
| リリースのタグの形式 `vYYYYMMDD.N.N` | `docs/ja/development.md` のリリースの節 | BL-085 |
| 第三者の版に依存する容量は 100[MiB] 単位で切り上げた概算値で書く | `docs/ja/code-server.md` の「必要なディスク容量」 | BL-086 |

Table: 知見の反映計画

## 範囲外と残課題

- 対策元の 59 件のうち、範囲外の 43 件は、この案件の残課題一覧 (`261205-remediation-phase5-backlog.md`) へ転記します。
- 作業中に判明した範囲外の事項 (ポート転送の拒否の規則、出力の `truncated` の意味の違い、文書のリンクの検査) は、同じ残課題一覧に BL-113〜BL-115 として記録済みです。実装中に判明した事項と、CI で確かめられなかった範囲も、同じ残課題一覧に記録します。

## 全体の受入条件

- 16 本の PR がすべてマージされ、課題のブランチと一時的な PR のブランチが削除されている。
- コードの課題のテストが成功し、現在の動作と違う結果を期待するテストは変更前の実装で失敗したことが記録されている。CI の全ジョブが成功する。
- 名前を変えた課題について、`docs/prompts/` を除くリポジトリ全体に古い名前が残っていない。
- 変更した文書に、CI で確かめた後も「未検証」のまま残る記載がない (CI で確かめられない範囲を除く)。知見の反映計画の各項目が、正本の文書またはコード コメントに書かれている。
- 対策元の一覧の 16 件の状態と対処が記録され、範囲外の 43 件が、この案件の残課題一覧へ転記されている。
