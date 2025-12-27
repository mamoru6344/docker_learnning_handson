# 03. Security - セキュリティベストプラクティス

## 🎯 目標

安全なDockerイメージとコンテナ運用のベストプラクティスを学びます。

## 📝 基本概念

### Dockerセキュリティの重要性

- コンテナは **完全に隔離されていない**
- 脆弱性のあるイメージは攻撃の入り口
- 不適切な設定は権限昇格のリスク
- 機密情報の漏洩リスク

### セキュリティの5つの柱

1. **イメージセキュリティ** - 安全なベースイメージ、脆弱性スキャン
2. **実行時セキュリティ** - 非rootユーザー、最小権限
3. **ネットワークセキュリティ** - セグメンテーション、暗号化
4. **シークレット管理** - 機密情報の安全な管理
5. **コンテナスキャン** - 定期的な監査

## 🚀 ハンズオン

### Exercise 1: イメージ脆弱性スキャン

**1. 脆弱性のあるイメージをスキャン**

```bash
# 古いイメージをビルド
cat > Dockerfile.vulnerable << 'EOF'
FROM node:10  # 古いバージョン

WORKDIR /app

RUN npm install -g express@4.0.0  # 古いバージョン

COPY app.js .

CMD ["node", "app.js"]
EOF

echo 'console.log("Hello")' > app.js

docker build -t vulnerable-app:v1 -f Dockerfile.vulnerable .

# Trivyでスキャン
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image vulnerable-app:v1

# 重大度HIGH以上のみ
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL vulnerable-app:v1
```

**2. 安全なイメージ**

```bash
cat > Dockerfile.secure << 'EOF'
FROM node:18-alpine  # 最新のalpine版

WORKDIR /app

# 依存関係を明示的にバージョン指定
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY app.js .

# 非rootユーザーで実行
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs
USER nodejs

CMD ["node", "app.js"]
EOF

docker build -t secure-app:v1 -f Dockerfile.secure .

# スキャン（脆弱性が大幅に減少）
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL secure-app:v1
```

### Exercise 2: 非rootユーザーでの実行

**1. rootユーザーの危険性**

```bash
# rootで実行（危険）
docker run --rm alpine id
# uid=0(root) gid=0(root)

# ホストのファイルシステムにアクセス可能
docker run --rm -v /:/host alpine ls /host
```

**2. 非rootユーザーの実装**

```bash
cat > Dockerfile.nonroot << 'EOF'
FROM alpine:latest

# 方法1: adduser/addgroup
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

# 方法2: useradd（Debian/Ubuntu系）
# RUN useradd -r -u 1001 -g appgroup appuser

# アプリケーションディレクトリの作成
RUN mkdir -p /app && \
    chown -R appuser:appgroup /app

WORKDIR /app

# ファイルをコピー（所有者を設定）
COPY --chown=appuser:appgroup app.sh .

# 非rootユーザーに切り替え
USER appuser

CMD ["sh", "app.sh"]
EOF

echo '#!/bin/sh\necho "Running as: $(id)"\necho "Cannot access root files:"\nls -la /root 2>&1 || echo "Access denied"' > app.sh
chmod +x app.sh

docker build -t nonroot-app:v1 -f Dockerfile.nonroot .

# 実行
docker run --rm nonroot-app:v1
```

**3. 数値UIDの使用（Kubernetes対応）**

```dockerfile
# ユーザー名ではなく数値で指定
USER 1001:1001

# またはランダムUID
RUN adduser -D -u $(shuf -i 1000-65000 -n 1) appuser
```

### Exercise 3: Read-onlyファイルシステム

**1. Read-onlyコンテナ**

```bash
# 通常のコンテナ（書き込み可能）
docker run --rm alpine sh -c 'echo "test" > /tmp/file.txt && cat /tmp/file.txt'

# Read-onlyファイルシステム
docker run --rm --read-only alpine sh -c 'echo "test" > /tmp/file.txt'
# エラー: Read-only file system

# tmpfsで一時ディレクトリを許可
docker run --rm \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=100m \
  alpine sh -c 'echo "test" > /tmp/file.txt && cat /tmp/file.txt'
```

