# Guideline

## 文字・改行コード
UTF-8 / LF

## branch名
- 機能追加・改修

    `feature/`

  - おばけ画像、3Dモデル追加時は`feature/(画像タイトル)`でbranchを作成する

- 不具合修正

    `issue/`

## Pull Request
- PR作成者以外でコードをレビューし、OKであればレビューした人がmergeする
- タスクごとの粒度はそこまで細かく決めないので、PRのメッセージなどにどこまで対応したか書いていく
- 開発中に出てきた困りごとはissueとして追加していき、後々の対応タスクとして残していく

## 開発時に使うコマンド

### develop server
`yarn serve`

### production build
`yarn build`

### lint and fix
`yarn lint`