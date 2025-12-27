# 01. Multistage Build - マルチステージビルド

## 🎯 目標

マルチステージビルドを使って、最適化された小さな本番イメージを作成します。

## 📝 基本概念

### マルチステージビルドとは？

1つのDockerfileで複数のステージ（FROM）を使用：
- **ビルドステージ**: コンパイルやビルドツールを含む（大きくてもOK）
- **本番ステージ**: 実行に必要なものだけ（最小限）

**メリット:**
- イメージサイズの大幅削減
- ビルドツールが本番イメージに含まれない
- セキュリティ向上
- 1つのDockerfileで完結

## 🚀 ハンズオン

### Exercise 1: シングルステージ vs マルチステージ

**1. シングルステージ（問題あり）**

```bash
mkdir -p multistage-demo && cd multistage-demo

cat > main.go << 'EOF'
package main

import (
    "fmt"
    "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello from Go! Version: 1.0\n")
}

func main() {
    http.HandleFunc("/", handler)
    fmt.Println("Server starting on :8080...")
    http.ListenAndServe(":8080", nil)
}
EOF

cat > Dockerfile.single << 'EOF'
FROM golang:1.21

WORKDIR /app

COPY main.go .

# ビルド
RUN go build -o server main.go

EXPOSE 8080

CMD ["./server"]
EOF

# ビルド
docker build -t go-single:v1 -f Dockerfile.single .

# サイズ確認
docker images go-single:v1
```

**問題点:**
- イメージサイズが800MB以上
- Goコンパイラなどビルドツールが含まれる
- セキュリティリスクが大きい

**2. マルチステージ（最適化）**

```bash
cat > Dockerfile.multi << 'EOF'
# ============================================
# Stage 1: Builder
# ============================================
FROM golang:1.21 AS builder

WORKDIR /app

COPY main.go .

# 静的リンクでビルド
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o server main.go

# ============================================
# Stage 2: Production
# ============================================
FROM alpine:latest

# セキュリティアップデート
RUN apk --no-cache add ca-certificates

WORKDIR /root/

# ビルド済みバイナリのみコピー
COPY --from=builder /app/server .

EXPOSE 8080

CMD ["./server"]
EOF

# ビルド
docker build -t go-multi:v1 -f Dockerfile.multi .

# サイズ比較
echo "=== Image Size Comparison ==="
docker images | grep "go-"
```

**結果:**
- シングルステージ: ~800MB
- マルチステージ: ~10MB
- **80倍以上の削減！**

### Exercise 2: Node.jsアプリケーション

**TypeScriptアプリをマルチステージでビルド:**

```bash
mkdir -p node-app && cd node-app

cat > package.json << 'EOF'
{
  "name": "typescript-app",
  "version": "1.0.0",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^20.10.0",
    "typescript": "^5.3.2"
  }
}
EOF

cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
EOF

mkdir -p src
cat > src/index.ts << 'EOF'
import express from 'express';

const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.json({
    message: 'Hello from TypeScript!',
    version: '1.0.0',
    timestamp: new Date().toISOString()
  });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
EOF

cat > Dockerfile << 'EOF'
# ============================================
# Stage 1: Dependencies
# ============================================
FROM node:18-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

# すべての依存関係をインストール
RUN npm ci

# ============================================
# Stage 2: Builder
# ============================================
FROM node:18-alpine AS builder

WORKDIR /app

# 依存関係をコピー
COPY --from=dependencies /app/node_modules ./node_modules

# ソースコードをコピー
COPY package*.json tsconfig.json ./
COPY src ./src

# TypeScriptをビルド
RUN npm run build

# 本番用依存関係のみインストール
RUN npm ci --only=production && npm cache clean --force

# ============================================
# Stage 3: Production
# ============================================
FROM node:18-alpine

# 非rootユーザー作成
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs

WORKDIR /app

# 本番用依存関係をコピー
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules

# ビルド済みコードをコピー
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/package.json ./

USER nodejs

EXPOSE 3000

CMD ["node", "dist/index.js"]
EOF

# ビルド
docker build -t typescript-app:v1 .

# 実行
docker run -d -p 3000:3000 --name ts-app typescript-app:v1

# テスト
curl http://localhost:3000

# クリーンアップ
docker rm -f ts-app

cd ..
```

### Exercise 3: Reactアプリケーション

**フロントエンドのマルチステージビルド:**

```bash
mkdir -p react-app && cd react-app

cat > package.json << 'EOF'
{
  "name": "react-docker-app",
  "version": "1.0.0",
  "scripts": {
    "build": "echo 'Building...' && mkdir -p build && echo '<html><body><h1>React App</h1><p>Built with Docker</p></body></html>' > build/index.html"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
EOF

cat > Dockerfile << 'EOF'
# ============================================
# Stage 1: Builder
# ============================================
FROM node:18-alpine AS builder

WORKDIR /app

# 依存関係をインストール
COPY package*.json ./
RUN npm ci

# アプリケーションをビルド
COPY . .
RUN npm run build

# ============================================
# Stage 2: Production with Nginx
# ============================================
FROM nginx:alpine

# Nginx設定をコピー（カスタム設定がある場合）
COPY nginx.conf /etc/nginx/conf.d/default.conf

# ビルド成果物をコピー
COPY --from=builder /app/build /usr/share/nginx/html

# ヘルスチェック
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
EOF

cat > nginx.conf << 'EOF'
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Gzip圧縮
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # セキュリティヘッダー
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
EOF

# ビルド
docker build -t react-app:v1 .

# サイズ確認
docker images react-app:v1

# 実行
docker run -d -p 8080:80 --name react react-app:v1

# テスト
curl http://localhost:8080

# クリーンアップ
docker rm -f react

cd ..
```

