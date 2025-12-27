# 02. Basic Dockerfile - Dockerfileの基本

## 🎯 目標

Dockerfileを使って、自分のDockerイメージを作成する方法を学びます。

## 📝 基本概念

### Dockerfileとは？

Dockerfileは、Dockerイメージを作成するための設計図です。
テキストファイルに記述された命令を上から順に実行して、イメージを構築します。

### 主要な命令

| 命令 | 説明 | 例 |
|------|------|-----|
| `FROM` | ベースイメージを指定 | `FROM ubuntu:22.04` |
| `RUN` | コマンドを実行（ビルド時） | `RUN apt-get update` |
| `COPY` | ファイルをコピー | `COPY . /app` |
| `WORKDIR` | 作業ディレクトリを設定 | `WORKDIR /app` |
| `CMD` | コンテナ起動時の実行コマンド | `CMD ["python", "app.py"]` |
| `EXPOSE` | 公開するポート番号 | `EXPOSE 8080` |
| `ENV` | 環境変数を設定 | `ENV NODE_ENV=production` |

## 🚀 ハンズオン

### Exercise 1: 最小限のDockerfile

シンプルなHTMLを配信するWebサーバーを作成します。

**1. HTMLファイルを作成**

```bash
# index.htmlを作成
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>My First Docker App</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
            background: #f0f0f0;
        }
        .container {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1 { color: #2196F3; }
        .success { color: #4CAF50; font-weight: bold; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🐳 Docker学習ハンズオン</h1>
        <p class="success">✅ Dockerfileからのビルドに成功しました！</p>
        <p>このページは、自作のDockerイメージから配信されています。</p>
        <h2>学習内容</h2>
        <ul>
            <li>Dockerfileの作成</li>
            <li>docker buildコマンド</li>
            <li>イメージのタグ付け</li>
            <li>コンテナの起動と確認</li>
        </ul>
    </div>
</body>
</html>
EOF
```

**2. Dockerfileを作成**

`Dockerfile.simple`というファイルを作成します：

```dockerfile
# ベースイメージを指定
FROM nginx:alpine

# 作成者情報（オプション）
LABEL maintainer="your-email@example.com"
LABEL description="Simple web server for Docker learning"

# HTMLファイルをコンテナにコピー
COPY index.html /usr/share/nginx/html/

# ポート80を公開
EXPOSE 80

# Nginxはベースイメージで既に設定されているのでCMDは不要
```

実際に作成：

```bash
cat > Dockerfile.simple << 'EOF'
FROM nginx:alpine

LABEL maintainer="your-email@example.com"
LABEL description="Simple web server for Docker learning"

COPY index.html /usr/share/nginx/html/

EXPOSE 80
EOF
```

**3. イメージをビルド**

```bash
# イメージをビルド
# -t: タグ（名前）を付ける
# -f: Dockerfileを指定（デフォルトは"Dockerfile"）
docker build -t my-web-app:v1 -f Dockerfile.simple .

# ビルド過程を確認
# "."は現在のディレクトリをビルドコンテキストとして使用
```

**4. ビルドしたイメージを確認**

```bash
docker images | grep my-web-app
```

**5. コンテナを起動**

```bash
docker run -d -p 8080:80 --name my-app my-web-app:v1
```

**6. 動作確認**

ブラウザで `http://localhost:8080` にアクセスして、
作成したHTMLページが表示されることを確認します。

```bash
# コマンドラインで確認
curl http://localhost:8080
```

**7. クリーンアップ**

```bash
docker stop my-app
docker rm my-app
```

### Exercise 2: PythonアプリケーションのDockerfile

Pythonで簡単なWebアプリを作成してDockerize化します。

**1. アプリケーションファイルを作成**

```bash
# Pythonアプリを作成
cat > app.py << 'EOF'
from http.server import HTTPServer, BaseHTTPRequestHandler
import json
from datetime import datetime

class SimpleHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-type', 'application/json')
        self.end_headers()

        response = {
            'message': 'Hello from Docker!',
            'timestamp': datetime.now().isoformat(),
            'path': self.path
        }

        self.wfile.write(json.dumps(response, indent=2).encode())

def run(server_class=HTTPServer, handler_class=SimpleHandler, port=8000):
    server_address = ('', port)
    httpd = server_class(server_address, handler_class)
    print(f'Starting server on port {port}...')
    httpd.serve_forever()

if __name__ == '__main__':
    run()
EOF
```

**2. Dockerfileを作成**