**2. Dockerfileで実装**

```bash
cat > Dockerfile.readonly << 'EOF'
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY src ./src

RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs && \
    chown -R nodejs:nodejs /app

USER nodejs

# tmpディレクトリを作成（書き込み用）
RUN mkdir -p /app/tmp

CMD ["node", "src/index.js"]
EOF
```

### Exercise 4: Capabilities制限

**1. Capabilitiesの確認**

```bash
# デフォルトのcapabilities
docker run --rm alpine sh -c 'apk add -q libcap && capsh --print'

# すべてのcapabilitiesを削除
docker run --rm --cap-drop=ALL alpine sh -c 'apk add -q libcap && capsh --print'

# 特定のcapabilityのみ許可
docker run --rm \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  alpine sh -c 'apk add -q libcap && capsh --print'
```

**2. 実践例：80番ポートでリッスン**

```bash
cat > Dockerfile.capabilities << 'EOF'
FROM node:18-alpine

WORKDIR /app

COPY package.json server.js ./

RUN npm install && \
    adduser -D -u 1001 appuser && \
    chown -R appuser:appuser /app

USER appuser

EXPOSE 80

CMD ["node", "server.js"]
EOF

# 実行（NET_BIND_SERVICE capabilityが必要）
docker run -d -p 8080:80 \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --name secure-web \
  secure-capabilities:v1
```

### Exercise 5: シークレット管理

**1. 悪い例（絶対NG）**

```dockerfile
# ❌ ハードコード
ENV DB_PASSWORD=secret123

# ❌ イメージに含める
COPY .env /app/.env

# ❌ ビルド引数（イメージ履歴に残る）
ARG API_KEY=abc123
ENV API_KEY=$API_KEY
```

**2. 良い例（Docker Secrets）**

```bash
# Secretファイルを作成
echo "super-secret-password" > db_password.txt
echo "api-key-12345" > api_key.txt

cat > docker-compose-secrets.yml << 'EOF'
version: '3.8'

services:
  app:
    image: node:18-alpine
    secrets:
      - db_password
      - api_key
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
      API_KEY_FILE: /run/secrets/api_key
    command: sh -c 'cat /run/secrets/db_password && cat /run/secrets/api_key'

secrets:
  db_password:
    file: ./db_password.txt
  api_key:
    file: ./api_key.txt
EOF

# 実行
docker-compose -f docker-compose-secrets.yml up

# クリーンアップ
docker-compose -f docker-compose-secrets.yml down
rm -f db_password.txt api_key.txt
```

**3. ビルド時のシークレット（BuildKit）**

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine

# シークレットをマウント（イメージに残らない）
RUN --mount=type=secret,id=github_token \
    TOKEN=$(cat /run/secrets/github_token) && \
    wget --header="Authorization: token $TOKEN" \
    https://api.github.com/user/repos
```

```bash
# ビルド
DOCKER_BUILDKIT=1 docker build \
  --secret id=github_token,src=$HOME/.github_token \
  -t secure-build .
```

### Exercise 6: セキュアなDockerfileの完全版

```dockerfile
# syntax=docker/dockerfile:1

# ============================================
# Stage 1: Builder
# ============================================
FROM node:18-alpine AS builder

