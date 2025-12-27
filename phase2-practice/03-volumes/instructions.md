# 03. Volumes - ボリュームとデータ永続化

## 🎯 目標

Dockerボリュームを使ってデータを永続化し、コンテナ間でデータを共有する方法を学びます。

## 📝 基本概念

### なぜボリュームが必要？

コンテナは **一時的** な存在です：
- コンテナ削除 → データも消える
- コンテナ再起動 → データは残る
- コンテナ再作成 → データは消える

**ボリューム** を使うと：
- データをコンテナの外に保存
- コンテナを削除してもデータは残る
- 複数コンテナでデータ共有が可能

### データ永続化の3つの方法

1. **Volume（ボリューム）** - Dockerが管理（推奨）
2. **Bind Mount（バインドマウント）** - ホストのディレクトリをマウント
3. **tmpfs Mount** - メモリに保存（一時的）

## 🚀 ハンズオン

### Exercise 1: ボリュームなしの場合（データが消える）

**1. データベースコンテナを起動**

```bash
# PostgreSQLコンテナを起動
docker run -d \
  --name postgres-no-volume \
  -e POSTGRES_PASSWORD=password \
  postgres:15-alpine

# データベースに接続してテーブル作成
docker exec -it postgres-no-volume psql -U postgres -c "
  CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
  );
  INSERT INTO users (name) VALUES ('Alice'), ('Bob');
"

# データを確認
docker exec postgres-no-volume psql -U postgres -c "SELECT * FROM users;"
```

**2. コンテナを削除して再作成**

```bash
# コンテナを停止・削除
docker stop postgres-no-volume
docker rm postgres-no-volume

# 同じ設定で再起動
docker run -d \
  --name postgres-no-volume \
  -e POSTGRES_PASSWORD=password \
  postgres:15-alpine

# データが消えていることを確認
docker exec postgres-no-volume psql -U postgres -c "SELECT * FROM users;"
# エラー: relation "users" does not exist

# クリーンアップ
docker rm -f postgres-no-volume
```

### Exercise 2: Named Volume（推奨）

**1. ボリュームを作成**

```bash
# ボリュームを明示的に作成
docker volume create postgres-data

# ボリューム一覧を確認
docker volume ls

# ボリューム詳細を確認
docker volume inspect postgres-data
```

**2. ボリュームを使用してコンテナを起動**

```bash
# ボリュームをマウント
docker run -d \
  --name postgres-with-volume \
  -e POSTGRES_PASSWORD=password \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:15-alpine

# データを作成
docker exec postgres-with-volume psql -U postgres -c "
  CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
  );
  INSERT INTO users (name) VALUES ('Alice'), ('Bob'), ('Charlie');
"

# データを確認
docker exec postgres-with-volume psql -U postgres -c "SELECT * FROM users;"
```

**3. コンテナを削除して再作成（データは残る）**

```bash
# コンテナを削除
docker rm -f postgres-with-volume

# 同じボリュームで再起動
docker run -d \
  --name postgres-restored \
  -e POSTGRES_PASSWORD=password \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:15-alpine

# データが残っていることを確認
docker exec postgres-restored psql -U postgres -c "SELECT * FROM users;"
```

### Exercise 3: Bind Mount（開発環境向け）

**1. ホストのディレクトリをマウント**

```bash
mkdir -p ~/docker-volumes/app-data

# アプリケーションディレクトリを作成
cat > ~/docker-volumes/app-data/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>Bind Mount Demo</title></head>
<body>
    <h1>Hello from Bind Mount!</h1>
    <p>このファイルはホストから直接マウントされています。</p>
</body>
</html>
EOF

# Nginxでマウント
docker run -d \
  --name nginx-bind-mount \
  -p 8080:80 \
  -v ~/docker-volumes/app-data:/usr/share/nginx/html:ro \
  nginx:alpine

# 確認
curl http://localhost:8080
```

**2. ホストでファイルを編集**

```bash
# ホスト側でファイルを更新
cat > ~/docker-volumes/app-data/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>Updated!</title></head>
<body>
    <h1>ファイルが更新されました！</h1>
    <p>リアルタイムで反映されます。</p>
</body>
</html>
EOF

# 即座に反映される
curl http://localhost:8080

# クリーンアップ
docker rm -f nginx-bind-mount
```

### Exercise 4: 複数コンテナでボリューム共有

**1. 共有ボリュームを作成**

```bash
docker volume create shared-data

# Writer コンテナ（データを書き込む）
docker run -d \
  --name writer \
  -v shared-data:/data \
  alpine \
  sh -c 'while true; do echo "$(date): Hello from writer" >> /data/messages.log; sleep 5; done'

# Reader コンテナ（データを読み取る）
docker run -d \
  --name reader \
  -v shared-data:/data:ro \
  alpine \
  sh -c 'tail -f /data/messages.log'

# ログを確認
docker logs -f reader

# Ctrl+C で終了

# クリーンアップ
docker rm -f writer reader
```

### Exercise 5: tmpfs Mount（一時データ）

**1. メモリ上にマウント**

```bash
# tmpfsマウント（機密データの一時保存に便利）
docker run -it --rm \
  --tmpfs /tmp:rw,size=100m,mode=1777 \
  alpine sh

# コンテナ内で
df -h | grep tmp
echo "secret data" > /tmp/secret.txt
cat /tmp/secret.txt
exit

# コンテナ削除でデータも完全に消える（ディスクに残らない）
```

### Exercise 6: 実践例 - WordPress + MySQL

**完全な永続化構成:**

