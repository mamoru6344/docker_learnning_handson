# 02. Proxy Configuration - Proxy設定

## 🎯 目標

企業ネットワークなどのProxy環境でDockerを使用する方法を学びます。

## 📝 基本概念

### Proxyが必要な場面

- 企業ネットワーク内での開発
- セキュリティポリシーでインターネット直接アクセスが制限されている環境
- トラフィック監視・制御が必要な環境

### 設定が必要な箇所

1. **Docker Daemon** - Dockerサービス自体のProxy設定
2. **Docker Build** - イメージビルド時のProxy設定
3. **Container Runtime** - コンテナ実行時のProxy設定

## 🚀 ハンズオン

### Exercise 1: Docker DaemonのProxy設定

**1. systemdを使用する場合（Linux）**

```bash
# Dockerサービスの設定ディレクトリを作成
sudo mkdir -p /etc/systemd/system/docker.service.d

# Proxy設定ファイルを作成
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf > /dev/null << 'EOF'
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:8080"
Environment="HTTPS_PROXY=http://proxy.example.com:8080"
Environment="NO_PROXY=localhost,127.0.0.1,docker-registry.example.com,.corp"
EOF

# systemdを再読み込み
sudo systemctl daemon-reload

# Dockerサービスを再起動
sudo systemctl restart docker

# 設定を確認
sudo systemctl show --property=Environment docker
```

**2. Docker Desktop（Windows/Mac）の場合**

Docker Desktop の設定画面から：
1. Settings → Resources → Proxies
2. Manual proxy configuration を有効化
3. HTTP/HTTPS Proxyを設定
4. Apply & Restart

### Exercise 2: ビルド時のProxy設定

**1. Dockerfileでビルド時引数を使用**

```bash
mkdir -p proxy-build-test
cd proxy-build-test

cat > Dockerfile << 'EOF'
FROM ubuntu:22.04

# Build時のProxy設定を引数で受け取る
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY

# 環境変数として設定（必要に応じて）
ENV http_proxy=$HTTP_PROXY \
    https_proxy=$HTTPS_PROXY \
    no_proxy=$NO_PROXY

# パッケージをインストール（Proxy経由）
RUN apt-get update && \
    apt-get install -y \
        curl \
        wget \
        git \
    && rm -rf /var/lib/apt/lists/*

# インストール確認
RUN curl --version && wget --version

# ビルド後は環境変数をクリア（セキュリティのため）
ENV http_proxy= \
    https_proxy= \
    no_proxy=
EOF
```

**2. ビルド時にProxy設定を渡す**

```bash
# 方法1: --build-argで個別に指定
docker build \
  --build-arg HTTP_PROXY=http://proxy.example.com:8080 \
  --build-arg HTTPS_PROXY=http://proxy.example.com:8080 \
  --build-arg NO_PROXY=localhost,127.0.0.1 \
  -t proxy-test:v1 .

# 方法2: 環境変数から自動取得（Linux/Mac）
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
export NO_PROXY=localhost,127.0.0.1

docker build \
  --build-arg HTTP_PROXY \
  --build-arg HTTPS_PROXY \
  --build-arg NO_PROXY \
  -t proxy-test:v1 .
```

**3. ~/.docker/config.json で デフォルト設定**

```bash
mkdir -p ~/.docker

cat > ~/.docker/config.json << 'EOF'
{
  "proxies": {
    "default": {
      "httpProxy": "http://proxy.example.com:8080",
      "httpsProxy": "http://proxy.example.com:8080",
      "noProxy": "localhost,127.0.0.1,.example.com"
    }
  }
}
EOF
```

### Exercise 3: コンテナ実行時のProxy設定

**1. 環境変数で設定**

```bash
docker run -it --rm \
  -e HTTP_PROXY=http://proxy.example.com:8080 \
  -e HTTPS_PROXY=http://proxy.example.com:8080 \
  -e NO_PROXY=localhost,127.0.0.1 \
  ubuntu:22.04 bash

# コンテナ内で確認
echo $HTTP_PROXY
curl -I https://www.google.com
exit
```

**2. Dockerfileで実行時のProxy設定**

