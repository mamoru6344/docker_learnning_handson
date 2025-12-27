# 03. Container Operations - コンテナ操作

## 🎯 目標

コンテナのライフサイクル管理と、実践的な操作方法を学びます。

## 📝 基本概念

### コンテナのライフサイクル

```
Created → Running → Paused → Stopped → Removed
    ↓         ↓        ↓         ↓
  start     pause    unpause    rm
           stop/kill
```

## 🚀 ハンズオン

### Exercise 1: コンテナの起動モード

**1. フォアグラウンド実行**

```bash
# フォアグラウンドで実行（ターミナルにログが表示される）
docker run --rm --name fg-nginx -p 8080:80 nginx

# Ctrl+C で停止
# --rm オプションで停止時に自動削除される
```

**2. バックグラウンド実行**

```bash
# デタッチモードで実行
docker run -d --name bg-nginx -p 8080:80 nginx

# コンテナが実行中であることを確認
docker ps

# ログを確認
docker logs bg-nginx
```

**3. ワンショット実行**

```bash
# コマンドを実行したら即終了
docker run --rm alpine echo "Hello Docker"

# 現在時刻を表示
docker run --rm alpine date

# ファイル一覧を表示
docker run --rm alpine ls -la /
```

### Exercise 2: コンテナへのアタッチとデタッチ

**1. 実行中のコンテナにアタッチ**

```bash
# Ubuntuコンテナをバックグラウンドで起動
docker run -dit --name ubuntu-container ubuntu bash

# コンテナにアタッチ
docker attach ubuntu-container

# コンテナ内でコマンド実行
echo "I'm inside the container!"
ls -la

# デタッチ（コンテナは実行し続ける）
# Ctrl+P → Ctrl+Q を押す

# コンテナがまだ実行中であることを確認
docker ps
```

**2. execでコンテナに入る（推奨）**

```bash
# 新しいbashセッションを開始
docker exec -it ubuntu-container bash

# コンテナ内で作業
apt-get update
apt-get install -y curl
curl --version

# exit してもコンテナは実行し続ける
exit

# 確認
docker ps
```

### Exercise 3: コンテナの一時停止と再開

**1. コンテナを一時停止**

```bash
# Nginxコンテナを起動
docker run -d --name pause-test -p 8080:80 nginx

# ブラウザで http://localhost:8080 にアクセスできることを確認

# コンテナを一時停止
docker pause pause-test

# もう一度アクセス → タイムアウトする

# ステータスを確認（Pausedになっている）
docker ps
```

**2. コンテナを再開**

```bash
# コンテナを再開
docker unpause pause-test

# 再度アクセス → 表示される
curl http://localhost:8080
```

### Exercise 4: リソース制限

**1. メモリ制限**

```bash
# メモリを256MBに制限
docker run -d --name limited-nginx \
  --memory="256m" \
  --memory-swap="256m" \
  -p 8080:80 \
  nginx

# リソース使用状況を確認
docker stats limited-nginx --no-stream
```

**2. CPU制限**

```bash
# CPU使用率を50%に制限
docker run -d --name cpu-limited \
  --cpus="0.5" \
  nginx

# stats で確認
docker stats cpu-limited --no-stream
```

**3. すべてのコンテナのリソース監視**

```bash
# リアルタイムで監視
docker stats

# Ctrl+C で終了
```

### Exercise 5: コンテナのネーミングと自動再起動

**1. 自動再起動ポリシー**

```bash
# 常に再起動（ホスト再起動時も）
docker run -d --name always-restart \
  --restart=always \
  nginx

# 失敗時のみ再起動（最大3回）
docker run -d --name restart-on-failure \
  --restart=on-failure:3 \
  nginx

# 再起動ポリシーを確認
docker inspect always-restart | grep -A 5 RestartPolicy
```

**2. コンテナを意図的にクラッシュさせてテスト**

```bash
# 5秒後に終了するコンテナ
docker run -d --name crash-test \
  --restart=on-failure:3 \
  alpine sh -c "sleep 5 && exit 1"

# ログを確認（複数回再起動される）
watch -n 1 "docker ps -a | grep crash-test"

# 10秒ほど待ってから確認
docker logs crash-test
```

### Exercise 6: コンテナ間のリンク（基本）

**1. データベースコンテナを起動**

```bash
# MySQLコンテナを起動
docker run -d --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=testdb \
  mysql:8.0

# 起動を待つ（ログで確認）
docker logs mysql-db --follow

# "ready for connections" が表示されたらCtrl+C
```