```bash
cat > Dockerfile.python << 'EOF'
# ベースイメージ（公式のPython slim版）
FROM python:3.11-slim

# 作業ディレクトリを設定
WORKDIR /app

# アプリケーションファイルをコピー
COPY app.py .

# ポート8000を公開
EXPOSE 8000

# 環境変数を設定
ENV PYTHONUNBUFFERED=1

# コンテナ起動時のコマンド
CMD ["python", "app.py"]
EOF
```

**3. ビルドして実行**

```bash
# ビルド
docker build -t python-web-app:v1 -f Dockerfile.python .

# 実行
docker run -d -p 8000:8000 --name python-app python-web-app:v1

# ログを確認
docker logs python-app

# 動作確認
curl http://localhost:8000
curl http://localhost:8000/api/test
```

**4. 環境変数を上書きして実行**

```bash
# 既存のコンテナを停止・削除
docker stop python-app
docker rm python-app

# 環境変数を渡して起動
docker run -d -p 8000:8000 \
  --name python-app \
  -e PYTHONUNBUFFERED=1 \
  python-web-app:v1

# ログを確認（バッファリングなしで即座に表示される）
docker logs -f python-app
```

### Exercise 3: レイヤーを理解する

**1. イメージの履歴を確認**

```bash
# イメージのレイヤーを表示
docker history python-web-app:v1

# より詳細な情報
docker inspect python-web-app:v1
```

**2. ビルドキャッシュを体験**

app.pyを少し変更してみましょう：

```bash
# app.pyを編集（メッセージを変更）
cat > app.py << 'EOF'
from http.server import HTTPServer, BaseHTTPRequestHandler
import json
from datetime import datetime

class SimpleHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-type', 'application/json')
        self.end_headers()

        response = {
            'message': 'Hello from Docker! (Updated)',  # 変更
            'timestamp': datetime.now().isoformat(),
            'path': self.path,
            'version': '1.1'  # 追加
        }

        self.wfile.write(json.dumps(response, indent=2).encode())

def do_GET(self):
        # 省略
        pass

def run(server_class=HTTPServer, handler_class=SimpleHandler, port=8000):
    server_address = ('', port)
    httpd = server_class(server_address, handler_class)
    print(f'Starting server on port {port}...')
    httpd.serve_forever()

if __name__ == '__main__':
    run()
EOF

# 再ビルド（キャッシュが使われることに注目）
docker build -t python-web-app:v2 -f Dockerfile.python .
```

2回目のビルドでは、変更されていないレイヤーがキャッシュから取得されるため、
ビルドが高速になります。

## 📖 ベストプラクティス

### 1. .dockerignoreファイルを使う

不要なファイルをビルドコンテキストから除外します：

```bash
cat > .dockerignore << 'EOF'
# Git関連
.git
.gitignore

# Python関連
__pycache__
*.pyc
*.pyo
*.pyd
.Python
*.so
.venv
venv/

# ドキュメント
*.md
README*

# IDE
.vscode
.idea
*.swp
*.swo

# ログ
*.log

# OS
.DS_Store
Thumbs.db
EOF
```

### 2. 小さなベースイメージを選ぶ

- `alpine`: 最小限（5MB程度）
- `slim`: 必要最小限のパッケージ（~50MB）
- `フルイメージ`: すべてのパッケージ（~200MB以上）

### 3. レイヤーを最適化する

```dockerfile
# 悪い例：複数のRUNでレイヤーが増える
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git

# 良い例：1つのRUNでまとめる
RUN apt-get update && \
    apt-get install -y \
        curl \
        git && \
    rm -rf /var/lib/apt/lists/*
```

## 🧹 クリーンアップ

```bash
# コンテナを停止・削除
docker stop python-app 2>/dev/null || true
docker rm python-app 2>/dev/null || true
docker rm my-app 2>/dev/null || true

# イメージを削除
docker rmi my-web-app:v1
docker rmi python-web-app:v1
docker rmi python-web-app:v2
```

## ✅ チェックポイント

- [ ] Dockerfileを書いてイメージをビルドできましたか？
- [ ] FROM、COPY、RUN、CMD命令の違いを理解しましたか？
- [ ] WORKDIRの役割を理解しましたか？
- [ ] イメージのレイヤー構造を確認できましたか？
- [ ] ビルドキャッシュの動作を理解しましたか？

## 🎓 次のステップ

[03. Container Operations](../03-container-ops/instructions.md) に進んで、
より高度なコンテナ操作を学びましょう！