```bash
cat > Dockerfile.runtime-proxy << 'EOF'
FROM ubuntu:22.04

# ビルド時引数
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY

# ツールをインストール
RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*

# 実行時のProxy設定
ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY} \
    http_proxy=${HTTP_PROXY} \
    https_proxy=${HTTPS_PROXY} \
    no_proxy=${NO_PROXY}

# 起動時にProxy経由でアクセステスト
CMD ["sh", "-c", "echo 'Proxy settings:' && env | grep -i proxy && curl -I https://www.google.com"]
EOF

# ビルド
docker build \
  --build-arg HTTP_PROXY=http://proxy.example.com:8080 \
  --build-arg HTTPS_PROXY=http://proxy.example.com:8080 \
  -t runtime-proxy-test:v1 \
  -f Dockerfile.runtime-proxy .

# 実行
docker run --rm runtime-proxy-test:v1
```

### Exercise 4: 認証が必要なProxy

**1. 認証情報を含むProxy URL**

```bash
# ユーザー名とパスワードを含む
HTTP_PROXY=http://username:password@proxy.example.com:8080

# 特殊文字がある場合はURLエンコード
# 例: password に @ が含まれる場合 → %40
HTTP_PROXY=http://user:p%40ssword@proxy.example.com:8080
```

**2. 認証情報を環境変数で管理（より安全）**

```bash
cat > Dockerfile.auth-proxy << 'EOF'
FROM ubuntu:22.04

ARG PROXY_USER
ARG PROXY_PASS
ARG PROXY_HOST
ARG PROXY_PORT

# ビルド時のみProxy設定を使用
RUN export HTTP_PROXY=http://${PROXY_USER}:${PROXY_PASS}@${PROXY_HOST}:${PROXY_PORT} && \
    export HTTPS_PROXY=http://${PROXY_USER}:${PROXY_PASS}@${PROXY_HOST}:${PROXY_PORT} && \
    apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*

# 認証情報は環境変数に残さない
EOF

# ビルド（認証情報は履歴に残らないよう注意）
docker build \
  --build-arg PROXY_USER=myuser \
  --build-arg PROXY_PASS=mypassword \
  --build-arg PROXY_HOST=proxy.example.com \
  --build-arg PROXY_PORT=8080 \
  -t auth-proxy-test:v1 \
  -f Dockerfile.auth-proxy .
```

**3. Docker Secretsを使用（Docker Swarm/Compose）**

```bash
# secretファイルを作成
echo "myuser" > proxy_user.txt
echo "mypassword" > proxy_pass.txt

cat > docker-compose-proxy.yml << 'EOF'
version: '3.8'

services:
  app:
    image: ubuntu:22.04
    secrets:
      - proxy_user
      - proxy_pass
    environment:
      HTTP_PROXY: "http://$(cat /run/secrets/proxy_user):$(cat /run/secrets/proxy_pass)@proxy.example.com:8080"
    command: bash -c "apt-get update && apt-get install -y curl"

secrets:
  proxy_user:
    file: ./proxy_user.txt
  proxy_pass:
    file: ./proxy_pass.txt
EOF
```

### Exercise 5: APTパッケージマネージャのProxy設定

**1. apt専用のProxy設定**

```bash
cat > Dockerfile.apt-proxy << 'EOF'
FROM ubuntu:22.04

# APT用Proxy設定
RUN echo 'Acquire::http::Proxy "http://proxy.example.com:8080";' > /etc/apt/apt.conf.d/01proxy && \
    echo 'Acquire::https::Proxy "http://proxy.example.com:8080";' >> /etc/apt/apt.conf.d/01proxy

# パッケージインストール
RUN apt-get update && \
    apt-get install -y \
        curl \
        git \
        vim \
    && rm -rf /var/lib/apt/lists/*

# Proxy設定ファイルを削除（オプション）
RUN rm -f /etc/apt/apt.conf.d/01proxy
EOF

docker build -t apt-proxy-test:v1 -f Dockerfile.apt-proxy .
```

### Exercise 6: Node.js/Python用のProxy設定

**1. npm（Node.js）のProxy設定**

```bash
cat > Dockerfile.npm-proxy << 'EOF'
FROM node:18-alpine

ARG HTTP_PROXY
ARG HTTPS_PROXY

WORKDIR /app

# npm用Proxy設定
RUN npm config set proxy ${HTTP_PROXY} && \
    npm config set https-proxy ${HTTPS_PROXY} && \
    npm config set strict-ssl false

# package.jsonをコピー
COPY package.json package-lock.json ./

# 依存関係をインストール
RUN npm ci --only=production

# Proxy設定を削除
RUN npm config delete proxy && \
    npm config delete https-proxy

COPY . .

CMD ["node", "index.js"]
EOF
```

