# Fanclub Site PoC Roadmap

このドキュメントは、ファンクラブ向け会員制Webサイト（PoC）をローカルで動かすための
ディレクトリ構成案と開発ロードマップをまとめたものです。

## 概要

目的:
- ソフトウェア未経験でもAIを活用して開発できるワークフローを検証する
- 会員登録・認証・会員限定コンテンツの基本的な流れを PoC で確認する

対象技術スタック:
- TypeScript
- React (Vite)
- Node.js (TypeScript) + Express または Fastify
- PostgreSQL (Docker)
- Prisma (ORM)
- Docker / docker-compose

---

## 推奨ディレクトリ構成

- `README.md` : リポジトリ全体の説明
- `docs/` : ドキュメント（このファイル）
- `frontend/` : React アプリ（Vite + TypeScript）
  - `frontend/src/`
  - `frontend/public/`
  - `frontend/package.json`
- `backend/` : API サーバ（Node + TypeScript）
  - `backend/src/`
  - `backend/.env`
  - `backend/package.json`
- `prisma/` : Prisma スキーマとマイグレーション
  - `prisma/schema.prisma`
- `docker-compose.yml` : 開発用の Postgres 等
- `infra/` (任意) : Dockerfile、Azure デプロイ設定、GitHub Actions ワークフロー
- `projects/` (任意) : 実験的なスニペットや PoC

---

## 開発ロードマップ（短期：PoC）

目標 (1 週間目安):
- ローカル環境でサインアップ、ログイン、保護された会員ページが動作する
- Docker Compose で Postgres とバックエンドが連携する

ステップ:

1. リポジトリ初期化とスキャフォールド（所要: 半日〜1日）
   - `frontend` を Vite + React + TypeScript で作成
   - `backend` を Node + TypeScript の最小構成で作成
   - ルートに `docker-compose.yml` を追加（Postgres）

2. DB と ORM（所要: 半日）
   - `docker-compose up -d` で Postgres 起動
   - `prisma` を導入し、`User` スキーマを定義

3. 認証 API 実装（所要: 1日）
   - サインアップ（`POST /api/auth/signup`）
   - ログイン（`POST /api/auth/login`）
   - JWT 発行・検証ミドルウェア

4. フロントの認証 UI（所要: 1日）
   - サインアップ・ログイン画面
   - 認証トークンを保存（localStorage）し、保護ルートへ遷移

5. 会員限定ページ（所要: 半日）
   - 会員のみアクセスできる簡易ダッシュボード
   - バックエンドで認証をチェックしてコンテンツを返す

6. マイグレーションとシード（所要: 半日）
   - Prisma マイグレーションを作成
   - 初期ユーザーデータのシードスクリプト

7. E2E テストと起動スクリプト（所要: 半日）
   - 起動・停止の npm スクリプトを整備
   - 基本的な E2E（Playwright または Cypress）を1本

8. コンテナ化とデプロイ準備（所要: 1日）
   - `Dockerfile` を作成して各サービスをコンテナ化
   - GitHub Actions ワークフローテンプレートを追加

---

## ローカルでの簡易セットアップ手順（例）

1. ルートで Docker を使って Postgres を起動

```bash
# ルートディレクトリ
docker-compose up -d
```

2. `backend` の依存関係をインストールして開発サーバ起動

```bash
cd backend
npm install
npm run dev
```

3. `frontend` の依存関係をインストールして起動

```bash
cd frontend
npm install
npm run dev
```

4. ブラウザでフロントにアクセスしてサインアップ → ログイン → 会員ページ確認

---

## API と DB の最小設計案

- `User` テーブル（Prisma スキーマ）
  - id (UUID)
  - email (unique)
  - passwordHash
  - name
  - role ("member" | "admin")
  - createdAt

- 認証エンドポイント
  - `POST /api/auth/signup` { email, password, name }
  - `POST /api/auth/login` { email, password }
  - `GET /api/me` (認証 required)

---

## 推奨ツール・ライブラリ

- Frontend: Vite, React, React Router, React Query / SWR
- Backend: Express または Fastify, zod (validation), bcrypt, jsonwebtoken
- ORM: Prisma
- DB: PostgreSQL
- E2E: Playwright / Cypress
- CI/CD: GitHub Actions

---

## 次のアクション提案

- このドキュメントを確認して問題なければ、`frontend` と `backend` のスキャフォールドを作成します。
- 必要なら、`docker-compose.yml` と `prisma/schema.prisma` のテンプレートをこちらで作成します。

---

作業履歴: `README.md` を更新済み。現在このドキュメント作成中。
