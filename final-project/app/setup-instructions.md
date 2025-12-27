# 最終演習：実装手順

## 🎯 この演習で作成するもの

セキュリティとProxy対応を考慮した、本番環境で使用できるNode.js + PostgreSQL Webアプリケーションの完全なDocker環境

## 📋 Step 1: アプリケーションの作成

### 1-1. プロジェクト初期化

```bash
cd /home/m_miyoshi/dev/docker_learnning_handson/final-project/app

# package.jsonを作成
npm init -y

# 必要なパッケージをインストール（Dockerなしの場合）
# npm install express pg dotenv helmet cors compression
```

### 1-2. package.jsonの作成

```bash
cat > package.json << 'EOF'
{
  "name": "production-ready-app",
  "version": "1.0.0",
  "description": "Production-ready Docker application",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "echo \"No tests yet\" && exit 0"
  },
  "keywords": ["docker", "node", "postgres"],
  "author": "",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2",
    "pg": "^8.11.3",
    "dotenv": "^16.3.1",
    "helmet": "^7.1.0",
    "cors": "^2.8.5",
    "compression": "^1.7.4"
  },
  "devDependencies": {
    "nodemon": "^3.0.2"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
EOF
```

### 1-3. アプリケーションコードの作成

```bash
mkdir -p src/routes

# データベース接続モジュール
cat > src/db.js << 'EOF'
const { Pool } = require('pg');

const pool = new Pool({
  host: process.env.DB_HOST || 'localhost',
  port: process.env.DB_PORT || 5432,
  database: process.env.DB_NAME || 'appdb',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || 'postgres',
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// 接続テスト
pool.on('connect', () => {
  console.log('✅ Database connected successfully');
});

pool.on('error', (err) => {
  console.error('❌ Unexpected database error:', err);
  process.exit(-1);
});

// テーブル初期化
async function initializeDatabase() {
  try {
    await pool.query(`
      CREATE TABLE IF NOT EXISTS health_checks (
        id SERIAL PRIMARY KEY,
        checked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        status VARCHAR(50)
      );
    `);

    await pool.query(`
      CREATE TABLE IF NOT EXISTS users (
        id SERIAL PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        email VARCHAR(100) UNIQUE NOT NULL,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );
    `);

    console.log('✅ Database tables initialized');
  } catch (err) {
    console.error('❌ Database initialization error:', err);
    throw err;
  }
}

module.exports = { pool, initializeDatabase };
EOF

# メインアプリケーション
cat > src/index.js << 'EOF'
require('dotenv').config();
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const compression = require('compression');
const { pool, initializeDatabase } = require('./db');
const apiRoutes = require('./routes/api');

const app = express();
const PORT = process.env.PORT || 3000;
const NODE_ENV = process.env.NODE_ENV || 'development';

// セキュリティミドルウェア
app.use(helmet());

// CORS設定
app.use(cors({
  origin: process.env.CORS_ORIGIN || '*',
  credentials: true
}));

// 圧縮
app.use(compression());

// Body parser
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// リクエストログ
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} - ${req.method} ${req.path}`);
  next();
});

// ルート
app.get('/', (req, res) => {
  res.json({
    message: 'Production-Ready Docker Application',
    environment: NODE_ENV,
    version: '1.0.0',
    timestamp: new Date().toISOString()
  });
});

// ヘルスチェックエンドポイント
app.get('/health', async (req, res) => {
  try {
    // データベース接続チェック
    const result = await pool.query('SELECT NOW()');

    // ヘルスチェック記録
    await pool.query(
      'INSERT INTO health_checks (status) VALUES ($1)',
      ['healthy']
    );

    res.status(200).json({
      status: 'healthy',
      database: 'connected',
      timestamp: result.rows[0].now,
      uptime: process.uptime()
    });
  } catch (err) {
    console.error('Health check failed:', err);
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
    res.status(200).json({ status: 'ready' });
  } catch (err) {
    res.status(503).json({ status: 'not ready' });
  }
});

// APIルート
app.use('/api', apiRoutes);

// 404ハンドラー
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' });
});