```bash
# ボリューム作成
docker volume create mysql-data
docker volume create wordpress-data

# ネットワーク作成
docker network create wordpress-net

# MySQLコンテナ
docker run -d \
  --name mysql \
  --network wordpress-net \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppassword \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0

# WordPressコンテナ
docker run -d \
  --name wordpress \
  --network wordpress-net \
  -p 8080:80 \
  -e WORDPRESS_DB_HOST=mysql \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppassword \
  -e WORDPRESS_DB_NAME=wordpress \
  -v wordpress-data:/var/www/html \
  wordpress:latest

# 起動を待つ
echo "WordPress起動中... 20秒待機"
sleep 20

# アクセス
echo "http://localhost:8080 にアクセスしてWordPressをセットアップしてください"

# セットアップ後、コンテナを削除して再作成してもデータは残る
# docker rm -f wordpress mysql
# （上記のdocker runコマンドを再実行）
```

### Exercise 7: ボリュームのバックアップとリストア

**1. ボリュームをバックアップ**

```bash
# バックアップ用ディレクトリ
mkdir -p ~/docker-backups

# ボリュームをtarアーカイブとしてバックアップ
docker run --rm \
  -v postgres-data:/source:ro \
  -v ~/docker-backups:/backup \
  alpine \
  tar czf /backup/postgres-data-$(date +%Y%m%d-%H%M%S).tar.gz -C /source .

# バックアップファイルを確認
ls -lh ~/docker-backups/
```

**2. ボリュームをリストア**

```bash
# 新しいボリュームを作成
docker volume create postgres-data-restored

# バックアップから復元
docker run --rm \
  -v postgres-data-restored:/target \
  -v ~/docker-backups:/backup \
  alpine \
  sh -c "cd /target && tar xzf /backup/postgres-data-*.tar.gz"

# 復元したボリュームでコンテナを起動
docker run -d \
  --name postgres-restored-test \
  -e POSTGRES_PASSWORD=password \
  -v postgres-data-restored:/var/lib/postgresql/data \
  postgres:15-alpine

# データが復元されているか確認
docker exec postgres-restored-test psql -U postgres -c "SELECT * FROM users;"
```

### Exercise 8: ボリュームのクリーンアップ

**1. 使用していないボリュームを削除**

```bash
# 使用していないボリュームを表示
docker volume ls -f dangling=true

# 未使用ボリュームを一括削除
docker volume prune

# 特定のボリュームを削除
docker volume rm postgres-data-restored

# すべてのボリュームを強制削除（注意！）
# docker volume rm $(docker volume ls -q)
```

## 📖 ベストプラクティス

### 1. Volume vs Bind Mount の使い分け

```bash
# 本番環境：Volume（Dockerが管理）
docker run -v postgres-data:/var/lib/postgresql/data postgres

# 開発環境：Bind Mount（ソースコード編集）
docker run -v $(pwd)/src:/app/src node:18

# 設定ファイル：Bind Mount（読み取り専用）
docker run -v $(pwd)/config.yml:/etc/app/config.yml:ro app
```

### 2. ボリュームドライバの活用

```bash
# ローカルドライバ（デフォルト）
docker volume create my-volume

# NFSボリューム（ネットワークストレージ）
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/path/to/dir \
  nfs-volume

# AWS EBS（クラウド環境）
# docker volume create --driver rexray/ebs my-ebs-volume
```

### 3. 権限管理

```bash
# 読み取り専用マウント
docker run -v my-data:/data:ro alpine

# 特定のUID/GIDでマウント
docker run \
  --user 1000:1000 \
  -v my-data:/data \
  alpine
```

### 4. Docker Composeでの定義

```yaml
version: '3.8'

services:
  db:
    image: postgres:15
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro

  app:
    image: node:18
    volumes:
      - ./src:/app/src  # 開発時のホットリロード
      - app-logs:/app/logs  # ログ永続化
      - /app/node_modules  # node_modulesは除外

volumes:
  postgres-data:
    driver: local
  app-logs:
    driver: local
```

## 🧪 トラブルシューティング

### ボリュームのサイズ確認

```bash
# ボリュームの実際のサイズを確認
docker system df -v

# 特定ボリュームのサイズ
docker run --rm -v postgres-data:/data alpine du -sh /data
```

### ボリューム内のファイル確認

```bash
# ボリュームの内容を確認
docker run --rm -v postgres-data:/data alpine ls -la /data

# ファイルを検索
docker run --rm -v postgres-data:/data alpine find /data -name "*.conf"
```

## 🧹 クリーンアップ

```bash
# コンテナを停止・削除
docker rm -f postgres-restored postgres-restored-test wordpress mysql 2>/dev/null || true

# ボリュームを削除
docker volume rm postgres-data postgres-data-restored mysql-data wordpress-data shared-data 2>/dev/null || true

# ネットワークを削除
docker network rm wordpress-net 2>/dev/null || true

# バックアップファイルを削除
rm -rf ~/docker-volumes ~/docker-backups
```

## ✅ チェックポイント

- [ ] Volume、Bind Mount、tmpfsの違いを理解しましたか？
- [ ] Named Volumeを作成できますか？
- [ ] ボリュームを使ってデータを永続化できますか？
- [ ] 複数コンテナでボリュームを共有できますか？
- [ ] ボリュームのバックアップとリストアができますか？
- [ ] 読み取り専用マウントを使えますか？

## 🎓 次のステップ

[04. Logs](../04-logs/instructions.md) に進んで、
ログ管理を学びましょう！