### Exercise 4: Python Flaskアプリ

**仮想環境を使ったマルチステージ:**

```bash
mkdir -p flask-app && cd flask-app

cat > requirements.txt << 'EOF'
flask==3.0.0
gunicorn==21.2.0
psycopg2-binary==2.9.9
EOF

cat > app.py << 'EOF'
from flask import Flask, jsonify
import os

app = Flask(__name__)

@app.route('/')
def hello():
    return jsonify({
        'message': 'Hello from Flask!',
        'environment': os.getenv('ENV', 'production')
    })

@app.route('/health')
def health():
    return jsonify({'status': 'healthy'}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

cat > Dockerfile << 'EOF'
# ============================================
# Stage 1: Builder
# ============================================
FROM python:3.11-slim AS builder

# ビルドツールをインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        gcc \
        python3-dev \
        libpq-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# 仮想環境を作成
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# 依存関係をインストール
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ============================================
# Stage 2: Production
# ============================================
FROM python:3.11-slim

# ランタイム依存関係のみインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libpq5 \
    && rm -rf /var/lib/apt/lists/*

# 非rootユーザー作成
RUN useradd -m -u 1001 appuser

WORKDIR /app

# 仮想環境をコピー
COPY --from=builder /opt/venv /opt/venv

# アプリケーションコードをコピー
COPY --chown=appuser:appuser app.py .

USER appuser

ENV PATH="/opt/venv/bin:$PATH"
ENV PYTHONUNBUFFERED=1

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
EOF

# ビルド
docker build -t flask-app:v1 .

# サイズ確認
docker images flask-app:v1

# 実行
docker run -d -p 5000:5000 --name flask flask-app:v1

# テスト
curl http://localhost:5000
curl http://localhost:5000/health

# クリーンアップ
docker rm -f flask

cd ..
```

### Exercise 5: 特定ステージのみビルド

**開発用と本番用で異なるステージを使用:**

```bash
mkdir -p stage-target && cd stage-target

cat > Dockerfile << 'EOF'
FROM node:18-alpine AS base
WORKDIR /app
COPY package*.json ./

# ============================================
# Development Stage
# ============================================
FROM base AS development
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

# ============================================
# Builder Stage
# ============================================
FROM base AS builder
RUN npm ci
COPY . .
RUN npm run build

# ============================================
# Production Stage
# ============================================
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/index.js"]

# ============================================
# Test Stage
# ============================================
FROM base AS test
RUN npm ci
COPY . .
CMD ["npm", "test"]
EOF

# 特定ステージのみビルド
docker build --target development -t myapp:dev .
docker build --target production -t myapp:prod .
docker build --target test -t myapp:test .

# サイズ比較
docker images | grep myapp

cd ..
```

### Exercise 6: BuildKitの高度な機能

**キャッシュマウントとシークレットマウント:**

```bash
mkdir -p buildkit-demo && cd buildkit-demo

cat > Dockerfile << 'EOF'
# syntax=docker/dockerfile:1

FROM node:18-alpine AS base

# ============================================
# Dependencies with cache mount
# ============================================
FROM base AS dependencies

WORKDIR /app

# npmキャッシュをマウント
RUN --mount=type=cache,target=/root/.npm \
    --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    npm ci --only=production

# ============================================
# Builder with secret mount
# ============================================
FROM base AS builder

WORKDIR /app

# シークレット（例：プライベートnpmトークン）をマウント
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .
RUN npm run build

# ============================================
# Production
# ============================================
FROM base AS production

WORKDIR /app

COPY --from=dependencies /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

CMD ["node", "dist/index.js"]
EOF

# BuildKitでビルド
DOCKER_BUILDKIT=1 docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t buildkit-demo:v1 .

cd ..
```

## 📖 ベストプラクティス

### 1. ステージに名前を付ける

```dockerfile
FROM node:18 AS builder  # ✅ 名前あり
FROM node:18            # ❌ 名前なし
```

### 2. 最小限のベースイメージを使用

```dockerfile
# 本番環境
FROM alpine:latest          # ✅ 5MB
FROM scratch               # ✅ 0MB（静的バイナリ用）
FROM node:18-alpine        # ✅ ~170MB
FROM node:18               # ❌ ~1GB
```

### 3. ビルドキャッシュを活用

```dockerfile
# 依存関係ファイルを先にコピー
COPY package*.json ./
RUN npm ci

# ソースコードは後でコピー
COPY . .
```

### 4. セキュリティを考慮

```dockerfile
# 非rootユーザーで実行
RUN adduser -D appuser
USER appuser

# セキュリティアップデート
RUN apk update && apk upgrade
```

## 🧹 クリーンアップ

```bash
cd ..
rm -rf multistage-demo node-app react-app flask-app stage-target buildkit-demo

# イメージを削除
docker rmi go-single:v1 go-multi:v1 typescript-app:v1 react-app:v1 flask-app:v1 \
  myapp:dev myapp:prod myapp:test buildkit-demo:v1 2>/dev/null || true
```

## ✅ チェックポイント

- [ ] マルチステージビルドの利点を理解しましたか？
- [ ] イメージサイズを大幅に削減できましたか？
- [ ] 各言語でマルチステージビルドを実装できますか？
- [ ] 特定ステージのみビルドする方法を理解しましたか？
- [ ] BuildKitの高度な機能を使えますか？

## 🎓 次のステップ

[02. Proxy Configuration](../02-proxy-config/instructions.md) に進みましょう！
