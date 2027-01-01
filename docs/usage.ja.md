# mcp_file MCPツール ユーザーガイド

## 1. 概要
mcp_fileは、指定したルートディレクトリ配下でファイル読み書き、検索、タグ整理、ダウンロード、コマンド実行を行うローカルMCPサーバーです。通信は標準入力・標準出力です。

どのOSでもMCPパスは `/docs/notes.md` のように `/` から始まるスラッシュ区切りで指定します。実際のファイル操作は `--root_dir` で指定したルートディレクトリ内に解決されます。

## 2. 推奨されるエージェント環境構築

### 共通
1. `command` には絶対パスを、`args` には `--root_dir` にエージェントが使用するルートディレクトリを指定します。
2. `env`は必要に応じて指定してすることができます。
3. 設定ファイルは、`args`に `--config` で指定することができます。指定がない場合は、実行ファイルと同じ場所にある mcp_config.json を使用します。設定ファイルの詳細は4章のとおりです。

### Windows
Windowsでは、エージェントが使うMCPルートディレクトリをローカルドライブ上に作成し、そのルート配下へツール一式を配備します。

1. 例えば `D:\sandbox` のような任意のドライブ上にフォルダを作成します。場所はどこでも構いませんが、使用環境、用途に応じて設定してください。
2. `mcpsv_file.exe` と依存DLLを、適当なフォルダに配置します（mcp_fileの--root-dir配下である必要はありません）。
3. 必須DLLは実行ファイルと同じフォルダーに置いてください。
4. `run_cmd` で使うシェルやツールをPATHから解決する場合は、mcpクライアントの設定で`env`にPATHを追加する必要があります（**システム及びユーザー環境のPATHは引き継がれません**）。
5. 組み込みコマンドはdirコマンドが使えない（アクセス拒否される）ほか、where等使用できないものが多いです。必要であれば代替のコマンドを用意してください。
6. UNCパスやネットワークドライブはルートディレクトリとして使えません。
#### example
```mermaid
treeView
	sandbox/
		bin ## エージェントが使用する実行ファイル（コマンド等）を置く
		opt ## エージェントが使用する実行ファイルでbinに置きにくいものを置く
		lib
		share
			docs
		work
			projects ## プロジェクトフォルダ
```
### Linux
Linuxでは、MCPルートディレクトリをユーザーからはchroot環境として扱うことを推奨します。エージェントが `run_cmd` で使うシェルやコマンドは、ルートディレクトリ内にユーザーがインストール・配置する必要があります（環境の設定によりエージェントにインストールさせることもできますが推奨しません）。

1. 例として `/srv/sandbox` をルートディレクトリとして作成します。
2. unshare環境で動作するため、`/bin/sh`、`ls`、`cat`、`grep` など、エージェントに使用させるコマンドやライブラリは必要に応じてルート配下に用意する必要があります。一般的なchroot環境を構築するのが簡単です。
- 例えば、ubunut(24.04)環境でdebootstrapを使用する場合、下記のようにします。
```bash
sudo apt update
sudo apt install -y debootstrap schroot
sudo mkdir -p /srv/sandbox
sudo debootstrap --arch amd64 --include=ca-certificates,apt,wget,sudo noble /srv/sandbox
sudo chroot /srv/sandbox /bin/bash
```
3. 実行ファイルは任意の適当な場所に配置してください。
4. Linuxのsandboxはuser/mount/PID namespaceを使います。非特権user namespaceが無効な環境では、ポリシー設定が必要になることがあります。
- 一時的なポリシー設定（ubuntuの場合）
```
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```
## 3. 起動とMCPクライアント設定
サーバーは次のように起動します。

```sh
./mcpsv_file --root_dir /srv/sandbox
```

短縮形:

```sh
./mcpsv_file -r /srv/sandbox
```

`--root_dir` を省略すると `MCP_ROOT_DIR` 環境変数を使い、それも未設定ならカレントディレクトリを使います。

MCPクライアント設定例:

