# 02. Networking - ネットワーク設定

## 🎯 目標

Dockerのネットワーク機能を理解し、コンテナ間通信を実現できるようになります。

## 📝 基本概念

### Dockerネットワークの種類

| ネットワークドライバ | 説明 | 用途 |
|-------------------|------|------|
| **bridge** | デフォルト。同一ホスト内のコンテナ間通信 | 開発環境 |
| **host** | ホストのネットワークを直接使用 | パフォーマンス重視 |
| **none** | ネットワークなし | セキュリティテスト |
| **overlay** | 複数ホスト間のコンテナ通信 | Docker Swarm |

## 🚀 ハンズオン

### Exercise 1: ネットワークの基本

**1. デフォルトネットワークを確認**

```bash
# ネットワーク一覧を表示
docker network ls

# デフォルトのbridgeネットワーク詳細
docker network inspect bridge
```

**2. コンテナのネットワーク情報を確認**

```bash
# Nginxコンテナを起動
docker run -d --name web1 nginx

# ネットワーク情報を確認
docker inspect web1 | grep -A 20 NetworkSettings

# IPアドレスを取得
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web1
```

### Exercise 2: カスタムブリッジネットワーク

**1. カスタムネットワークを作成**

```bash
# カスタムブリッジネットワークを作成
docker network create my-network

# サブネットを指定して作成
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --ip-range 172.20.240.0/20 \
  --gateway 172.20.0.1 \
  custom-network

# 確認
docker network ls
docker network inspect my-network
```

**2. ネットワークに接続してコンテナを起動**

```bash
# my-networkに接続してコンテナを起動
docker run -d --name web-app --network my-network nginx
docker run -d --name db-app --network my-network mysql:8.0 \
  -e MYSQL_ROOT_PASSWORD=password

# 同じネットワーク内のコンテナ同士は名前で通信可能
docker exec web-app ping -c 3 db-app
```

**3. 既存コンテナをネットワークに接続**

```bash
# 新しいコンテナを作成（デフォルトネットワーク）
docker run -d --name standalone nginx

# カスタムネットワークに接続
docker network connect my-network standalone

# 複数ネットワークに接続されていることを確認
docker inspect standalone | grep -A 30 Networks
```

### Exercise 3: 実践的な3層アーキテクチャ

Web、API、DBの3層構成を構築します。

**1. ネットワークを作成**

```bash
# フロントエンド用ネットワーク
docker network create frontend-net

# バックエンド用ネットワーク
docker network create backend-net
```

**2. データベース層（backend-netのみ）**

```bash
docker run -d \
  --name postgres-db \
  --network backend-net \
  -e POSTGRES_PASSWORD=dbpass \
  -e POSTGRES_DB=appdb \
  postgres:15-alpine
```

**3. API層（frontend-netとbackend-netの両方）**

APIアプリケーションを作成：

```bash
mkdir -p api-server
cat > api-server/app.py << 'EOF'
from flask import Flask, jsonify
import psycopg2
import os

app = Flask(__name__)

def get_db_connection():
    return psycopg2.connect(
        host=os.getenv('DB_HOST', 'postgres-db'),
        database=os.getenv('DB_NAME', 'appdb'),
        user=os.getenv('DB_USER', 'postgres'),
        password=os.getenv('DB_PASS', 'dbpass')
    )

@app.route('/api/health')
def health():
    try:
        conn = get_db_connection()
        conn.close()
        return jsonify({'status': 'healthy', 'database': 'connected'})
    except Exception as e:
        return jsonify({'status': 'unhealthy', 'error': str(e)}), 500

@app.route('/api/info')
def info():
    return jsonify({
        'service': 'API Server',
        'version': '1.0',
        'network': 'multi-tier'
    })

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

cat > api-server/requirements.txt << 'EOF'
flask==3.0.0
psycopg2-binary==2.9.9
EOF

cat > api-server/Dockerfile << 'EOF'
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000
CMD ["python", "app.py"]
EOF

# APIイメージをビルド
docker build -t api-server:v1 api-server/

# APIコンテナを起動（2つのネットワークに接続）
docker run -d \
  --name api-server \
  --network backend-net \
  -e DB_HOST=postgres-db \
  api-server:v1

# フロントエンドネットワークにも接続
docker network connect frontend-net api-server
```

**4. Web層（frontend-netのみ）**

Nginx設定を作成：

