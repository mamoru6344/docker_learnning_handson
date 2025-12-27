# 01. Build Layers - ビルドプロセスとレイヤー

## 🎯 目標

Dockerイメージのレイヤー構造を理解し、効率的なビルドを実現します。

## 📝 基本概念

### レイヤーとは？

Dockerイメージは複数の「レイヤー」で構成されています。
- 各Dockerfile命令が新しいレイヤーを作成
- レイヤーは読み取り専用
- レイヤーは再利用可能（キャッシュ）
- 変更されたレイヤー以降が再ビルドされる

### ビルドキャッシュの仕組み

```
FROM ubuntu:22.04          ← Layer 1 (キャッシュ)
RUN apt-get update         ← Layer 2 (キャッシュ)
COPY package.json .        ← Layer 3 (変更あり、ここから再ビルド)
RUN npm install            ← Layer 4 (再ビルド)
COPY . .                   ← Layer 5 (再ビルド)
```

## 🚀 ハンズオン

### Exercise 1: レイヤーを可視化する

**1. サンプルDockerfileを作成**

```bash
mkdir -p layer-demo && cd layer-demo

cat > Dockerfile << 'EOF'
FROM ubuntu:22.04

RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get install -y vim

COPY test.txt /app/test.txt

RUN echo "Layer 1" > /tmp/layer1.txt
RUN echo "Layer 2" > /tmp/layer2.txt
RUN echo "Layer 3" > /tmp/layer3.txt

CMD ["bash"]
EOF

echo "Hello Docker" > test.txt
```

**2. ビルドしてレイヤーを確認**

```bash
# ビルド
docker build -t layer-demo:v1 .

# レイヤー構造を確認
docker history layer-demo:v1

# 詳細情報
docker history --no-trunc layer-demo:v1

# 各レイヤーのサイズを確認
docker history --human=false layer-demo:v1
```

### Exercise 2: 非効率なDockerfile

**問題のあるDockerfile:**

```bash
cat > Dockerfile.bad << 'EOF'
FROM node:18

# 悪い例1: 個別のRUN命令で複数パッケージをインストール
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get install -y vim

# 悪い例2: すべてのファイルを先にコピー
COPY . /app

WORKDIR /app

# 悪い例3: 依存関係のインストール
RUN npm install

CMD ["npm", "start"]
EOF

# サンプルアプリを作成
cat > package.json << 'EOF'
{
  "name": "demo-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2"
  }
}
EOF

# ビルド（時間を計測）
time docker build -t bad-example:v1 -f Dockerfile.bad .

# イメージサイズを確認
docker images bad-example:v1
```

**何が問題か？**
1. レイヤーが不必要に多い
2. キャッシュが効きにくい
3. apt-getのキャッシュが残る
4. ソースコード変更のたびにnpm installが走る

### Exercise 3: 最適化されたDockerfile

**改善版:**

```bash
cat > Dockerfile.good << 'EOF'
FROM node:18-alpine

# 良い例1: RUNを1つにまとめる
RUN apk add --no-cache \
        curl \
        git \
        vim \
    && rm -rf /var/cache/apk/*

WORKDIR /app

# 良い例2: 依存関係ファイルだけ先にコピー
COPY package*.json ./

# 依存関係をインストール（キャッシュ可能）
RUN npm ci --only=production && \
    npm cache clean --force

# 良い例3: アプリケーションコードは最後
COPY . .

CMD ["npm", "start"]
EOF

# ビルド（時間を計測）
time docker build -t good-example:v1 -f Dockerfile.good .

# イメージサイズを比較
docker images | grep example
```

**改善点:**
1. alpineベースで小さい
2. RUNをまとめてレイヤー削減
3. キャッシュを削除
4. 依存関係とコードを分離してキャッシュ効率化

### Exercise 4: キャッシュの効果を確認

**1. 初回ビルド**

```bash
# app.jsを追加
cat > app.js << 'EOF'
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello Docker!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
EOF

# ビルド（全ステップ実行）
time docker build -t cache-test:v1 -f Dockerfile.good .
```

**2. ソースコード変更後の再ビルド**

```bash
# app.jsを変更
cat > app.js << 'EOF'
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello Docker! (Updated)');  // ← 変更
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
EOF

# 再ビルド（キャッシュが効く）
time docker build -t cache-test:v2 -f Dockerfile.good .
```

2回目は `npm install` がキャッシュから取得されるため、大幅に高速化されます！

**3. package.json変更後の再ビルド**

```bash
# 依存関係を追加
cat > package.json << 'EOF'
{
  "name": "demo-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2",
    "dotenv": "^16.3.1"
  }
}
EOF

# 再ビルド（npm installから再実行）
time docker build -t cache-test:v3 -f Dockerfile.good .
```

### Exercise 5: マルチステージビルドの導入

