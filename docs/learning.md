# 学習ノート

各ステップで学んだことをまとめる。
Claude が下書きし、自分で読んで分かりやすい言葉に直していく。

---

## ステップ 1: 必要な道具（2026-11-12）

### 課題から逆算すると、なぜこの道具が必要か

```mermaid
flowchart LR
    A["課題: Docker で MySQL を起動する"] --> D["Docker<br/>箱（コンテナ）を作って動かす"]
    A --> C["Docker Compose<br/>箱の作り方メモを読んで動かす"]
    B["課題: GitHub で管理する"] --> G["Git<br/>変更の記録係"]
```

| 道具 | ひとことで言うと | 確認したバージョン |
|---|---|---|
| Git | ファイルの変更を記録する係 | 2.49.0 |
| Docker | アプリを「箱（コンテナ）」に入れて動かす道具 | 29.6.2 |
| Docker Compose | 箱の作り方メモ（設定ファイル）を読んで、まとめて動かす道具 | v5.3.1 |

### 道具があるかの確かめ方

道具に「バージョンは？」と聞く。答えが返ってくればインストールされている。
`command not found` と出たら、入っていない。

```bash
git --version            # Git に聞く
docker --version         # Docker に聞く
docker compose version   # Docker Compose に聞く（ここだけ "--" が付かない）
```

実務では、新しいプロジェクトに参加したら最初にこれを確認する。
README に「必要な道具とバージョン」が書いてあることが多い。

### Docker は「受付係」と「工場」に分かれている

```mermaid
flowchart LR
    T["ターミナル<br/>docker コマンド<br/>（受付係 = クライアント）"] -- お願い --> E["Docker エンジン<br/>（工場 = デーモン）<br/>Docker Desktop を起動すると動く"]
    E -- 結果 --> T
```

- **クライアント（受付係）**: ターミナルで打つ `docker` コマンドのこと
- **デーモン（工場）**: 裏で待機して、実際にコンテナを作ったり動かしたりするプログラム

| コマンド | Docker Desktop が止まっているとき |
|---|---|
| `docker --version` | 答えが返る（受付係が自分の版を言うだけなので） |
| `docker ps` / `docker run` など | エラーになる（工場に頼む必要があるので） |

止まっているときに出るエラー:

```
Cannot connect to the Docker daemon at unix:///... Is the docker daemon running?
```

→ **「Docker Desktop を起動し忘れているかも」と考える。**

### Git: ブランチの使い方

- `git switch -c <名前>` … 新しいブランチを作って、そこに移る（`-c` = create）
- ターミナルの行頭の `git:(○○)` に、今いるブランチが表示される。作業の前に見るクセをつける
- PR でマージしたブランチは、消しても中身は `main` に残る。実務ではマージ後に消すのが普通

### 参考リンク

- Docker 公式「Docker のアーキテクチャ」: https://docs.docker.com/get-started/docker-overview/#docker-architecture
- Docker 公式 `docker version`: https://docs.docker.com/reference/cli/docker/version/
- Docker 公式 Docker Compose とは: https://docs.docker.com/compose/
- Pro Git（日本語）ブランチとは: https://git-scm.com/book/ja/v2/Git-のブランチ機能-ブランチとは

---

## ステップ 2: イメージとコンテナ（2026-11-14）

### たとえ: たい焼きの型と、焼けたたい焼き

```mermaid
flowchart LR
    H["Docker Hub<br/>（ネット上の型置き場）"] -- "ダウンロード（pull）" --> I["イメージ<br/>= たい焼きの型<br/>例: mysql:8.4"]
    I -- "起動（run）" --> C1["コンテナ 1<br/>= 焼けたたい焼き"]
    I -- "起動（run）" --> C2["コンテナ 2"]
```

| | イメージ | コンテナ |
|---|---|---|
| たとえ | たい焼きの型（設計図） | 焼けたたい焼き（実物） |
| 動く？ | 動かない | **この中で MySQL が動く** |
| 変更 | できない（読み取り専用） | できる（データを入れたりする） |
| 数 | 1 つ | 同じイメージから何個でも作れる |
| 消すと？ | — | コンテナを消しても、イメージは残る |

- `mysql:8.4` の `:8.4` の部分は **タグ**。「どのバージョンの型か」を示す名札

### 手元にあるものを見るコマンド

| コマンド | 何を見る？ |
|---|---|
| `docker images` | 手元にある**イメージ**の一覧（型の棚） |
| `docker ps` | **動いている**コンテナの一覧 |
| `docker ps -a` | **止まっているもの**も含めた、全部のコンテナの一覧（`-a` = all） |

どれも「見るだけ」なので、打っても何も変わらない。

結果の見方:

