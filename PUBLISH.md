# 個人GitHubで公開する手順（GitHub Pages / パブリック）

## 0. 事前

- 個人の GitHub アカウントにログインしていること
- ローカルに Git がインストール済みであること（`git --version` で確認）

## 1. GitHub でリポジトリを作成

1. https://github.com/new を開く
2. Repository name: `simple-crm`（任意）
3. Public を選択
4. README や .gitignore は「追加しない」（このフォルダに既にあるため）
5. 「Create repository」

## 2. ローカルから push

このフォルダ（`simple-crm`）でターミナルを開いて、以下を実行します。
`<ユーザー名>` は自分の GitHub ユーザー名に置き換えてください。

```bash
cd simple-crm
git init
git add .
git commit -m "簡易CRM プロトタイプ 初回コミット"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/simple-crm.git
git push -u origin main
```

## 3. GitHub Pages を有効化

1. リポジトリの **Settings** → 左メニュー **Pages**
2. **Source** を「Deploy from a branch」
3. **Branch** を `main` / フォルダ `/ (root)` にして **Save**
4. 数分待つと公開URLが表示されます:

```
https://<ユーザー名>.github.io/simple-crm/
```

## 4. 以降の更新

ファイルを編集したら以下だけで反映されます。

```bash
git add .
git commit -m "更新内容のメモ"
git push
```

## 補足

- トップページ（`index.html`）がそのままプロトタイプ画面です。
- 認証をかけたい / 社外に見せたくない場合は Public ではなく Private リポジトリ＋別のホスティング（Cloudflare Access 等）を検討してください。GitHub Pages は Public 公開が前提です。
