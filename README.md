# 野生のイエネコ ポートフォリオ

## Vercelへのデプロイ手順

### 1. GitHubにアップロード
1. [github.com](https://github.com) にログイン
2. 右上の「+」→「New repository」
3. Repository name: `portfolio`
4. Public を選択
5. 「Create repository」をクリック
6. 「Upload files」でこのフォルダの**中身を全て**アップロード
7. 「Commit changes」をクリック

### 2. Vercelにデプロイ
1. [vercel.com](https://vercel.com) にアクセス
2. 「Sign up」→「Continue with GitHub」でGitHubアカウントでログイン
3. 「Add New Project」をクリック
4. 先ほど作った `portfolio` リポジトリを選択
5. 「Deploy」をクリック

### 3. 完了！
数分でURLが発行されます。
例: `https://portfolio-xxx.vercel.app`

---

## ローカルで確認する場合

```bash
npm install
npm run dev
```

ブラウザで http://localhost:3000 を開く
