# dev-management — Claude 向けガイド

## このプロジェクトの目的

`~/dev/` 配下の全プロジェクトをスキャンし、複数 PC にまたがる開発状況を一元管理するツール。
`scan.py` を実行すると `data/` にプロジェクト情報が集約され、Claude がそれを読んで質問に答えられる。

## セットアップ状況の確認

まず `data/` ディレクトリの状態を確認すること。

```bash
ls data/
```

### パターン A: `data/` が存在しない（このPCでの初回セットアップ）

プライベートリポジトリを `data/` としてクローンする:

```bash
git clone https://github.com/{your-username}/dev-management-data.git data
```

クローン後、スキャンを実行:

```bash
python3 scan.py
```

このPCのデータを push:

```bash
cd data
git add pc-data/
git commit -m "scan: $(scutil --get LocalHostName 2>/dev/null || hostname) $(date +%Y-%m-%d)"
git push origin main
cd ..
```

### パターン B: `data/` は存在するがスキャンが古い

最新データに更新してからスキャン:

```bash
./sync.sh
```

### パターン C: スキャン済みで最新の状態

そのまま質問に答えられる状態。必要に応じて再スキャンを促す。

### バックアップのリマインド（起動時に毎回）

セッションの最初に、このPCの `logs/backup.log` の最後の行を確認する（`tail -1 logs/backup.log`）。

- 最後の実行から **30 日以上**たっている、またはログが無いときは、最初の返答でバックアップを勧める（目安は月 1 回）。実行はユーザーが行う（手順は `docs/backup.md`）
- 30 日未満なら何も言わなくてよい
- 結果が `失敗(rc=...)` なら、日数に関係なく伝える

---

## プロジェクト情報の読み方

セットアップ完了後、ユーザーから質問があった場合は以下を読む:

1. `data/index.md` — 全 PC 統合のプロジェクト一覧（PC 名・Main 判定・説明）
2. `data/pc-data/{hostname}/index.md` — 特定 PC のみの一覧（`{hostname}` は環境名。ふつうはホスト名だが、`config/host.conf` の `HOST_NAME` で別の名前にした環境もある）
3. `data/pc-data/{hostname}/projects/{key}/README.md` — 個別プロジェクトの詳細
4. `data/pc-data/{hostname}/projects/{key}/tree.txt` — ディレクトリ構成
5. `data/pc-data/{hostname}/env.md` — その PC の OS の更新状況と暗号まわり（SSH 鍵の種類・OpenSSH / OpenSSL のバージョン）（`env.json` は機械で読む用）
6. `data/pc-data/{hostname}/packages.txt` — その PC に入っているパッケージの一覧（apt / Homebrew）

`Description` 列は、`pmo/README.md` の「目的」の節を優先して取る（プロジェクトのコンセプトは pmo 側にある）。
ルートの `README.md` はそのプロジェクトで作ったツール（手段）の説明なので、pmo に目的が書かれていないときだけ使う。

同じ PC の WSL と Windows（C ドライブの `dev`）は、別の環境（別の列）として並ぶ。Windows ネイティブの環境は OS を点検しない（同じ PC の WSL 側で点検する）。

`Main` 列が `YES` のプロジェクトは、そのPCに `pmo/` ディレクトリがある（＝メインの開発場所）。

### プロジェクトに言及するときのルール

プロジェクトを指すときは、必ずその**開発場所（`pmo/` があるPC＝Main のPC）を明記する**こと。

- 例: 「example-project（開発場所: <PC名> の `~/dev/example-project/`）」
- どのPCにも `pmo/` がない場合は、存在するPC名を挙げた上で「Main 未設定」と明記する
- ユーザーは複数PCを使い分けているため、どのPCで Claude を立ち上げるべきかが常に分かる状態にする

---

## scan.py コマンドリファレンス

```bash
python3 scan.py               # ~/dev/ をスキャン → data/ を更新
python3 scan.py --merge-only  # スキャンなし、index.md だけ再生成（git pull 後に使う）
```

---

## data/ リポジトリの同期手順（日常運用）

```bash
./sync.sh             # スキャン → commit → 他PCの最新を取得 → index.md 再生成 → push
./sync.sh --skip-env  # scan.py のオプションはそのまま渡せる
```

ユーザーから「再スキャンして」と言われたら `./sync.sh` を実行し、終わったら「PC環境」を報告する。

---

## PC環境の点検

`scan.py` はプロジェクトのスキャンと一緒に、その PC の OS の更新状況を点検して記録する（Ubuntu の apt / WSL から見た Windows Update / macOS のソフトウェアアップデート）。

- **スキャンのたびに、`data/index.md` の「PC環境」を全 PC 分報告する。** 良し悪しの判断基準は設けず、最終更新日と更新待ちの件数をそのまま伝える
- 暗号まわり（`data/index.md` の「暗号」の表: SSH 鍵の種類、OpenSSH / OpenSSL のバージョン、SSH の量子耐性の鍵交換、git リモートのプロトコルごとのプロジェクト数。プロジェクトごとのプロトコルは各 PC の `index.md` の `Remote` 列）も、「PC環境」と一緒に全 PC 分報告する。量子コンピュータへの備えなどの相談を受けたら、まずこの表を見る
- 他 PC の記録は「その PC で最後に点検した時点」の情報であることを添える。apt の更新待ちは、最後に `apt update` した時点の情報
- 脆弱性の相談を受けたら、まず各 PC の `packages.txt` / `env.md` で照合する。記録にないものは、このPCで読み取り専用のコマンドで確認する（他 PC の分は、その PC での確認方法を伝える）
- 点検項目を増やすとき（OS 以外のツールなど）は、ユーザーと相談してから追加する

---

## 重要な制約

- `~/dev/` を Claude が直接参照することは禁止。`scan.py` 経由でのみアクセスする
- `data/index.md` は push しない（`.gitignore` で除外済み）。各PCでローカル再生成する
- `data/pc-data/{自分の環境名}/` 以外は削除・変更しない（自分の環境名は `python3 scan.py --print-host` で分かる）

---

## このリポジトリの役割と境界

**ここはPMO（Project Management Office）であり、実作業の場ではない。**

- やること: プロジェクトの状況把握・課題の整理・次にやることの検討・PC環境（OS の更新・脆弱性への対応状況）の点検と記録
- やること: `~/dev/` のバックアップスクリプト（`scripts/backup-dev.sh`、使い方は `docs/backup.md`）の保守
  - バックアップ先などこのPC特有の値は `config/backup.conf`（git 管理外）に置き、公開リポジトリには書かない
  - スクリプトの実行（`check` モードも `~/dev/` を走査するため）と、`~/dev/` へのシンボリックリンク作成・原本の退避はユーザーが行う。手順とコマンドを伝える
- やらないこと: 各プロジェクトのコードを書く・ファイルを編集する・コミットする（上記のバックアップスクリプトと、このリポジトリ自身を除く）
- やらないこと: PC環境を変更する（パッケージの更新・インストール・設定変更など）。必要な作業は、手順とコマンドを伝えてユーザーに実行してもらう

実際の作業は、各プロジェクトのディレクトリ（`~/dev/{project-name}/`）で Claude を別途立ち上げて行う。
ユーザーが「〇〇をやろう」と決めたら、そのプロジェクトのディレクトリで Claude を起動するよう促すこと。