- `docker images` の `EXTRA` 列の `U` = In Use。**このイメージから作ったコンテナがある**という印
- `docker ps -a` の `STATUS` 列
  - `Up ...` = 動いている
  - `Exited ...` = 止まっている（`docker ps` だけだと表示されない）

実務では「ちゃんと動いてる？」と思ったら、まず `docker ps` を打つ。トラブル時の最初の確認。

### 参考リンク

- Docker 公式 What is an image?: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/
- Docker 公式 What is a container?: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/
- Docker Hub MySQL 公式イメージ: https://hub.docker.com/_/mysql
- CircleCI「Docker のイメージとコンテナ: どう違う？」(2022): https://circleci.com/ja/blog/docker-image-vs-container/
- Zenn「Dockerと仮想化の基本整理【初心者向けまとめ】」(2025): https://zenn.dev/kmj13/articles/docker_virtualization_ja
- Docker 公式 `docker image ls`（= `docker images`）: https://docs.docker.com/reference/cli/docker/image/ls/
- Docker 公式 `docker container ls`（= `docker ps`）: https://docs.docker.com/reference/cli/docker/container/ls/

### MySQL のバージョンとタグの選び方

| 系統 | 特徴 | Docker Hub のタグ（2026-11 時点） |
|---|---|---|
| LTS（長期サポート版） | 機能は変わらず修正だけ入る。サポートが長い（約 8 年） | `9.7`（= `lts`）、`8.4` |
| Innovation（新機能版） | 新機能が入る。次の版が出たらサポート終了 | `26.10`（= `innovation` = `latest`） |

- 2026 年 7 月から、バージョン番号が「年.月」の形になった（`26.10` = 2026 年 10 月版）。`9.7` が連番のラスト
- `latest` は貼り替えられ続ける名札。ダウンロードした時期で中身が変わるので、実務では使わず `mysql:9.7` のように番号を書く
- 今回は **`mysql:9.7`** を使うことにした（本番環境でも選ばれやすい安定版）

参考: MySQL 公式 Innovation and LTS: https://dev.mysql.com/doc/refman/26.10/en/mysql-releases.html

---

## ステップ 2: docker compose と普通の docker の違い（2026-12-17）

### 課題から逆算すると

課題(1)「Docker で MySQL のコンテナを起動する」には、Docker に次のことを伝える必要がある。

- どのイメージ（型）を使うか → `mysql:9.7`
- パスワード
- パソコンのどの窓口（ポート）とつなぐか
- データの保存場所

伝え方は 2 通りある。

- **普通の docker**（`docker run`）: 全部を 1 本の長いコマンドにして、毎回打つ
- **docker compose**: 全部をファイル（箱の作り方メモ）に書いておき、`docker compose up -d` で読ませる

### Compose は「メモを読んで翻訳する係」

```mermaid
flowchart LR
    R["docker run ...<br/>（全部を口で伝える）"] --> E["Docker エンジン<br/>（同じ工場）"]
    U["docker compose up -d"] --> F["compose.yaml<br/>（箱の作り方メモ）"]
    F -- 翻訳 --> E
```

- **動いている Docker エンジンは同じ**。違うのは「口で伝えるか、メモに書くか」だけ
- `docker compose up -d` は、**今いるフォルダの `compose.yaml` を自動で探して読む**。なので、そのフォルダで打つ

### 例: 同じコンテナを 2 通りで作る（PostgreSQL の例）

```bash
# 普通の docker
docker run -d --name my-postgres -e POSTGRES_PASSWORD=secret -p 5432:5432 -v pg-data:/var/lib/postgresql/data postgres:17
```

```yaml
# docker compose（compose.yaml）
services:
  db:
    image: postgres:17                 # ← 最後の postgres:17
    container_name: my-postgres        # ← --name
    environment:                       # ← -e
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:                             # ← -p
      - "5432:5432"
    volumes:                           # ← -v
      - pg-data:/var/lib/postgresql/data

volumes:
  pg-data:
```

### 違いのまとめ

| | 普通の docker | docker compose |
|---|---|---|
| 設定を書く場所 | コマンド（流れて消える） | ファイル（残る・Git で共有できる） |
| 起動 | 長い `docker run ...` | `docker compose up -d` |
| 止めて片付ける | `docker stop` → `docker rm` | `docker compose down` で一発 |
| もう一度起動すると | 名前がかぶってエラー | 変わったところだけ反映 |
| パスワード | コマンドに直接書く（履歴に残る） | `.env` から読める |
| 複数の箱 | 1 個ずつ。通り道（ネットワーク）も自分で作る | まとめて起動。通り道は自動で、**サービス名で呼び合える** |

### 実務での使われ方

