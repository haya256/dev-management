# dev-management

複数 PC の `~/dev/` 配下プロジェクトを Claude に把握させるためのスキャンツールです。

各プロジェクトの `README.md` とディレクトリ構成を収集し、PC をまたいだプロジェクト一覧の作成や内容への質問に答えられるようにします。

## 使い方

```bash
python3 scan.py
```

`~/dev/` 配下を走査し、`README.md` が存在するディレクトリを自動検出。結果を `data/pc-data/{環境名}/`（環境名はふつうホスト名。下の「同じ PC の別環境を分けて管理する」を参照）に保存し、全 PC を統合した `data/index.md` を生成します。

```bash
python3 scan.py --merge-only
```

スキャンをスキップして `data/index.md`（全 PC 統合一覧）だけ再生成します。他 PC のデータを `git pull` した後に使います。

### PC環境の点検

`scan.py` はプロジェクトのスキャンと一緒に、その PC の OS の更新状況を点検して記録します。

| 環境 | 記録する内容 |
|------|------|
| Linux（Ubuntu など） | OS・カーネル、最後に apt で更新した日時、最後に `apt update` した日時、更新待ちの件数（うちセキュリティ更新） |
| WSL の場合の Windows 側 | Windows のビルド番号、最後に入った更新プログラム、未適用の Windows Update（ドライバー・オプションの更新プログラム・Defender などの定義ファイルは除く）、WSL のバージョン |
| macOS | OS のバージョン、最後に入ったソフトウェアアップデート、未適用のアップデート |
| Windows ネイティブ（Git Bash） | 点検しない（同じ PC の WSL 側のスキャンで Windows を点検するため） |

あわせて、入っているパッケージの一覧（`dpkg-query` / `brew list --versions`）を保存します。脆弱性が出たときに、別の PC からでも照合できるようにするためです。

どの環境（Windows ネイティブを含む）でも、暗号まわりの次の項目も記録します。将来 RSA や楕円曲線暗号が破られたときに、どの PC の何を替えればよいかを分かるようにするためです。

- `~/.ssh/*.pub` の SSH 鍵の種類とビット数（公開鍵だけを見ます。コメントや指紋は記録しません）
- OpenSSH と OpenSSL のバージョン
- SSH が対応している、量子コンピュータに耐える方式を組み合わせた鍵交換（`ssh -Q kex` の `mlkem*` / `sntrup*`）
- 各プロジェクトの git リモートのプロトコル（ssh / https など）とホスト。URL そのもの（リポジトリ名や、URL に入ったトークン）は記録しません。PC ごとの `index.md` の `Remote` 列と、`data/index.md` の「暗号」の表（プロトコルごとのプロジェクト数）に出ます

点検は読み取り専用のコマンドだけで行い、更新のダウンロードやインストールはしません。Windows Update の確認には数十秒かかることがあります。

```bash
python3 scan.py --skip-env
```

環境点検をスキップします（前回の点検結果は残します）。

### 出力内容

```
data/
  .git/               # プライベートリポジトリ（data/ 自体が独立した git リポジトリ）
  .gitignore          # index.md を除外（push しない）
  index.md            # 全 PC 統合プロジェクト一覧・PC環境の一覧（ローカル生成のみ）
  pc-data/
    {環境名}/
      meta.json       # スキャン日時・プロジェクト数
      entries.json    # マージ用機械可読データ
      index.md        # この PC のみのプロジェクト一覧
      env.json        # OS の更新状況・暗号まわり（機械可読）
      env.md          # OS の更新状況・暗号まわり（人が読む用）
      packages.txt    # 入っているパッケージの一覧
      projects/
        {project-key}/
          README.md   # 各プロジェクトの README のコピー
          tree.txt    # ディレクトリ構成（最大3階層）
```

プロジェクトキーはパスの `/` を `__` に置換したもの（例: `org/bar` → `org__bar`）。

`Main` 列は `pmo/` ディレクトリがあるプロジェクトに `YES` を表示します。

### スキャン対象外のディレクトリ

`node_modules` / `.git` / `__pycache__` / `venv` / `.venv` / `dist` / `build` / `target` / `.idea` / `.vscode`

## マルチPC セットアップ

### 1台目（初回）

```bash
python3 scan.py   # data/ が git init される

cd data
git add pc-data/
git commit -m "init: $(scutil --get LocalHostName 2>/dev/null || hostname) first scan"
gh repo create dev-management-data --private --source=. --remote=origin --push
cd ..
```

### 2台目以降

```bash
# dev-management をクローン後
git clone git@github.com:{your-username}/dev-management-data.git data

python3 scan.py   # 自分の PC のデータを追加・index.md を再生成

cd data
git pull --rebase origin main
git add pc-data/
git commit -m "scan: $(scutil --get LocalHostName 2>/dev/null || hostname) $(date +%Y-%m-%d)"
git push origin main
cd ..
```

### 日常の同期手順

```bash
./sync.sh
```

スキャン → commit → 他 PC の最新を取得（`git pull --rebase`）→ `index.md` 再生成 → push を順に行います。変更がなければ commit と push は飛ばします。`./sync.sh --skip-env` のように、`scan.py` のオプションをそのまま渡せます。

### 同じ PC の別環境を分けて管理する（WSL と Windows など）

WSL の `~/dev/` と Windows の `C:\Users\{ユーザー名}\dev` のように、同じ PC に別の `dev` フォルダがあるときは、それぞれにこのリポジトリをクローンし、片方に環境名を付けます。ホスト名が同じままだと、両方が `data/pc-data/{環境名}/` に書き込んで上書きし合うためです。

```bash
# Windows 側（Git Bash）で
mkdir -p config
echo 'HOST_NAME=MyPC-Win' > config/host.conf   # 好きな名前でよい
./sync.sh
```

`config/host.conf` は git 管理外です。`HOST_NAME` があればホスト名の代わりにその名前を使い、一覧には別の PC として並びます。`python3 scan.py --print-host` で、今の環境名を確認できます。

Windows では `python3` が Microsoft Store を開くだけの仮のコマンドのことがあるため、`sync.sh` は動く方（`python3` / `python`）を選んで使います。

### プロジェクトを別 PC へ移動する

[docs/move-project-mac-to-windows.md](docs/move-project-mac-to-windows.md) — Mac のプロジェクトを Windows 環境（WSL）へ移す手順

### `~/dev/` をバックアップする

[docs/backup.md](docs/backup.md) — `scripts/backup-dev.sh` で `~/dev/` を外付けドライブなどへバックアップする手順

## 仕様

- `~/dev/` は読み取りのみ。変更・削除は一切行いません
- PC環境の点検も読み取りのみ。パッケージの更新や設定変更は行いません
- 実行のたびに自分の PC の `data/pc-data/{環境名}/` を全更新します（他 PC のデータは触りません）
- ネストしたプロジェクト（親子両方に `README.md` がある場合）は両方を収集します

## ライセンス

MIT
