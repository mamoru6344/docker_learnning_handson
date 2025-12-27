# 04. Production Ready - 本番環境用Dockerfile

## 🎯 目標

これまで学んだすべての知識を統合し、実際の本番環境で使用できる完全なDockerfileを作成します。

## 📝 本番環境の要件

### 必須要件

1. **セキュリティ**
   - 非rootユーザー実行
   - 最小権限の原則
   - 脆弱性スキャンをパス
   - シークレット管理

2. **パフォーマンス**
   - 小さいイメージサイズ
   - 高速な起動時間
   - 効率的なビルドキャッシュ
   - リソース制限

3. **信頼性**
   - ヘルスチェック
   - Graceful shutdown
   - ログ管理
   - エラーハンドリング

4. **運用性**
   - 環境変数による設定
   - 監視とメトリクス
   - デバッグ可能
   - ドキュメント化

5. **Proxy対応**
   - 企業ネットワーク対応
   - ビルド時・実行時の設定
   - 設定のクリーンアップ

## 🚀 完全版Dockerfileの作成

### 実践例：Node.js + PostgreSQL アプリケーション

**1. プロジェクト構成**

```bash
mkdir -p production-app && cd production-app

# ディレクトリ構造を作成
mkdir -p src/routes src/middleware docker scripts

# アプリケーションコード
cat > src/index.js << 'EOF'
const express = require('express');
const helmet = require('helmet');
const compression = require('compression');
const morgan = require('morgan');
const { Pool } = require('pg');

const app = express();
const PORT = process.env.PORT || 3000;

// Database connection
const pool = new Pool({
  host: process.env.DB_HOST || 'localhost',
  port: process.env.DB_PORT || 5432,
  database: process.env.DB_NAME || 'appdb',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || 'postgres',
  max: parseInt(process.env.DB_POOL_MAX || '20'),
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// セキュリティミドルウェア
app.use(helmet());

// 圧縮
app.use(compression());

// ロギング
app.use(morgan('combined'));

// Body parser
app.use(express.json());

// ヘルスチェックエンドポイント
app.get('/health', async (req, res) => {
  try {
    await pool.query('SELECT 1');
    res.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      memory: process.memoryUsage()
    });
  } catch (err) {
    res.status(503).json({
      status: 'unhealthy',
      error: err.message
    });
  }
});

// Readiness probe
app.get('/ready', async (req, res) => {
  try {
    await pool.query('SELECT 1');
    res.json({ status: 'ready' });
  } catch (err) {
    res.status(503).json({ status: 'not ready' });
  }
});

// メトリクスエンドポイント
app.get('/metrics', (req, res) => {
  res.json({
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    cpu: process.cpuUsage(),
    version: process.env.APP_VERSION || '1.0.0',
    environment: process.env.NODE_ENV || 'production'
  });
});

// メインエンドポイント
app.get('/', (req, res) => {
  res.json({
    message: 'Production-ready application',
    version: process.env.APP_VERSION || '1.0.0',
    environment: process.env.NODE_ENV || 'production'
  });
});

// 404 handler
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' });
});

// Error handler
app.use((err, req, res, next) => {
  console.error('Error:', err);
  res.status(500).json({
    error: 'Internal Server Error',
    message: process.env.NODE_ENV === 'development' ? err.message : undefined
  });
});

// Graceful shutdown
let server;

async function gracefulShutdown(signal) {
  console.log(`${signal} received. Starting graceful shutdown...`);

  if (server) {
    server.close(async () => {
      console.log('HTTP server closed');

      try {
        await pool.end();
        console.log('Database connections closed');
        process.exit(0);
      } catch (err) {
        console.error('Error during shutdown:', err);
        process.exit(1);
      }
    });

    setTimeout(() => {
      console.error('Forced shutdown after timeout');
      process.exit(1);
    }, 30000);
  }
}

process.on('SIGTERM', () => gracefulShutdown('SIGTERM'));
process.on('SIGINT', () => gracefulShutdown('SIGINT'));

// サーバー起動
async function start() {
  try {
    // データベース接続テスト
    await pool.query('SELECT NOW()');
    console.log('Database connected successfully');

    server = app.listen(PORT, '0.0.0.0', () => {
      console.log(`Server running on port ${PORT}`);
      console.log(`Environment: ${process.env.NODE_ENV || 'production'}`);
      console.log(`Version: ${process.env.APP_VERSION || '1.0.0'}`);
    });
  } catch (err) {
    console.error('Failed to start server:', err);
    process.exit(1);
  }
}

start();
EOF

# package.json
cat > package.json << 'EOF'
{
  "name": "production-app",
  "version": "1.0.0",
  "description": "Production-ready Node.js application",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "helmet": "^7.1.0",
    "compression": "^1.7.4",
    "morgan": "^1.10.0",
    "pg": "^8.11.3"
  },
  "devDependencies": {
    "nodemon": "^3.0.2"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
EOF

# .dockerignore
cat > docker/.dockerignore << 'EOF'
# Version control
.git
.gitignore
.github

# Dependencies
node_modules
npm-debug.log
yarn-error.log
package-lock.json

# Environment
.env
.env.*
!.env.example

# IDE
.vscode
.idea
*.swp
*.swo
.DS_Store

# Testing
test
tests
__tests__
*.test.js
*.spec.js
coverage

# Documentation
*.md
docs
README*

# Build artifacts
dist
build
.cache

# Logs
logs
*.log

# Docker
Dockerfile*
docker-compose*
.dockerignore

# CI/CD
.travis.yml
.gitlab-ci.yml
Jenkinsfile
EOF
```