- `git clone` → `docker compose up -d` だけで、チーム全員が同じ環境を手元に作れる
- Web アプリと DB をセットで起動し、アプリからは `db` のようなサービス名で DB を呼ぶ
- `docker ps -a` で見た `g-ranche-app-db-1` は Compose が付けた名前。「プロジェクト名 + サービス名 + 番号」

### 細かいけど大事なこと

- ファイル名は **`compose.yaml` が今のおすすめ**。`docker-compose.yml` は昔の名前（今も読める。両方あると `compose.yaml` が優先）
- コマンドは `docker compose`（スペース）。`docker-compose`（ハイフン）は古い書き方

### パスワードを GitHub に載せない仕組み

**2 つそろって初めて漏れない。**

1. パスワードの本体は `.env` に書き、`compose.yaml` からは `${...}` で読むだけにする
2. `.gitignore`（Git に無視させるファイルの一覧）に `.env` と書いておく

```mermaid
flowchart LR
    C["compose.yaml<br/>PASSWORD: ${PASSWORD}"] -- GitHub に載る --> GH["GitHub"]
    ENV[".env<br/>PASSWORD=本物"] -- ".gitignore で無視" --x GH
    ENV -- 読み込み --> C
```

- `.env` を読むだけだと、`git add .` したときに `.env` も一緒に載ってしまう。だから `.gitignore` が必要
- 実務では、値を空にした見本 **`.env.example`** を GitHub に載せる。新しく入った人はコピーして `.env` を作る

### 参考リンク（2026-12-17 に開けることと内容を確認済み）

- Docker 公式 Run a multi-container app with Compose（`docker run` → `compose.yaml` の流れ。題材が MySQL）: https://docs.docker.com/learn/content/run-a-multi-container-app-with-compose/
- Docker 公式 How Compose works（ファイル名は `compose.yaml` が推奨）: https://docs.docker.com/compose/intro/compose-application-model/
- Docker 公式 Networking in Compose（サービス名で呼び合える）: https://docs.docker.com/compose/how-tos/networking/
- Docker 公式 Variable interpolation（`.env` から値を読む）: https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
- Docker 公式 `docker container run`: https://docs.docker.com/reference/cli/docker/container/run/

---

## ステップ 2: `.gitignore` と `.env.example`（2026-12-17）

### 全体図

```mermaid
flowchart LR
    GI[".gitignore<br/>中身: .env"] -- "無視して" --> ENV
    EX[".env.example<br/>MYSQL_ROOT_PASSWORD=（空）<br/>GitHub に載せる"] -- "cp .env.example .env" --> ENV[".env<br/>MYSQL_ROOT_PASSWORD=本物<br/>自分の PC だけ"]
```

### `.gitignore`

- Git に無視させるファイルの一覧。1 行に 1 つ書く。`#` で始まる行はコメント
- `.env` と書くと、**名前がぴったり `.env` のファイル**が Git の管理から外れる → コミットにも push にも入らない
  - `.env` は拡張子ではなく、ファイル名そのもの
  - `.env.example` や `local.env` は名前が違うので無視されない（`*.env` と書けば `.env` で終わるもの全部）
- ファイル名の先頭の `.` は「隠しファイル」の印
- 確認方法: `.env` を作って `git status` を打ち、一覧に出てこなければ無視されている

### `.env` と `.env.example` の違い（キーとバリュー）

| | キー（項目名） | バリュー（値） | GitHub |
|---|---|---|---|
| `.env.example` | 書いてある | 空 | 載せる（秘密が入っていないので安全） |
| `.env` | 書いてある | 本物のパスワード | 載せない（自分の PC だけ） |

- `.env.example` は「形（フォーマット）」を見せる見本。新しく入った人が「`.env` にはこのキーを書けばいい」と分かる
- `MYSQL_ROOT_PASSWORD` は自分で決めた名前ではなく、MySQL 公式イメージが決めている名前

### 手元の PC で `.env` を作る手順

1. 見本をコピーして、名前を `.env` にする

   ```bash
   cp .env.example .env    # cp = copy。コピーしながら名前も付けられる
   ```

   - `touch .env` だと中身が空っぽのファイルになり、キーを自分で書く手間が増える
   - `mv`（名前を変える）は使わない。見本がなくなってしまうので、**見本は残してコピーを作る**
2. `.env` をエディタで開き、`=` の右にパスワードを書く（`=` の前後にスペースは入れない）
   - 空のままだと、MySQL のコンテナは「パスワードが指定されていない」とエラーで止まる

### 参考リンク

- Docker Hub MySQL 公式イメージ（`MYSQL_ROOT_PASSWORD` の説明）: https://hub.docker.com/_/mysql
- Docker 公式 Variable interpolation（`.env` から値を読む）: https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