```json
{
  "mcpServers": {
    "localFile": {
      "command": "/absolute/path/to/mcpsv_file",
      "args": ["--root_dir", "/path/to/mcp-root"]
    }
  }
}
```

Windowsでは `command` に `mcpsv_file.exe` の絶対パス、`args` にローカルドライブ上のルートディレクトリを指定します。

## 4. 設定ファイル
サーバーはルートディレクトリ内の `mcp_config.json` を読み込みます。存在しない場合は実行ファイルと同じディレクトリを確認します。`--config FILE` で別の設定ファイルを指定できます。同梱の例を使う場合は、`mcp_config.example.json` をルートへコピーし、タグDB用ディレクトリを作成してください。

```sh
mkdir -p /srv/sandbox/.mcp/
cp mcp_config.example.json /srv/sandbox/.mcp/mcp_config.json
```

設定ファイルの上限は1 MiBです。項目が未指定または不正な場合は既定値を使います。

| 設定項目 | 既定値 | 説明 |
| --- | ---: | --- |
| tag_file_path | .mcp/mcp_tags.json | タグデータベースのルート相対パス。親ディレクトリを先に作成してください。 |
| max_read_file_size_bytes | 104857600 | read_fileとedit_fileがメモリに読み込む最大サイズ（100 MiB）。 |
| max_download_file_size_bytes | 209715200 | ダウンロード可能な最大サイズ（200 MiB）。 |
| download_timeout_seconds | 30 | ダウンロードの既定タイムアウト。 |
| max_download_timeout_seconds | 300 | download_fileに指定できるタイムアウト上限。 |
| ca_bundle_path | 未設定 | ルート内にあるCA証明書バンドル。MCP絶対パスで指定します。 |
| search_timeout_seconds | 25 | 検索の制限時間（秒）。時間切れで探索を停止し、未完了の結果と再検索の案内を返す。 |
| search_max_results | 100 | search_filesの既定結果数。 |
| search_max_results_limit | 1000 | search_filesに指定できる結果数の上限。 |
| search_max_output_size_bytes | 1048576 | 検索応答の最大サイズ（1 MiB）。 |
| tree_default_depth | 3 | get_directory_treeの既定の深さ。 |
| tree_max_depth | 32 | ツリーの最大深さ。 |
| tree_max_entries | 5000 | ツリーの最大エントリー数。 |
| tree_max_output_size_bytes | 131072 | ツリー応答の最大サイズ（128 KiB）。 |
| run_cmd_timeout_seconds | 30 | run_cmdの既定タイムアウト。 |
| max_run_cmd_timeout_seconds | 300 | run_cmdのタイムアウト上限。 |
| max_run_cmd_output_size_bytes | 1048576 | コマンド出力の最大サイズ（1 MiB）。 |

TLSダウンロードで `ca_bundle_path` を指定する場合、証明書バンドルをルート内に配置してください。たとえば `/etc/ssl/certs/ca-certificates.crt` は、ルート配下の同じMCPパスにあるファイルを指します。未設定の場合はlibcurlの既定の証明書検索を使います。

## 5. パスとセキュリティ

- MCPパスは `/docs/notes.md` のように `/` から始めます。ネイティブの絶対パス、UNCパス、ドライブ文字形式、ルート外へ抜けるパスはファイル操作に使えません。
- Linuxではuser/mount/PID namespaceへ入り、選択したディレクトリをプロセスのrootにします。推奨環境では、このrootディレクトリをchroot環境のように扱い、`run_cmd` で使うシェルやコマンドをルート配下にユーザーが用意します。サーバーはPID名前空間内のプロセスを調べるため、`/proc` にprocfsを読み取り専用でマウントします。マウント先がなければ、選択したrootに `proc` ディレクトリを作成します。
- Windowsでは選択したルートと実行ファイル配置先へアクセスできるAppContainer child processを起動します。ルート固有のAppContainer profileに追加されるACLエントリーは、サーバー終了後も残ります。
- Windowsのrootはローカルドライブ上に置いてください。ネットワーク共有とネットワークドライブは非対応です。
- `download_file` には外部へのインターネット接続が必要です。Windows AppContainerにはこのツール用のoutbound Internet capabilityを付与します。
- `run_cmd` はsandbox内でコマンドを実行し、タイムアウトと出力上限を適用します。信頼できるMCPクライアントと利用者に対してのみ使用してください。