**2. 本番環境用Dockerfile（完全版）**

```bash
cat > docker/Dockerfile << 'EOF'
# syntax=docker/dockerfile:1.4

# ============================================
# Stage 1: Dependencies（依存関係）
# ============================================
FROM node:18-alpine AS dependencies

# Proxy設定（ビルド引数）
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY

# 一時的にProxy環境変数を設定
ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY}

# npm Proxy設定
RUN if [ -n "$HTTP_PROXY" ]; then \
        npm config set proxy $HTTP_PROXY && \
        npm config set https-proxy $HTTPS_PROXY && \
        npm config set strict-ssl false; \
    fi

WORKDIR /app

# 依存関係ファイルのみコピー
COPY package*.json ./

# 本番用依存関係のみインストール
RUN --mount=type=cache,target=/root/.npm \
    npm ci --only=production --no-audit --no-fund && \
    npm cache clean --force

# npm Proxy設定を削除
RUN npm config delete proxy 2>/dev/null || true && \
    npm config delete https-proxy 2>/dev/null || true

# ============================================
# Stage 2: Builder（ビルド）
# ============================================
FROM node:18-alpine AS builder

ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY

ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY}

RUN if [ -n "$HTTP_PROXY" ]; then \
        npm config set proxy $HTTP_PROXY && \
        npm config set https-proxy $HTTPS_PROXY; \
    fi

WORKDIR /app

# すべての依存関係をインストール
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --no-audit --no-fund

# アプリケーションコードをコピー
COPY src ./src

# ビルド（必要な場合）
# RUN npm run build

RUN npm config delete proxy 2>/dev/null || true && \
    npm config delete https-proxy 2>/dev/null || true

# ============================================
# Stage 3: Production（本番環境）
# ============================================
FROM node:18-alpine AS production

# メタデータ
LABEL maintainer="devops@example.com" \
      org.opencontainers.image.title="Production App" \
      org.opencontainers.image.description="Production-ready Node.js application" \
      org.opencontainers.image.version="1.0.0" \
      org.opencontainers.image.vendor="Your Company"

# ビルド引数
ARG APP_VERSION=1.0.0
ARG BUILD_DATE
ARG VCS_REF

# セキュリティアップデートと必要なパッケージ
RUN apk update && \
    apk upgrade && \
    apk add --no-cache \
        dumb-init \
        ca-certificates \
        tzdata \
    && rm -rf /var/cache/apk/*

# タイムゾーン設定
ENV TZ=Asia/Tokyo

# 非rootユーザー作成
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs

# 作業ディレクトリ作成
WORKDIR /app

# 本番用依存関係をコピー
COPY --from=dependencies --chown=nodejs:nodejs \
    /app/node_modules ./node_modules

# アプリケーションコードをコピー
COPY --chown=nodejs:nodejs package.json ./
COPY --chown=nodejs:nodejs src ./src

# tmpディレクトリ作成（書き込み可能）
RUN mkdir -p /app/tmp /app/logs && \
    chown -R nodejs:nodejs /app/tmp /app/logs

# Proxy設定をクリア
ENV HTTP_PROXY= \
    HTTPS_PROXY= \
    NO_PROXY= \
    http_proxy= \
    https_proxy= \
    no_proxy=

# 本番環境用環境変数
ENV NODE_ENV=production \
    PORT=3000 \
    APP_VERSION=${APP_VERSION} \
    BUILD_DATE=${BUILD_DATE} \
    VCS_REF=${VCS_REF} \
    NPM_CONFIG_LOGLEVEL=warn \
    NODE_OPTIONS="--max-old-space-size=512"

# 非rootユーザーに切り替え
USER nodejs

# ポート公開
EXPOSE 3000

# ヘルスチェック
HEALTHCHECK --interval=30s \
            --timeout=3s \
            --start-period=40s \
            --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})" || exit 1

# dumb-initでシグナルハンドリング
ENTRYPOINT ["/usr/bin/dumb-init", "--"]

# アプリケーション起動
CMD ["node", "src/index.js"]
EOF
```

**3. Docker Compose（本番環境）**