# セキュリティアップデート
RUN apk update && apk upgrade && rm -rf /var/cache/apk/*

WORKDIR /app

# 依存関係を先にインストール（キャッシュ効率化）
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY src ./src

# ============================================
# Stage 2: Production
# ============================================
FROM node:18-alpine

LABEL maintainer="security@example.com" \
      version="1.0.0" \
      description="Secure Node.js application"

# セキュリティアップデート
RUN apk update && \
    apk upgrade && \
    apk add --no-cache dumb-init && \
    rm -rf /var/cache/apk/*

# 非rootユーザー作成
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 -G nodejs

WORKDIR /app

# 依存関係とコードをコピー
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs src ./src
COPY --chown=nodejs:nodejs package.json ./

# tmpディレクトリを作成
RUN mkdir -p /app/tmp && chown nodejs:nodejs /app/tmp

# 非rootユーザーに切り替え
USER nodejs

# 環境変数
ENV NODE_ENV=production \
    PORT=3000

# ポート公開
EXPOSE 3000

# ヘルスチェック
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

# dumb-initでゾンビプロセスを防ぐ
ENTRYPOINT ["/usr/bin/dumb-init", "--"]

# アプリケーション起動
CMD ["node", "src/index.js"]
```

### Exercise 7: Docker Benchセキュリティ

**1. Docker Bench for Securityを実行**

```bash
# Docker Bench for Securityを実行
docker run --rm -it \
  --net host \
  --pid host \
  --userns host \
  --cap-add audit_control \
  -e DOCKER_CONTENT_TRUST=$DOCKER_CONTENT_TRUST \
  -v /var/lib:/var/lib \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /etc:/etc:ro \
  -v /usr/bin/containerd:/usr/bin/containerd:ro \
  -v /usr/bin/runc:/usr/bin/runc:ro \
  -v /usr/lib/systemd:/usr/lib/systemd:ro \
  docker/docker-bench-security

# レポートを確認して改善
```

### Exercise 8: .dockerignoreでセキュリティ向上

```bash
cat > .dockerignore << 'EOF'
# 機密情報
.env
.env.local
.env.*.local
*.pem
*.key
*.crt
secrets/
credentials/

# 開発ファイル
.git/
.gitignore
.vscode/
.idea/
*.swp
.DS_Store

# ビルドアーティファクト
node_modules/
dist/
build/
*.log

# テスト
test/
tests/
__tests__/
*.test.js
*.spec.js
coverage/

# ドキュメント
*.md
docs/
README*

# CI/CD
.github/
.gitlab-ci.yml
Jenkinsfile
EOF
```

## 📖 セキュリティチェックリスト

### イメージセキュリティ

- [ ] 信頼できる公式イメージを使用
- [ ] 最小限のベースイメージ（alpine、scratch）
- [ ] 定期的な脆弱性スキャン
- [ ] イメージタグに`latest`を使わない
- [ ] マルチステージビルドで最小化

### 実行時セキュリティ

- [ ] 非rootユーザーで実行
- [ ] Read-onlyファイルシステム
- [ ] Capabilities制限（--cap-drop=ALL）
- [ ] リソース制限（--memory, --cpus）
- [ ] 特権モード禁止（--privileged使わない）

### シークレット管理

- [ ] 環境変数にパスワード入れない
- [ ] Docker Secretsを使用
- [ ] .dockerignoreで機密ファイル除外
- [ ] ビルド引数にシークレット入れない

### ネットワークセキュリティ

- [ ] 必要なポートのみ公開
- [ ] カスタムネットワーク使用
- [ ] ネットワークセグメンテーション
- [ ] 不要なサービス間通信を禁止

### 監視とログ

- [ ] ヘルスチェック設定
- [ ] ログ収集と監視
- [ ] 異常検知システム
- [ ] 定期的なセキュリティ監査

## 🧹 クリーンアップ

```bash
rm -f Dockerfile.* app.js app.sh docker-compose-secrets.yml
```

## ✅ チェックポイント

- [ ] イメージ脆弱性スキャンを実行できますか？
- [ ] 非rootユーザーでコンテナを実行できますか？
- [ ] Read-onlyファイルシステムを設定できますか？
- [ ] Capabilitiesを制限できますか？
- [ ] Docker Secretsを使えますか？
- [ ] セキュアなDockerfileを書けますか？

## 🎓 次のステップ

[04. Production Ready](../04-production-ready/instructions.md) に進んで、
本番環境用Dockerfileを完成させましょう！
