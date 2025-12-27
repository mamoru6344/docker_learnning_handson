# 04. Logs - ログ管理

## 🎯 目標

Dockerコンテナのログを効果的に管理し、トラブルシューティングに活用できるようになります。

## 📝 基本概念

### Dockerのログの仕組み

- コンテナの **STDOUT**（標準出力）と **STDERR**（標準エラー出力）を記録
- ログドライバがログの保存先と形式を制御
- デフォルトは `json-file` ドライバ

### 主要なログドライバ

| ドライバ | 説明 | 用途 |
|---------|------|------|
| `json-file` | JSON形式でファイル保存（デフォルト） | 開発環境 |
| `syslog` | syslogに送信 | Linux統合 |
| `journald` | systemd journalに送信 | systemd環境 |
| `gelf` | Graylogに送信 | ログ集約 |
| `fluentd` | Fluentdに送信 | ログ集約 |
| `awslogs` | Amazon CloudWatch Logs | AWS環境 |
| `none` | ログを記録しない | パフォーマンス重視 |

## 🚀 ハンズオン

### Exercise 1: 基本的なログ操作

**1. ログを生成するコンテナを起動**

```bash
# ログを継続的に出力するコンテナ
docker run -d --name log-generator alpine sh -c \
  'while true; do echo "$(date) - Log message number $((i++))"; sleep 2; done'

# ログを表示
docker logs log-generator

# リアルタイムでログを追跡（-f: follow）
docker logs -f log-generator

# Ctrl+C で終了
```

**2. ログ表示オプション**

```bash
# 最新10行のみ表示
docker logs --tail 10 log-generator

# タイムスタンプ付きで表示
docker logs -t log-generator

# 最近5分間のログ
docker logs --since 5m log-generator

# 特定時刻以降のログ
docker logs --since "2024-01-01T00:00:00" log-generator

# 特定時刻までのログ
docker logs --until "2024-12-31T23:59:59" log-generator

# 組み合わせ
docker logs --tail 20 -t --since 1m log-generator
```

### Exercise 2: ログドライバの設定

**1. デフォルト設定の確認**

```bash
# Dockerデーモンのログドライバ確認
docker info | grep "Logging Driver"

# 特定コンテナのログドライバ確認
docker inspect log-generator | grep -A 5 LogConfig
```

**2. json-fileドライバの設定**

```bash
# ログローテーション設定
docker run -d \
  --name log-with-rotation \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  alpine sh -c 'while true; do echo "Log message: $(date)"; sleep 1; done'

# 設定を確認
docker inspect log-with-rotation | grep -A 10 LogConfig

# ログファイルの場所
docker inspect log-with-rotation | grep LogPath

# ログファイルのサイズを確認
docker inspect log-with-rotation --format='{{.LogPath}}' | xargs ls -lh
```

**3. syslogドライバ（Linux）**

```bash
# syslogに送信
docker run -d \
  --name log-to-syslog \
  --log-driver syslog \
  --log-opt syslog-address=udp://localhost:514 \
  --log-opt tag="docker/{{.Name}}" \
  alpine sh -c 'while true; do echo "Syslog message"; sleep 5; done'

# syslogで確認（Linux）
# tail -f /var/log/syslog | grep docker
```

### Exercise 3: アプリケーションログの実践

**1. 構造化ログを出力するアプリ**

```bash
mkdir -p logging-demo && cd logging-demo

cat > app.js << 'EOF'
const levels = ['INFO', 'WARN', 'ERROR', 'DEBUG'];

function log(level, message, meta = {}) {
  const logEntry = {
    timestamp: new Date().toISOString(),
    level: level,
    message: message,
    ...meta
  };
  console.log(JSON.stringify(logEntry));
}

let counter = 0;
setInterval(() => {
  const level = levels[Math.floor(Math.random() * levels.length)];
  log(level, `Processing request ${++counter}`, {
    requestId: Math.random().toString(36).substr(2, 9),
    duration: Math.floor(Math.random() * 1000)
  });

  // たまにエラーを出力
  if (counter % 10 === 0) {
    console.error('ERROR: Something went wrong!');
  }
}, 1000);
EOF

cat > Dockerfile << 'EOF'
FROM node:18-alpine
WORKDIR /app
COPY app.js .
CMD ["node", "app.js"]
EOF

# ビルドして実行
docker build -t logging-demo .

docker run -d \
  --name app-logger \
  --log-opt max-size=5m \
  --log-opt max-file=2 \
  logging-demo

# JSONログを確認
docker logs app-logger | head -5

# jqで整形（jqがインストールされている場合）
docker logs app-logger 2>/dev/null | head -5 | jq .
```

**2. ログレベルでフィルタリング**

```bash
# ERRORレベルのみ抽出
docker logs app-logger 2>&1 | grep ERROR

# JSONログから特定レベルを抽出（jq使用）
docker logs app-logger 2>&1 | jq -r 'select(.level=="ERROR")'

# 特定の条件でフィルタ
docker logs app-logger 2>&1 | jq -r 'select(.duration > 500)'
```

### Exercise 4: マルチコンテナアプリのログ管理