// エラーハンドラー
app.use((err, req, res, next) => {
  console.error('Error:', err);
  res.status(500).json({
    error: 'Internal Server Error',
    message: NODE_ENV === 'development' ? err.message : undefined
  });
});

// Graceful shutdown
let server;

async function gracefulShutdown(signal) {
  console.log(`\n${signal} received. Starting graceful shutdown...`);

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
  }

  // Force shutdown after 30 seconds
  setTimeout(() => {
    console.error('Forced shutdown after timeout');
    process.exit(1);
  }, 30000);
}

process.on('SIGTERM', () => gracefulShutdown('SIGTERM'));
process.on('SIGINT', () => gracefulShutdown('SIGINT'));

// サーバー起動
async function startServer() {
  try {
    // データベース初期化
    await initializeDatabase();

    // サーバー起動
    server = app.listen(PORT, '0.0.0.0', () => {
      console.log(`
╔════════════════════════════════════════╗
║  🚀 Server running on port ${PORT}       ║
║  📦 Environment: ${NODE_ENV.padEnd(19)} ║
║  🐳 Docker-ready application          ║
╚════════════════════════════════════════╝
      `);
    });
  } catch (err) {
    console.error('Failed to start server:', err);
    process.exit(1);
  }
}

startServer();
EOF

# APIルート
cat > src/routes/api.js << 'EOF'
const express = require('express');
const { pool } = require('../db');

const router = express.Router();

// ユーザー一覧取得
router.get('/users', async (req, res) => {
  try {
    const result = await pool.query('SELECT id, name, email, created_at FROM users ORDER BY id');
    res.json(result.rows);
  } catch (err) {
    console.error('Error fetching users:', err);
    res.status(500).json({ error: 'Failed to fetch users' });
  }
});

// ユーザー作成
router.post('/users', async (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({ error: 'Name and email are required' });
  }

  try {
    const result = await pool.query(
      'INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *',
      [name, email]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    console.error('Error creating user:', err);
    res.status(500).json({ error: 'Failed to create user' });
  }
});

// ユーザー取得
router.get('/users/:id', async (req, res) => {
  const { id } = req.params;

  try {
    const result = await pool.query('SELECT * FROM users WHERE id = $1', [id]);

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'User not found' });
    }

    res.json(result.rows[0]);
  } catch (err) {
    console.error('Error fetching user:', err);
    res.status(500).json({ error: 'Failed to fetch user' });
  }
});

module.exports = router;
EOF
```

### 1-4. 環境変数サンプルファイル

```bash
cat > .env.example << 'EOF'
# Application
NODE_ENV=production
PORT=3000

# Database
DB_HOST=db
DB_PORT=5432
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=changeme

# CORS
CORS_ORIGIN=*

# Proxy (if needed)
HTTP_PROXY=
HTTPS_PROXY=
NO_PROXY=localhost,127.0.0.1
EOF
```

## 📋 Step 2: Dockerfileの作成

### 2-1. .dockerignoreの作成

```bash
cd ..
cat > docker/.dockerignore << 'EOF'
# Git
.git
.gitignore

# Node
node_modules
npm-debug.log
yarn-error.log

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode
.idea
*.swp
*.swo
.DS_Store

# Documentation
*.md
README*
docs/

# Tests
test/
tests/
*.test.js
*.spec.js
coverage/

# CI/CD
.github/
.gitlab-ci.yml

# Docker
Dockerfile*
docker-compose*.yml
.dockerignore
EOF
```

### 2-2. 本番用Dockerfile

```bash
cat > docker/Dockerfile << 'EOF'
# ===================================
# Stage 1: Dependencies
# ===================================
FROM node:18-alpine AS dependencies

# Proxy設定（ビルド引数）
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY

# Proxy環境変数設定
ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY}

# npm Proxy設定（条件付き）
RUN if [ -n "$HTTP_PROXY" ]; then \
        npm config set proxy $HTTP_PROXY && \
        npm config set https-proxy $HTTPS_PROXY && \
        npm config set strict-ssl false; \
    fi

WORKDIR /app