**2. MySQLに接続するコンテナを起動**

```bash
# --link オプションでコンテナをリンク（非推奨だが学習用）
docker run -it --rm \
  --link mysql-db:mysql \
  mysql:8.0 \
  mysql -h mysql -u root -prootpass

# MySQL内で実行
SHOW DATABASES;
USE testdb;
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO users VALUES (1, 'Docker User');
SELECT * FROM users;
exit

# 注：--linkは古い方法です。Phase 2でDocker Networkを学びます
```

### Exercise 7: コンテナのコピーとコミット

**1. コンテナからホストへファイルコピー**

```bash
# Nginxの設定ファイルをコピー
docker cp bg-nginx:/etc/nginx/nginx.conf ./nginx.conf

# 確認
cat nginx.conf
```

**2. ホストからコンテナへファイルコピー**

```bash
# カスタムHTMLを作成
echo "<h1>Custom Page</h1>" > custom.html

# コンテナにコピー
docker cp custom.html bg-nginx:/usr/share/nginx/html/custom.html

# 確認
curl http://localhost:8080/custom.html
```

**3. コンテナの変更をイメージとして保存**

```bash
# コンテナに変更を加える
docker exec bg-nginx sh -c "echo '<h1>Modified Nginx</h1>' > /usr/share/nginx/html/modified.html"

# 変更をイメージとしてコミット
docker commit bg-nginx my-custom-nginx:v1

# 新しいイメージを確認
docker images | grep my-custom-nginx

# 新しいイメージからコンテナを起動
docker run -d --name custom-nginx -p 8081:80 my-custom-nginx:v1

# 変更が保存されていることを確認
curl http://localhost:8081/modified.html
```

### Exercise 8: ログ管理

**1. ログの表示オプション**

```bash
# 最新20行のみ表示
docker logs --tail 20 bg-nginx

# タイムスタンプ付きで表示
docker logs -t bg-nginx

# 特定時刻以降のログ
docker logs --since "2024-01-01T00:00:00" bg-nginx

# 最近5分間のログ
docker logs --since 5m bg-nginx
```

**2. ログドライバの設定**

```bash
# JSONファイルドライバ（デフォルト）
docker run -d --name log-json \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx

# ログ設定を確認
docker inspect log-json | grep -A 10 LogConfig
```

## 📖 便利なコマンド集

### コンテナ管理

```bash
# すべてのコンテナを停止
docker stop $(docker ps -q)

# 停止中のコンテナをすべて削除
docker container prune

# すべてのコンテナを強制削除
docker rm -f $(docker ps -aq)

# 特定パターンのコンテナを削除
docker ps -a | grep "nginx" | awk '{print $1}' | xargs docker rm -f
```

### 情報取得

```bash
# コンテナのIPアドレスを取得
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name

# コンテナのポートマッピングを確認
docker port container_name

# コンテナの環境変数を表示
docker exec container_name env

# コンテナのプロセス一覧
docker top container_name
```

### トラブルシューティング

```bash
# コンテナが起動しない場合の調査
docker logs container_name
docker inspect container_name

# コンテナ内のプロセスを確認
docker top container_name

# コンテナのリソース使用状況
docker stats container_name --no-stream

# コンテナの変更ファイルを確認
docker diff container_name
```

## 🧹 クリーンアップ

```bash
# 作成したコンテナをすべて削除
docker stop bg-nginx ubuntu-container pause-test limited-nginx cpu-limited \
  always-restart restart-on-failure crash-test mysql-db custom-nginx 2>/dev/null || true

docker rm bg-nginx ubuntu-container pause-test limited-nginx cpu-limited \
  always-restart restart-on-failure crash-test mysql-db custom-nginx 2>/dev/null || true

# 作成したイメージを削除
docker rmi my-custom-nginx:v1 2>/dev/null || true

# ファイルを削除
rm -f nginx.conf custom.html
```

## ✅ チェックポイント

- [ ] フォアグラウンドとバックグラウンド実行の違いを理解しましたか？
- [ ] `docker attach`と`docker exec`の違いは？
- [ ] コンテナの一時停止と停止の違いは？
- [ ] リソース制限を設定できますか？
- [ ] 自動再起動ポリシーを理解しましたか？
- [ ] コンテナ⇔ホスト間でファイルコピーできますか？
- [ ] ログの表示方法をマスターしましたか？

## 🎓 次のステップ

Phase 1が完了しました！おめでとうございます🎉

[Phase 2: 実践編](../../phase2-practice/README.md) に進んで、
より実践的なDocker活用方法を学びましょう！