**2. pip（Python）のProxy設定**

```bash
cat > Dockerfile.pip-proxy << 'EOF'
FROM python:3.11-slim

ARG HTTP_PROXY
ARG HTTPS_PROXY

WORKDIR /app

# pip用Proxy設定
RUN pip config set global.proxy ${HTTP_PROXY}

COPY requirements.txt .

# パッケージインストール
RUN pip install --no-cache-dir -r requirements.txt

# Proxy設定を削除
RUN pip config unset global.proxy

COPY . .

CMD ["python", "app.py"]
EOF
```

### Exercise 7: 完全なProxy対応Dockerfile

実践的な例：

```bash
cat > Dockerfile.complete-proxy << 'EOF'
# マルチステージビルド
FROM node:18-alpine AS builder

# ビルド引数
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY

# 環境変数設定
ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY} \
    http_proxy=${HTTP_PROXY} \
    https_proxy=${HTTPS_PROXY} \
    no_proxy=${NO_PROXY}

# npm Proxy設定（条件付き）
RUN if [ -n "$HTTP_PROXY" ]; then \
        npm config set proxy $HTTP_PROXY && \
        npm config set https-proxy $HTTPS_PROXY; \
    fi

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

# 本番環境用イメージ
FROM node:18-alpine

# Proxy設定はクリア（本番環境では不要）
ENV HTTP_PROXY= \
    HTTPS_PROXY= \
    http_proxy= \
    https_proxy=

WORKDIR /app

# ビルド成果物のみコピー
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./

# 非rootユーザーで実行
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs

EXPOSE 3000

CMD ["node", "dist/index.js"]
EOF
```

## 📖 ベストプラクティス

### 1. セキュリティ

```dockerfile
# ❌ 悪い例：認証情報がイメージに残る
ENV HTTP_PROXY=http://user:password@proxy:8080

# ✅ 良い例：ビルド引数を使用し、最終イメージには残さない
ARG HTTP_PROXY
RUN --mount=type=secret,id=proxy_config \
    export HTTP_PROXY=$(cat /run/secrets/proxy_config) && \
    apt-get update && apt-get install -y curl
```

### 2. 条件付きProxy設定

```dockerfile
# Proxy環境と非Proxy環境で同じDockerfileを使用
RUN if [ -n "$HTTP_PROXY" ]; then \
        echo "Using proxy: $HTTP_PROXY"; \
        # Proxy設定処理
    else \
        echo "No proxy configured"; \
    fi
```

### 3. マルチステージでProxyをクリア

```dockerfile
# ビルドステージ：Proxy使用
FROM base AS builder
ARG HTTP_PROXY
ENV HTTP_PROXY=$HTTP_PROXY
RUN apt-get install -y build-tools

# 本番ステージ：Proxyクリア
FROM base AS production
# Proxy設定は引き継がれない
COPY --from=builder /app/dist /app/dist
```

## 🧪 テスト方法

```bash
# Proxy設定の確認
docker build --progress=plain --no-cache \
  --build-arg HTTP_PROXY=http://proxy:8080 \
  -t test .

# 環境変数の確認
docker run --rm test env | grep -i proxy

# 外部アクセステスト
docker run --rm test curl -I https://www.google.com
```

## 🧹 クリーンアップ

```bash
cd ..
rm -rf proxy-build-test
rm -f proxy_user.txt proxy_pass.txt docker-compose-proxy.yml
```

## ✅ チェックポイント

- [ ] Docker DaemonのProxy設定方法を理解しましたか？
- [ ] ビルド時のProxy設定を適用できましたか？
- [ ] 実行時のProxy設定を理解しましたか？
- [ ] 認証が必要なProxyの扱い方を理解しましたか？
- [ ] パッケージマネージャ別のProxy設定を理解しましたか？
- [ ] セキュリティを考慮したProxy設定ができますか？

## 🎓 次のステップ

[03. Security](../03-security/instructions.md) に進んで、
セキュリティベストプラクティスを学びましょう！