## 6. 提供ツールと使い方

すべてのツールで path/source/destination/filename は MCP仮想パス `/...` を指定します。Windowsのネイティブ絶対パスやUNCは使いません(コマンド引数はパス変換しないのでネイティブパスを使います)。

### ファイル操作
- `read_file`: `path` を読みます。`start_line`/`end_line` で範囲指定、`include_line_numbers` で行番号付き。UTF-8以外やバイナリはBase64。
- `stat_file`: `path` のサイズ、更新時刻、テキスト行数を返します。
- `write_file`: `path` に `content` を書き込みます。既存ファイルを上書きします。
- `create_file`: `path` に新規ファイルを作成します。既存なら失敗します。
- `edit_file`: `path` の `start_line` から `end_line` を `new_content` に置換します。`old_content` または `old_content_hash` で差分検証します。
- `delete_file`: `path` のファイルまたは空ディレクトリを削除します。
- `copy_file`: `source` を `destination` へコピーします。
- `move_file`: `source` を `destination` へ移動します。
- `create_directory`: `path` にディレクトリを作成します。
- `get_directory_tree`: `path` 配下のツリーを返します。`depth`、`include_hidden_directories` を指定できます。

### 検索
- `search_files`: `path` 配下でファイル名と内容に `pattern` を検索します。`pattern` は正規表現ではなく文字列一致です。`depth`、`recursive`、`case_sensitive`、`max_results` を指定できます。
- `search_string_in_file`: `path` のファイル内で `search_string` の開始行と終了行を返します。

### タグ
- `tag_file`: `path` にタグを追加します。`mode` は `add`、`set`、`replace` です。通常は `add` を使います。
- `batch_tag_file`: 複数ファイルへ一度にタグを適用します。
- `get_tags`: `type: file` でファイルのタグ一覧、`type: tag` でタグからファイルを逆引きします。
- `delete_tag`: `type: file` で指定タグを削除、`type: all_tags` で全タグを削除します。

### ネットワークとコマンド
- `download_file`: `url` から `filename` へダウンロードします。`timeout_seconds` を指定できます。
- `run_cmd`: sandbox内で `command` を実行します。`path` は作業ディレクトリ、`timeout_seconds` で上限を指定します。

## 7. 検索制限と結果の確認

`search_files` の既定深さは3、上限は設定の `tree_max_depth` です。`recursive: false` は深さ指定より優先します。ドットで始まるディレクトリは既定で除外します。

検索は `search_timeout_seconds` で停止し、結果に完了状態を返します。`status` は `complete` または `limit_exceeded`、打ち切り理由は `timeout`、`output_limit`、`max_results` などです。結果テキストだけを見ると制限が見えない場合があるため、ツール応答全体を確認する必要があります。

検索結果がUTF-8として不正な場合は、最初のテキスト要素をBase64で返し、`encoding` に `base64` を入れます。特にwindows環境で発生することがあります。エージェントが使用できる復号ツールを用意したうえで、AGENTS.md等で注記すれば、エージェントが確認することができます（ツールがなくても読んでくれることもありますので、環境に応じて設定してください）。

## 8. 実行結果と再試行

応答の `result` 直下に `resultType` を返します。拡張 `io.github.stshm.mcp-file/execution-outcome` を双方が宣言した場合、`complete` は結果確定、`pending` は対象に変更が残っていないことを保証できる失敗、`unknown` は変更の有無を保証できず再試行前に確認が必要な状態です。`isError` はエラーの有無を別途表します。

`run_cmd` のタイムアウトは `complete` とし、`timed_out` と取得済み出力で報告します。未対応クライアントには公式の `complete` のみを返します。詳細は `EXECUTION_OUTCOME.md` を参照してください。