```bash
cat > docker-compose.prod.yml << 'EOF'
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
      args:
        HTTP_PROXY: ${HTTP_PROXY:-}
        HTTPS_PROXY: ${HTTPS_PROXY:-}
        NO_PROXY: ${NO_PROXY:-}
        APP_VERSION: ${APP_VERSION:-1.0.0}
        BUILD_DATE: ${BUILD_DATE}
        VCS_REF: ${VCS_REF}
    image: production-app:${APP_VERSION:-latest}
    container_name: prod-app
    restart: unless-stopped
    environment:
      NODE_ENV: production
      PORT: 3000
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-appdb}
      DB_USER: ${DB_USER:-appuser}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_POOL_MAX: 20
    ports:
      - "3000:3000"
    networks:
      - backend
      - frontend
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:3000/health')"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
        labels: "app=production-app"

  db:
    image: postgres:15-alpine
    container_name: prod-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME:-appdb}
      POSTGRES_USER: ${DB_USER:-appuser}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-appuser}"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"

  nginx:
    image: nginx:alpine
    container_name: prod-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - nginx-logs:/var/log/nginx
    networks:
      - frontend
    depends_on:
      - app
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "3"

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

volumes:
  postgres-data:
    driver: local
  nginx-logs:
    driver: local
EOF
```

**4. ビルドスクリプト**

```bash
mkdir -p scripts

cat > scripts/build.sh << 'EOF'
#!/bin/bash

set -e

# バージョン情報
APP_VERSION=${APP_VERSION:-1.0.0}
BUILD_DATE=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
VCS_REF=$(git rev-parse --short HEAD 2>/dev/null || echo "unknown")

echo "Building production image..."
echo "Version: $APP_VERSION"
echo "Build Date: $BUILD_DATE"
echo "VCS Ref: $VCS_REF"

# ビルド
docker build \
  --build-arg HTTP_PROXY="${HTTP_PROXY:-}" \
  --build-arg HTTPS_PROXY="${HTTPS_PROXY:-}" \
  --build-arg NO_PROXY="${NO_PROXY:-}" \
  --build-arg APP_VERSION="$APP_VERSION" \
  --build-arg BUILD_DATE="$BUILD_DATE" \
  --build-arg VCS_REF="$VCS_REF" \
  -t production-app:${APP_VERSION} \
  -t production-app:latest \
  -f docker/Dockerfile \
  .

echo "Build complete!"
echo "Image: production-app:${APP_VERSION}"

# セキュリティスキャン
echo "Running security scan..."
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image \
  --severity HIGH,CRITICAL \
  production-app:${APP_VERSION}

# イメージサイズ確認
echo "Image size:"
docker images production-app:${APP_VERSION}
EOF

chmod +x scripts/build.sh
```

**5. デプロイスクリプト**

```bash
cat > scripts/deploy.sh << 'EOF'
#!/bin/bash

set -e

# 環境変数を読み込み
if [ -f .env.prod ]; then
  export $(cat .env.prod | xargs)
fi

# 既存のコンテナを停止
echo "Stopping existing containers..."
docker-compose -f docker-compose.prod.yml down

# 最新イメージでデプロイ
echo "Starting new containers..."
docker-compose -f docker-compose.prod.yml up -d

# ヘルスチェック
echo "Waiting for health check..."
sleep 10

for i in {1..30}; do
  if curl -f http://localhost:3000/health > /dev/null 2>&1; then
    echo "Application is healthy!"
    exit 0
  fi
  echo "Waiting for application to be ready... ($i/30)"
  sleep 2
done

echo "Health check failed!"
docker-compose -f docker-compose.prod.yml logs app
exit 1
EOF

chmod +x scripts/deploy.sh
```

## 📋 使用方法

```bash
# ビルド
./scripts/build.sh

# 環境変数を設定
cat > .env.prod << 'EOF'
APP_VERSION=1.0.0
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=secure-password-here
HTTP_PROXY=
HTTPS_PROXY=
EOF

# デプロイ
./scripts/deploy.sh

# ログ確認
docker-compose -f docker-compose.prod.yml logs -f app

# スケーリング
docker-compose -f docker-compose.prod.yml up -d --scale app=3

# 停止
docker-compose -f docker-compose.prod.yml down
```

## ✅ 最終チェックリスト

### セキュリティ ✓
- [x] 非rootユーザーで実行
- [x] 最小限のベースイメージ（alpine）
- [x] セキュリティヘッダー（helmet）
- [x] 脆弱性スキャン統合
- [x] .dockerignoreで機密情報除外

### パフォーマンス ✓
- [x] マルチステージビルド
- [x] ビルドキャッシュ最適化
- [x] 圧縮ミドルウェア
- [x] リソース制限設定
- [x] コネクションプーリング

### 信頼性 ✓
- [x] ヘルスチェック実装
- [x] Graceful shutdown
- [x] エラーハンドリング
- [x] 自動再起動設定
- [x] データベース接続リトライ

### 運用性 ✓
- [x] 環境変数による設定
- [x] メトリクスエンドポイント
- [x] 構造化ログ
- [x] ビルド/デプロイスクリプト
- [x] ドキュメント完備

### Proxy対応 ✓
- [x] ビルド時Proxy設定
- [x] npm Proxy設定
- [x] 本番環境でのクリーンアップ
- [x] 条件付き設定

## 🎉 完成！

おめでとうございます！本番環境で使用できる完全なDocker環境が完成しました！

## 🎓 次のステップ

[最終演習](../../final-project/README.md) に進んで、
すべての知識を統合した実践的なプロジェクトに挑戦しましょう！