**1. Docker Composeでのログ設定**

```bash
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  web:
    image: nginx:alpine
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
        labels: "service=web"
    ports:
      - "8080:80"

  api:
    build: .
    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "2"
        labels: "service=api"

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: password
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
        labels: "service=db"
EOF

# 起動
docker-compose up -d

# 全サービスのログを表示
docker-compose logs

# 特定サービスのログ
docker-compose logs api

# リアルタイム表示
docker-compose logs -f web api

# タイムスタンプ付き
docker-compose logs -t --tail 20

# クリーンアップ
docker-compose down
```

### Exercise 5: Fluentdへのログ転送

**1. Fluentd設定**

```bash
mkdir -p fluentd && cd fluentd

cat > fluent.conf << 'EOF'
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match docker.**>
  @type file
  path /fluentd/log/docker.*.log
  compress gzip
  <format>
    @type json
  </format>
  <buffer time>
    timekey 1h
    timekey_wait 10m
    flush_mode interval
    flush_interval 30s
  </buffer>
</match>
EOF

cat > Dockerfile << 'EOF'
FROM fluent/fluentd:v1.16-1
USER root
RUN apk add --no-cache --update build-base ruby-dev
USER fluent
COPY fluent.conf /fluentd/etc/
EOF

# Fluentdコンテナを起動
docker build -t custom-fluentd .

docker run -d \
  --name fluentd \
  -p 24224:24224 \
  -v $(pwd)/logs:/fluentd/log \
  custom-fluentd

cd ..

# アプリケーションからFluentdにログ送信
docker run -d \
  --name app-to-fluentd \
  --log-driver=fluentd \
  --log-opt fluentd-address=localhost:24224 \
  --log-opt tag="docker.{{.Name}}" \
  alpine sh -c 'while true; do echo "Message to Fluentd: $(date)"; sleep 2; done'

# ログファイルを確認
sleep 10
ls -lh fluentd/logs/

# クリーンアップ
docker rm -f app-to-fluentd fluentd
rm -rf fluentd
```

### Exercise 6: ELKスタック統合（概要）

**Elasticsearch + Logstash + Kibana:**

```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"

  logstash:
    image: docker.elastic.co/logstash/logstash:8.11.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch

  app:
    image: nginx
    logging:
      driver: gelf
      options:
        gelf-address: "udp://logstash:12201"
        tag: "nginx"
```

### Exercise 7: ログのトラブルシューティング

**1. コンテナが起動しない場合**

```bash
# 起動に失敗するコンテナ
docker run -d --name failing-app alpine sh -c 'echo Starting...; exit 1'

# ログで原因を確認
docker logs failing-app

# 詳細なイベントログ
docker events --filter container=failing-app
```

**2. ログが出力されない場合**

```bash
# アプリケーションが標準出力に書いているか確認
docker exec failing-app ps aux

# ログドライバを確認
docker inspect failing-app | grep LogConfig

# ログファイルへの直接アクセス
docker inspect failing-app --format='{{.LogPath}}' | xargs cat
```

**3. ログサイズの問題**

```bash
# ログファイルサイズを確認
docker inspect app-logger --format='{{.LogPath}}' | xargs du -h

# ディスク使用量
docker system df

# ログをクリア（コンテナ削除＆再作成）
docker rm -f app-logger
# 再作成...
```

## 📖 ベストプラクティス

### 1. 構造化ログを使用

```javascript
// ❌ 悪い例
console.log('User login: ' + username);

// ✅ 良い例
console.log(JSON.stringify({
  event: 'user.login',
  username: username,
  timestamp: new Date().toISOString(),
  ip: req.ip
}));
```

### 2. ログレベルを適切に使用

```javascript
console.log('INFO: Normal operation');
console.warn('WARN: Deprecated API used');
console.error('ERROR: Database connection failed');
```

### 3. ログローテーションを設定

```bash
docker run -d \
  --log-opt max-size=50m \
  --log-opt max-file=5 \
  myapp
```

### 4. 機密情報をログに出力しない

```javascript
// ❌ 悪い例
console.log('Password: ' + password);

// ✅ 良い例
console.log('Authentication attempt for user: ' + username);
```

### 5. Docker Composeでのデフォルト設定

```yaml
version: '3.8'

x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"

services:
  web:
    image: nginx
    logging: *default-logging

  api:
    image: myapi
    logging: *default-logging
```

## 🧹 クリーンアップ

```bash
cd ..
rm -rf logging-demo

# コンテナを削除
docker rm -f log-generator log-with-rotation log-to-syslog app-logger 2>/dev/null || true
```

## ✅ チェックポイント

- [ ] `docker logs`コマンドを使いこなせますか？
- [ ] ログドライバの種類と用途を理解しましたか？
- [ ] ログローテーションを設定できますか？
- [ ] 構造化ログの重要性を理解しましたか？
- [ ] ログを使ったトラブルシューティングができますか？

## 🎓 次のステップ

Phase 2完了です！おめでとうございます！🎉

[Phase 3: 応用編](../../phase3-advanced/README.md) に進んで、
さらに高度なDocker技術を学びましょう！
