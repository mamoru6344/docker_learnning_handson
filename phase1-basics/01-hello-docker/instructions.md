# 01. Hello Docker - 基本コマンド

## 🎯 目標

Dockerの基本コマンドを使って、コンテナを起動・確認する方法を学びます。

## 📝 基本概念

### Dockerイメージとは？
- アプリケーションとその依存関係をパッケージ化したもの
- テンプレートのようなもの（読み取り専用）
- Docker Hubなどのレジストリから取得できる

### Dockerコンテナとは？
- イメージから作成された実行環境
- イメージのインスタンス
- 起動・停止・削除が可能

## 🚀 ハンズオン

### Step 1: Hello Worldを実行

```bash
# 最もシンプルなコンテナを実行
docker run hello-world
```

**何が起こったか？**
1. ローカルに`hello-world`イメージがあるか確認
2. なければDocker Hubからダウンロード（pull）
3. イメージからコンテナを作成
4. コンテナを起動してメッセージを表示
5. コンテナが終了

### Step 2: イメージを確認

```bash
# ダウンロードされたイメージを確認
docker images

# または
docker image ls
```

出力例：
```
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
hello-world   latest    feb5d9fea6a5   2 years ago    13.3kB
```

### Step 3: コンテナの履歴を確認

```bash
# すべてのコンテナ（停止中も含む）を確認
docker ps -a
```

出力例：
```
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      NAMES
abc123def456   hello-world   "/hello"   2 minutes ago    Exited (0) 2 minutes ago    romantic_einstein
```

### Step 4: Ubuntuコンテナを起動（インタラクティブモード）

```bash
# Ubuntuコンテナを対話的に起動
docker run -it ubuntu bash
```

**オプション説明：**
- `-i`: 標準入力を開いたまま（interactive）
- `-t`: 疑似端末を割り当て（tty）
- `ubuntu`: イメージ名
- `bash`: 実行するコマンド

コンテナ内で以下を試してみましょう：

```bash
# コンテナ内で実行
cat /etc/os-release   # OSバージョン確認
ls /                  # ルートディレクトリを確認
touch /tmp/test.txt   # ファイル作成
exit                  # コンテナから退出
```

### Step 5: バックグラウンドでNginxを起動

```bash
# -d: デタッチモード（バックグラウンド実行）
# -p: ポートマッピング（ホスト:コンテナ）
# --name: コンテナに名前を付ける
docker run -d -p 8080:80 --name my-nginx nginx
```

Webブラウザで `http://localhost:8080` にアクセスしてみましょう。
Nginxのウェルカムページが表示されるはずです。

### Step 6: 実行中のコンテナを確認

```bash
# 実行中のコンテナのみ表示
docker ps

# コンテナの詳細情報を表示
docker inspect my-nginx
```

### Step 7: ログを確認

```bash
# コンテナのログを表示
docker logs my-nginx

# リアルタイムでログを追跡（-f: follow）
docker logs -f my-nginx

# Ctrl+C で終了
```

別のターミナルで `http://localhost:8080` にアクセスすると、
ログにアクセス記録が表示されます。

### Step 8: コンテナ内でコマンドを実行

```bash
# 実行中のコンテナ内でコマンドを実行
docker exec my-nginx ls /usr/share/nginx/html

# コンテナ内に入る
docker exec -it my-nginx bash

# コンテナ内で実行
ls /etc/nginx/
cat /etc/nginx/nginx.conf
exit
```

### Step 9: コンテナを停止・削除

```bash
# コンテナを停止
docker stop my-nginx

# 確認（STATUSがExitedになっている）
docker ps -a

# コンテナを削除
docker rm my-nginx

# 確認（コンテナが消えている）
docker ps -a
```

### Step 10: イメージを削除

```bash
# 不要なイメージを削除
docker rmi nginx

# 確認
docker images
```

## 🧹 クリーンアップ

```bash
# すべての停止中コンテナを削除
docker container prune

# 未使用のイメージを削除
docker image prune

# すべてのリソースをクリーンアップ（注意！）
docker system prune -a
```

## 📖 重要コマンドまとめ

| コマンド | 説明 |
|---------|------|
| `docker run` | コンテナを作成・起動 |
| `docker ps` | 実行中のコンテナ一覧 |
| `docker ps -a` | すべてのコンテナ一覧 |
| `docker images` | イメージ一覧 |
| `docker logs` | コンテナのログ表示 |
| `docker exec` | 実行中コンテナ内でコマンド実行 |
| `docker stop` | コンテナを停止 |
| `docker rm` | コンテナを削除 |
| `docker rmi` | イメージを削除 |
| `docker inspect` | 詳細情報を表示 |

## ✅ チェックポイント

以下の質問に答えられるか確認しましょう：

- [ ] イメージとコンテナの違いを説明できますか？
- [ ] `docker run`と`docker exec`の違いは？
- [ ] `-it`オプションは何のために使いますか？
- [ ] `-d`オプションは何のために使いますか？
- [ ] ポートマッピング`-p 8080:80`の意味は？

## 🎓 次のステップ

[02. Basic Dockerfile](../02-basic-dockerfile/instructions.md) に進んで、
自分でDockerイメージを作成してみましょう！