# package.jsonとpackage-lock.jsonのみコピー（キャッシュ最適化）
COPY app/package*.json ./

# 本番用依存関係のみインストール
RUN npm ci --only=production --no-audit --no-fund && \
    npm cache clean --force

# npm Proxy設定削除
RUN npm config delete proxy 2>/dev/null || true && \
    npm config delete https-proxy 2>/dev/null || true

# ===================================
# Stage 2: Build (開発依存関係が必要な場合)
# ===================================
FROM node:18-alpine AS builder

ARG HTTP_PROXY
ARG HTTPS_PROXY

ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY}

RUN if [ -n "$HTTP_PROXY" ]; then \
        npm config set proxy $HTTP_PROXY && \
        npm config set https-proxy $HTTPS_PROXY; \
    fi

WORKDIR /app

COPY app/package*.json ./
RUN npm ci --no-audit --no-fund

COPY app/ ./

# ビルド処理があればここで実行
# RUN npm run build

# ===================================
# Stage 3: Production
# ===================================
FROM node:18-alpine AS production

# メタデータ
LABEL maintainer="your-email@example.com" \
      description="Production-ready Node.js application with Docker" \
      version="1.0.0"

# セキュリティアップデート
RUN apk update && \
    apk upgrade && \
    apk add --no-cache \
        dumb-init \
        ca-certificates \
    && rm -rf /var/cache/apk/*

# 非rootユーザー作成
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs

WORKDIR /app

# 依存関係を前のステージからコピー
COPY --from=dependencies --chown=nodejs:nodejs /app/node_modules ./node_modules

# アプリケーションコードをコピー
COPY --chown=nodejs:nodejs app/src ./src
COPY --chown=nodejs:nodejs app/package.json ./

# Proxy設定をクリア
ENV HTTP_PROXY= \
    HTTPS_PROXY= \
    NO_PROXY= \
    http_proxy= \
    https_proxy= \
    no_proxy=

# 環境変数
ENV NODE_ENV=production \
    PORT=3000 \
    NPM_CONFIG_LOGLEVEL=warn

# ポート公開
EXPOSE 3000

# ヘルスチェック
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

# 非rootユーザーに切り替え
USER nodejs

# dumb-initを使用してシグナルを適切に処理
ENTRYPOINT ["dumb-init", "--"]

# アプリケーション起動
CMD ["node", "src/index.js"]
EOF
```

### 2-3. 開発用Dockerfile

```bash
cat > docker/Dockerfile.dev << 'EOF'
FROM node:18-alpine

# 開発用ツールをインストール
RUN apk add --no-cache \
        bash \
        vim \
        curl \
        git

WORKDIR /app

# 依存関係をインストール
COPY app/package*.json ./
RUN npm install

# ソースコードはvolume mountで提供

ENV NODE_ENV=development

EXPOSE 3000

# nodemonでホットリロード
CMD ["npm", "run", "dev"]
EOF
```

## 📋 Step 3: Docker Composeの作成

### 3-1. 開発用docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  # PostgreSQLデータベース
  db:
    image: postgres:15-alpine
    container_name: dev-postgres
    environment:
      POSTGRES_DB: ${DB_NAME:-appdb}
      POSTGRES_USER: ${DB_USER:-appuser}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-devpassword}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-appuser}"]
      interval: 10s
      timeout: 5s
      retries: 5
    ports:
      - "5432:5432"

  # アプリケーション（開発モード）
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile.dev
    container_name: dev-app
    environment:
      NODE_ENV: development
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-appdb}
      DB_USER: ${DB_USER:-appuser}
      DB_PASSWORD: ${DB_PASSWORD:-devpassword}
    volumes:
      - ./app:/app
      - /app/node_modules
    networks:
      - backend
      - frontend
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
    command: npm run dev

  # Nginx（リバースプロキシ）
  nginx:
    image: nginx:alpine
    container_name: dev-nginx
    volumes:
      - ./nginx/nginx.dev.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    ports:
      - "8080:80"
    depends_on:
      - app

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge

volumes:
  postgres-data:
EOF
```

### 3-2. 本番用docker-compose.prod.yml

```bash
cat > docker-compose.prod.yml << 'EOF'
version: '3.8'

services:
  db:
    image: postgres:15-alpine
    container_name: prod-postgres
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 30s
      timeout: 10s
      retries: 3
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
      args:
        HTTP_PROXY: ${HTTP_PROXY:-}
        HTTPS_PROXY: ${HTTPS_PROXY:-}
        NO_PROXY: ${NO_PROXY:-}
    image: production-app:latest
    container_name: prod-app
    environment:
      NODE_ENV: production
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    networks:
      - backend
      - frontend
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:3000/health')"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
      replicas: 2

  nginx:
    image: nginx:alpine
    container_name: prod-nginx
    volumes:
      - ./nginx/nginx.prod.conf:/etc/nginx/conf.d/default.conf:ro
      - nginx-logs:/var/log/nginx
    networks:
      - frontend
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - app
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # 外部からのアクセスを禁止

volumes:
  postgres-data:
  nginx-logs:

secrets:
  db_password:
    file: ./secrets/db_password.txt
EOF
```

### 3-3. Nginx設定ファイル

```bash
mkdir -p nginx

# 開発用
cat > nginx/nginx.dev.conf << 'EOF'
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://app:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

# 本番用
cat > nginx/nginx.prod.conf << 'EOF'
upstream app_backend {
    least_conn;
    server app:3000 max_fails=3 fail_timeout=30s;
}

# HTTPからHTTPSへリダイレクト（SSL設定がある場合）
server {
    listen 80;
    server_name _;

    location /health {
        proxy_pass http://app_backend/health;
        access_log off;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name _;

    # SSL証明書（実際の証明書に置き換える）
    # ssl_certificate /etc/nginx/ssl/cert.pem;
    # ssl_certificate_key /etc/nginx/ssl/key.pem;

    # セキュリティヘッダー
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Gzip圧縮
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # タイムアウト設定
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    location /health {
        proxy_pass http://app_backend/health;
        access_log off;
    }
}
EOF
```

## 📋 Step 4: ビルドと実行

### 4-1. 開発環境で実行

```bash
# 環境変数ファイルをコピー
cp app/.env.example .env

# ビルドして起動
docker-compose up --build

# バックグラウンドで起動
docker-compose up -d

# ログを確認
docker-compose logs -f app

# 停止
docker-compose down

# ボリュームも削除
docker-compose down -v
```

### 4-2. 本番環境で実行

```bash
# Secretsディレクトリを作成
mkdir -p secrets
echo "super-secret-password" > secrets/db_password.txt

# 本番用環境変数を設定
cat > .env.prod << 'EOF'
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=super-secret-password
HTTP_PROXY=
HTTPS_PROXY=
NO_PROXY=localhost,127.0.0.1
EOF

# ビルド（Proxy設定を含む）
docker-compose -f docker-compose.prod.yml build \
  --build-arg HTTP_PROXY=${HTTP_PROXY} \
  --build-arg HTTPS_PROXY=${HTTPS_PROXY}

# 起動
docker-compose -f docker-compose.prod.yml up -d

# ヘルスチェック
curl http://localhost/health

# スケーリング
docker-compose -f docker-compose.prod.yml up -d --scale app=3
```

### 4-3. セキュリティスキャン

```bash
# イメージをスキャン
docker scan production-app:latest

# Trivyでスキャン（推奨）
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image production-app:latest

# 重大度HIGH以上のみ表示
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL production-app:latest
```

## ✅ 動作確認

```bash
# ヘルスチェック
curl http://localhost:8080/health

# ユーザー一覧
curl http://localhost:8080/api/users

# ユーザー作成
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com"}'

# ログ確認
docker-compose logs app
docker-compose logs db
docker-compose logs nginx
```

## 🎉 完成！

おめでとうございます！これで本番環境を想定した完全なDocker開発環境が完成しました。

## 📊 最終チェック

```bash
# イメージサイズ確認
docker images | grep production-app

# コンテナリソース使用状況
docker stats

# ネットワーク確認
docker network ls
docker network inspect final-project_backend

# ボリューム確認
docker volume ls
```