```bash
mkdir -p web-server
cat > web-server/nginx.conf << 'EOF'
server {
    listen 80;
    server_name localhost;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    location /api/ {
        proxy_pass http://api-server:5000/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF

cat > web-server/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>3-Tier Architecture</title>
    <style>
        body { font-family: Arial; max-width: 800px; margin: 50px auto; padding: 20px; }
        .layer { padding: 20px; margin: 10px 0; border-radius: 5px; }
        .web { background: #e3f2fd; }
        .api { background: #fff3e0; }
        .db { background: #f3e5f5; }
        button { padding: 10px 20px; margin: 5px; cursor: pointer; }
    </style>
</head>
<body>
    <h1>🏗️ Docker 3-Tier Architecture Demo</h1>

    <div class="layer web">
        <h2>📱 Web Layer (Nginx)</h2>
        <p>Network: <code>frontend-net</code></p>
    </div>

    <div class="layer api">
        <h2>⚙️ API Layer (Flask)</h2>
        <p>Networks: <code>frontend-net</code>, <code>backend-net</code></p>
        <button onclick="checkHealth()">Health Check</button>
        <button onclick="getInfo()">Get Info</button>
        <pre id="result"></pre>
    </div>

    <div class="layer db">
        <h2>💾 Database Layer (PostgreSQL)</h2>
        <p>Network: <code>backend-net</code></p>
    </div>

    <script>
        async function checkHealth() {
            const response = await fetch('/api/health');
            const data = await response.json();
            document.getElementById('result').textContent = JSON.stringify(data, null, 2);
        }

        async function getInfo() {
            const response = await fetch('/api/info');
            const data = await response.json();
            document.getElementById('result').textContent = JSON.stringify(data, null, 2);
        }
    </script>
</body>
</html>
EOF

cat > web-server/Dockerfile << 'EOF'
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/
EOF

# Webイメージをビルド
docker build -t web-server:v1 web-server/

# Webコンテナを起動
docker run -d \
  --name web-server \
  --network frontend-net \
  -p 8080:80 \
  web-server:v1
```

**5. 動作確認**

```bash
# ネットワーク構成を確認
docker network inspect frontend-net
docker network inspect backend-net

# ブラウザで http://localhost:8080 にアクセス
# ボタンをクリックしてAPIとDB接続を確認

# コマンドラインで確認
curl http://localhost:8080/api/health
curl http://localhost:8080/api/info
```

**6. セキュリティの確認**

```bash
# Web層からDB層への直接アクセスは不可
docker exec web-server ping -c 1 postgres-db  # 失敗する

# API層からDB層へのアクセスは可能
docker exec api-server ping -c 1 postgres-db  # 成功する
```

### Exercise 4: ネットワークのトラブルシューティング

**1. ネットワーク接続の確認**

```bash
# コンテナ内でnetwork toolsを使う
docker run --rm --network my-network nicolaka/netshoot ping -c 3 web-app

# DNSの動作確認
docker run --rm --network my-network nicolaka/netshoot nslookup web-app

# ポートスキャン
docker run --rm --network my-network nicolaka/netshoot nc -zv web-app 80
```

**2. ネットワークトラフィックの監視**

```bash
# tcpdumpでパケットをキャプチャ
docker run --rm --network my-network nicolaka/netshoot tcpdump -i eth0 -c 10
```

### Exercise 5: ホストネットワークモード

```bash
# ホストネットワークを使用（Linuxのみ）
docker run -d --name host-nginx --network host nginx

# ホストの80番ポートで直接リッスンする
# ポートマッピング不要

# 確認（Linuxの場合）
curl http://localhost:80

# クリーンアップ
docker stop host-nginx
docker rm host-nginx
```

### Exercise 6: Docker Compose での管理（プレビュー）

今後Phase 3で詳しく学びますが、複数コンテナの管理はDocker Composeが便利です：

```bash
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  web:
    image: web-server:v1
    ports:
      - "8080:80"
    networks:
      - frontend
    depends_on:
      - api

  api:
    image: api-server:v1
    networks:
      - frontend
      - backend
    environment:
      - DB_HOST=db
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    networks:
      - backend
    environment:
      - POSTGRES_PASSWORD=dbpass
      - POSTGRES_DB=appdb

networks:
  frontend:
  backend:
EOF

# 一括起動（docker-composeインストール済みの場合）
# docker-compose up -d
```

## 📖 ベストプラクティス

### 1. カスタムネットワークを使う

デフォルトのbridgeではなく、カスタムネットワークを使うことで：
- コンテナ名によるDNS解決が可能
- ネットワークの分離が容易
- より詳細な制御が可能

### 2. ネットワークセグメンテーション

```bash
# 環境ごとにネットワークを分離
docker network create dev-network
docker network create staging-network
docker network create prod-network
```

### 3. 不要なネットワークの削除

```bash
# 使用されていないネットワークを削除
docker network prune
```

## 🧹 クリーンアップ

```bash
# コンテナを停止・削除
docker stop web1 web-app db-app standalone postgres-db api-server web-server 2>/dev/null || true
docker rm web1 web-app db-app standalone postgres-db api-server web-server 2>/dev/null || true

# ネットワークを削除
docker network rm my-network custom-network frontend-net backend-net 2>/dev/null || true

# ディレクトリを削除
rm -rf api-server web-server
rm -f docker-compose.yml
```

## ✅ チェックポイント

- [ ] Dockerネットワークの種類を理解しましたか？
- [ ] カスタムブリッジネットワークを作成できましたか？
- [ ] コンテナ名でDNS解決ができることを確認しましたか？
- [ ] 複数ネットワークに接続する意義を理解しましたか？
- [ ] 3層アーキテクチャを構築できましたか？
- [ ] ネットワークセキュリティの重要性を理解しましたか？

## 🎓 次のステップ

[03. Volumes](../03-volumes/instructions.md) に進んで、
データの永続化を学びましょう！
