# 最終演習：本番環境を想定した開発環境Dockerfileの作成

## 🎯 目標

これまで学んだすべての知識を活用して、実際の現場で使用できる本番品質のDockerfileを作成します。

## 📋 要件定義

以下の要件を満たすDockerfileを作成してください：

### 機能要件

1. **アプリケーション**: Node.js + Express + PostgreSQLのWebアプリケーション
2. **環境**: 開発環境と本番環境の両方に対応
3. **データ永続化**: データベースデータの永続化
4. **ネットワーク**: 適切なネットワークセグメンテーション

### 非機能要件

1. **セキュリティ**
   - 非rootユーザーで実行
   - 脆弱性スキャンをパス
   - Secretsを安全に管理
   - 最小権限の原則

2. **パフォーマンス**
   - マルチステージビルドでイメージサイズ最小化
   - レイヤーキャッシュの最適化
   - 不要なファイルの除外

3. **運用性**
   - ヘルスチェック機能
   - 適切なログ出力
   - 環境変数による設定管理
   - Graceful shutdown

4. **Proxy対応**
   - 企業ネットワーク環境での動作
   - ビルド時・実行時のProxy設定

## 🏗️ プロジェクト構成

```
final-project/
├── README.md（このファイル）
├── app/                    # アプリケーションコード
│   ├── src/
│   │   ├── index.js       # メインアプリケーション
│   │   ├── db.js          # DB接続
│   │   └── routes/        # APIルート
│   ├── package.json
│   ├── package-lock.json
│   └── .nvmrc
├── docker/                 # Docker関連ファイル
│   ├── Dockerfile         # 本番用Dockerfile
│   ├── Dockerfile.dev     # 開発用Dockerfile
│   ├── .dockerignore
│   └── entrypoint.sh
├── docker-compose.yml      # ローカル開発用
├── docker-compose.prod.yml # 本番想定
├── .env.example            # 環境変数サンプル
└── docs/
    ├── DEPLOYMENT.md       # デプロイ手順
    └── SECURITY.md         # セキュリティ対策
```

## 🚀 実装ガイド

### Step 1: アプリケーション作成

まず、サンプルアプリケーションを作成します。

### Step 2: Dockerfileの作成

以下の要素を含むDockerfileを作成してください：

#### 必須要素

- [ ] マルチステージビルド
- [ ] 適切なベースイメージ選択（alpine推奨）
- [ ] 非rootユーザーでの実行
- [ ] ヘルスチェック
- [ ] .dockerignoreの活用
- [ ] レイヤーキャッシュの最適化

#### セキュリティ要素

- [ ] 脆弱性の少ないベースイメージ
- [ ] 最小権限の原則
- [ ] Secretsの安全な管理
- [ ] 不要なツールの削除

#### Proxy対応要素

- [ ] ビルド時のProxy設定
- [ ] パッケージマネージャのProxy設定
- [ ] 環境変数のクリーンアップ

### Step 3: Docker Composeの設定

開発環境と本番環境の両方に対応したdocker-compose.ymlを作成してください。

#### 含めるべきサービス

- [ ] Webアプリケーション
- [ ] PostgreSQLデータベース
- [ ] Nginx（リバースプロキシ）
- [ ] Redis（キャッシュ、オプション）

#### ネットワーク設計

- [ ] フロントエンドネットワーク
- [ ] バックエンドネットワーク
- [ ] 適切なネットワークセグメンテーション

## 📝 実装スタート

それでは実装を始めましょう！

```bash
cd app
cat setup-instructions.md
```

## ✅ 完成チェックリスト

### 基本機能
- [ ] `docker build`でエラーなくビルドできる
- [ ] `docker-compose up`で全サービスが起動する
- [ ] ブラウザでアプリケーションにアクセスできる
- [ ] データベース接続が正常に動作する
- [ ] APIエンドポイントが応答する

### セキュリティ
- [ ] 非rootユーザーで実行されている
- [ ] `docker scan`で重大な脆弱性がない（HIGH以下）
- [ ] 環境変数が適切に管理されている
- [ ] 不要なポートが公開されていない

### パフォーマンス
- [ ] 本番イメージが200MB以下
- [ ] ビルドキャッシュが効いている（2回目のビルドが高速）
- [ ] 不要なファイルが含まれていない

### 運用性
- [ ] ヘルスチェックが動作する
- [ ] ログが適切に出力される
- [ ] Graceful shutdownが動作する
- [ ] 環境変数で設定を変更できる

### Proxy対応
- [ ] Proxy環境でビルドできる
- [ ] Proxy設定が本番イメージに残っていない
- [ ] 非Proxy環境でも動作する

## 🎓 学習の振り返り

完成したら、以下の質問に答えてみましょう：

1. マルチステージビルドでどれだけイメージサイズを削減できましたか？
2. セキュリティスキャンで見つかった脆弱性をどう対処しましたか？
3. レイヤーキャッシュの最適化で気をつけたポイントは？
4. 本番環境で特に注意すべきセキュリティ対策は？
5. Proxy環境と非Proxy環境で同じDockerfileを使う工夫は？

## 🏆 ボーナスチャレンジ

余裕があれば、以下も実装してみましょう：

- [ ] CI/CDパイプライン設定（GitHub Actions）
- [ ] Kubernetes用マニフェスト作成
- [ ] Prometheusメトリクス公開
- [ ] 分散トレーシング（OpenTelemetry）
- [ ] イメージの自動脆弱性スキャン

## 📚 参考リソース

- [Dockerfile ベストプラクティス](https://docs.docker.com/develop/dev-best-practices/)
- [セキュリティスキャン](https://docs.docker.com/engine/scan/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Compose](https://docs.docker.com/compose/)

---

頑張ってください！🚀
