# 🚀 Docker学習ハンズオン - クイックスタート

このガイドでは、すぐに学習を開始できるよう、最小限のステップで始める方法を説明します。

## ⚡ 5分で始める

### 1. Dockerのインストール確認

```bash
# Dockerがインストールされているか確認
docker --version

# Docker動作確認
docker run hello-world
```

**Dockerがインストールされていない場合:**
- Windows/Mac: [Docker Desktop](https://www.docker.com/products/docker-desktop) をインストール
- Linux: [Docker Engine](https://docs.docker.com/engine/install/) をインストール

### 2. リポジトリの確認

```bash
# 現在のディレクトリを確認
pwd
# 出力: /home/m_miyoshi/dev/docker_learnning_handson

# ファイル構成を確認
ls -la
```

### 3. 最初のレッスンを開始

```bash
# Phase 1（基礎編）から開始
cd phase1-basics/01-hello-docker

# 手順を表示
cat instructions.md
```

## 📚 学習パス

### 🎯 初心者向け（推奨パス）

完全な初心者の方は、この順序で進めてください：

```bash
# Week 1: 基礎編（約2-3時間）
phase1-basics/
  ├── 01-hello-docker/        # Dockerコマンドの基本（30分）
  ├── 02-basic-dockerfile/    # Dockerfile入門（45分）
  └── 03-container-ops/       # コンテナ操作（45分）

# Week 2: 実践編（約3-4時間）
phase2-practice/
  ├── 01-build-layers/        # ビルド最適化（60分）
  ├── 02-networking/          # ネットワーク（60分）
  ├── 03-volumes/             # データ永続化（45分）
  └── 04-logs/                # ログ管理（30分）

# Week 3: 応用編（約4-5時間）
phase3-advanced/
  ├── 01-multistage-build/    # マルチステージビルド（60分）
  ├── 02-proxy-config/        # Proxy設定（45分）
  ├── 03-security/            # セキュリティ（90分）
  └── 04-production-ready/    # 本番環境準備（90分）

# Week 4: 最終演習（約6-8時間）
final-project/                # 実践的なアプリケーション構築
```

### ⚡ 速習コース（経験者向け）

基本的なLinuxコマンドとプログラミング経験がある方：

```bash
# Day 1（3時間）
- Phase 1全体をざっと確認
- Phase 2の01-build-layers と 02-networking

# Day 2（3時間）
- Phase 2の03-volumes と 04-logs
- Phase 3の01-multistage-build

# Day 3（4時間）
- Phase 3の02-proxy-config と 03-security
- Phase 3の04-production-ready

# Day 4-5（8-10時間）
- 最終演習の完成
```

### 🎯 目的別学習パス

#### 「とりあえずDockerを使いたい」
```bash
1. phase1-basics/01-hello-docker/      # 基本コマンド
2. phase1-basics/02-basic-dockerfile/  # Dockerfile作成
3. phase2-practice/03-volumes/         # データ永続化
   → Docker Composeを使って開発環境を構築
```

#### 「本番環境で使いたい」
```bash
1. phase1-basics/ 全体                  # 基礎固め
2. phase3-advanced/01-multistage-build/ # イメージ最適化
3. phase3-advanced/03-security/         # セキュリティ
4. phase3-advanced/04-production-ready/ # 本番環境構築
5. final-project/                       # 実践
```

#### 「セキュリティを重視したい」
```bash
1. phase1-basics/01-hello-docker/       # 基本
2. phase3-advanced/03-security/         # セキュリティ徹底
3. phase3-advanced/02-proxy-config/     # 企業ネットワーク対応
4. phase3-advanced/04-production-ready/ # セキュアな本番環境
```

## 📖 各レッスンの進め方

### 基本的な流れ

1. **README.mdを読む**: 各フェーズの概要を理解
2. **instructions.mdを読む**: 具体的な手順を確認
3. **コマンドを実行**: 実際に手を動かす
4. **結果を確認**: 何が起きたか理解する
5. **次に進む**: チェックポイントを確認してから

### 推奨の学習方法

```bash
# 1. ディレクトリに移動
cd phase1-basics/01-hello-docker

# 2. 手順を確認
cat instructions.md | less  # または好きなエディタで開く

# 3. コマンドを1つずつ実行
docker run hello-world

# 4. 結果を確認・理解
docker ps -a

# 5. クリーンアップ
docker container prune

# 6. 次のレッスンへ
cd ../02-basic-dockerfile
```

## 💡 学習のコツ

### ✅ DO（やるべきこと）

- **コマンドを実際に実行する**: 読むだけでなく、必ず手を動かす
- **エラーを恐れない**: エラーは学習の機会
- **なぜそうなるか考える**: コマンドの意味を理解する
- **メモを取る**: 重要なポイントを記録
- **定期的に復習**: 忘れたら戻って確認

### ❌ DON'T（避けるべきこと）

- **コピペだけで進めない**: 理解せずに進まない
- **エラーを無視しない**: エラーメッセージをよく読む
- **飛ばさない**: 順序通りに進める
- **完璧を求めすぎない**: わからなければ先に進んで後で戻る

## 🆘 困ったときは

### よくある問題と解決方法

**1. Dockerコマンドが見つからない**
```bash
# Dockerがインストールされているか確認
which docker

# パスを確認
echo $PATH

# Dockerサービスが起動しているか確認（Linux）
sudo systemctl status docker
```

**2. 権限エラー（permission denied）**
```bash
# Linuxの場合、ユーザーをdockerグループに追加
sudo usermod -aG docker $USER

# ログアウト・再ログインが必要
# または
newgrp docker
```

**3. ディスク容量不足**
```bash
# 未使用のリソースをクリーンアップ
docker system prune -a

# ボリュームも削除
docker system prune -a --volumes
```

**4. コンテナが起動しない**
```bash
# ログを確認
docker logs container_name

# 詳細情報を確認
docker inspect container_name

# イベントログを確認
docker events
```

### 学習リソース

- [Docker公式ドキュメント](https://docs.docker.com/)
- [Dockerfile リファレンス](https://docs.docker.com/engine/reference/builder/)
- [Docker Hub](https://hub.docker.com/) - 公式イメージを探す

## 🎯 学習目標の確認

各フェーズ完了後、以下を自問してください：

### Phase 1完了後
- [ ] `docker run`, `docker ps`, `docker logs` を使えますか？
- [ ] 簡単なDockerfileを書いてビルドできますか？
- [ ] コンテナの起動・停止・削除ができますか？

### Phase 2完了後
- [ ] ビルドキャッシュを最適化できますか？
- [ ] Dockerネットワークを作成・管理できますか？
- [ ] ボリュームでデータを永続化できますか？
- [ ] ログを確認・管理できますか？

### Phase 3完了後
- [ ] マルチステージビルドを実装できますか？
- [ ] Proxy環境でDockerを使用できますか？
- [ ] セキュリティベストプラクティスを適用できますか？
- [ ] 本番環境用のDockerfileを作成できますか？

### 最終演習完了後
- [ ] 実際の開発環境をDocker化できますか？
- [ ] セキュリティを考慮したイメージを作成できますか？
- [ ] 本番環境にデプロイできますか？
- [ ] トラブルシューティングができますか？

## 🚀 さあ、始めましょう！

準備ができたら、Phase 1から始めてください：

```bash
cd phase1-basics
cat README.md
```

**頑張ってください！🐳**

---

## 📞 サポート

質問や問題がある場合：
1. まず該当レッスンの instructions.md を再確認
2. エラーメッセージをよく読む
3. Docker公式ドキュメントを参照
4. それでも解決しない場合は、エラーメッセージとコマンドを記録して質問

Happy Dockering! 🎉