**最適化の極み:**

```bash
cat > Dockerfile.multistage << 'EOF'
# ============================================
# Stage 1: Dependencies
# ============================================
FROM node:18-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

# 開発依存関係も含めてインストール
RUN npm ci && \
    npm cache clean --force

# ============================================
# Stage 2: Builder
# ============================================
FROM node:18-alpine AS builder

WORKDIR /app

# 依存関係をコピー
COPY --from=dependencies /app/node_modules ./node_modules
COPY package*.json ./
COPY . .

# ビルド（例：TypeScriptコンパイル）
# RUN npm run build

# ============================================
# Stage 3: Production
# ============================================
FROM node:18-alpine AS production

# セキュリティアップデート
RUN apk update && apk upgrade

# 非rootユーザー作成
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs

WORKDIR /app

# 本番用依存関係のみ
COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

# アプリケーションコードをコピー
COPY --chown=nodejs:nodejs app.js ./

# 非rootユーザーで実行
USER nodejs

EXPOSE 3000

CMD ["node", "app.js"]
EOF

# ビルド
docker build -t multistage:v1 -f Dockerfile.multistage .

# サイズ比較
echo "=== Image Size Comparison ==="
docker images | head -1
docker images | grep example
docker images | grep multistage
```

### Exercise 6: BuildKitの活用

**BuildKitで並列ビルド:**

```bash
cat > Dockerfile.buildkit << 'EOF'
# syntax=docker/dockerfile:1

FROM node:18-alpine AS base

# ============================================
# Stage: dependencies
# ============================================
FROM base AS dependencies
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --only=production

# ============================================
# Stage: dev-dependencies
# ============================================
FROM base AS dev-dependencies
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

# ============================================
# Stage: production
# ============================================
FROM base AS production
WORKDIR /app

# 本番用依存関係のみコピー
COPY --from=dependencies /app/node_modules ./node_modules
COPY . .

CMD ["node", "app.js"]
EOF

# BuildKitを有効化してビルド
DOCKER_BUILDKIT=1 docker build -t buildkit:v1 -f Dockerfile.buildkit .
```

### Exercise 7: ビルドコンテキストの最適化

**1. .dockerignoreを効果的に使う**

```bash
cat > .dockerignore << 'EOF'
# Node
node_modules
npm-debug.log
.npm

# Git
.git
.gitignore

# Tests
test/
tests/
**/*.test.js
**/*.spec.js

# Documentation
*.md
docs/

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Environment
.env
.env.local

# Logs
logs/
*.log

# Build artifacts
dist/
build/
.cache/
EOF

# ビルドコンテキストのサイズを確認
du -sh .

# ビルド（小さいコンテキスト）
time docker build -t optimized:v1 -f Dockerfile.good .
```

## 📖 ベストプラクティス

### 1. レイヤーの順序を最適化

```dockerfile
# ✅ 変更頻度の低いものから順に

FROM node:18-alpine

# 1. システムパッケージ（ほとんど変更されない）
RUN apk add --no-cache curl git

# 2. 依存関係（たまに変更される）
COPY package*.json ./
RUN npm ci --only=production

# 3. アプリケーションコード（頻繁に変更される）
COPY . .

CMD ["node", "app.js"]
```

### 2. RUN命令をまとめる

```dockerfile
# ❌ 悪い例
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get clean

# ✅ 良い例
RUN apt-get update && \
    apt-get install -y \
        curl \
        git \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

### 3. キャッシュをクリーンアップ

```dockerfile
# APT
RUN apt-get update && \
    apt-get install -y package && \
    rm -rf /var/lib/apt/lists/*

# NPM
RUN npm install && \
    npm cache clean --force

# Pip
RUN pip install -r requirements.txt && \
    rm -rf ~/.cache/pip
```

### 4. マルチステージビルドを活用

```dockerfile
# ビルドステージ：大きくてもOK
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build

# 本番ステージ：最小限
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/index.js"]
```

## 🧹 クリーンアップ

```bash
cd ..
rm -rf layer-demo

# イメージを削除
docker rmi layer-demo:v1 \
  bad-example:v1 good-example:v1 \
  cache-test:v1 cache-test:v2 cache-test:v3 \
  multistage:v1 buildkit:v1 optimized:v1
```

## ✅ チェックポイント

- [ ] Dockerイメージのレイヤー構造を理解しましたか？
- [ ] `docker history`でレイヤーを確認できますか？
- [ ] ビルドキャッシュの仕組みを理解しましたか？
- [ ] レイヤーを最適化する方法を学びましたか？
- [ ] マルチステージビルドの利点を理解しましたか？
- [ ] .dockerignoreを効果的に使えますか？

## 🎓 次のステップ

[02. Networking](../02-networking/instructions.md) に進みましょう！
