# Docker学習ハンズオン

このリポジトリは、Dockerの基礎から実践的な開発環境構築までを学ぶためのハンズオン教材です。

## 📋 前提条件

- Docker Desktop（Windows/Mac）またはDocker Engine（Linux）がインストールされていること
- 基本的なLinuxコマンドの知識

## 🎯 学習目標

1. Dockerの基本概念とコマンドを理解する
2. Dockerfileを使ったイメージビルドができるようになる
3. コンテナのネットワークとボリュームを理解する
4. 実際の開発環境で使用できるDockerfileを作成できるようになる

## 📚 カリキュラム

### Phase 1: 基礎編（約30分）
- [x] 環境構築の確認
- [ ] 1-1. 基本コマンド
- [ ] 1-2. イメージとコンテナ
- [ ] 1-3. Dockerfileの基本

### Phase 2: 実践編（約45分）
- [ ] 2-1. ビルドプロセスとレイヤー
- [ ] 2-2. ネットワーク設定
- [ ] 2-3. ボリュームとデータ永続化
- [ ] 2-4. ログ管理

### Phase 3: 応用編（約60分）
- [ ] 3-1. マルチステージビルド
- [ ] 3-2. Proxy設定
- [ ] 3-3. セキュリティベストプラクティス
- [ ] 3-4. 本番環境用Dockerfile作成

## 🚀 はじめ方

各フェーズのディレクトリに移動して、README.mdの指示に従ってください。

```bash
cd phase1-basics
cat README.md
```

## 📁 ディレクトリ構成

```
docker_learning_handson/
├── README.md（このファイル）
├── phase1-basics/          # 基礎編
│   ├── README.md
│   ├── 01-hello-docker/
│   ├── 02-basic-dockerfile/
│   └── 03-container-ops/
├── phase2-practice/        # 実践編
│   ├── README.md
│   ├── 01-build-layers/
│   ├── 02-networking/
│   ├── 03-volumes/
│   └── 04-logs/
├── phase3-advanced/        # 応用編
│   ├── README.md
│   ├── 01-multistage-build/
│   ├── 02-proxy-config/
│   ├── 03-security/
│   └── 04-production-ready/
└── final-project/          # 最終演習
    ├── README.md
    └── app/
```

## 🔧 Dockerインストール確認

```bash
# Dockerバージョン確認
docker --version

# Docker動作確認
docker run hello-world
```

もしDockerがインストールされていない場合は、以下を参照してください：
- Windows/Mac: [Docker Desktop](https://www.docker.com/products/docker-desktop)
- Linux: [Docker Engine](https://docs.docker.com/engine/install/)

## 💡 学習のコツ

1. 各コマンドを実際に実行して、結果を確認する
2. エラーが出たら、エラーメッセージをよく読む
3. 各ステップで何が起きているか理解してから次に進む
4. 分からないことは気軽に質問する

## 📖 参考リソース

- [Docker公式ドキュメント](https://docs.docker.com/)
- [Dockerfile リファレンス](https://docs.docker.com/engine/reference/builder/)
- [Docker セキュリティベストプラクティス](https://docs.docker.com/develop/security-best-practices/)

---

それでは、Phase 1から始めましょう！
