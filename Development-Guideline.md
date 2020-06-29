# Guideline

## 体裁
- 文字コード / 改行コード
  - UTF-8 / LF

## branch名
- 機能追加・改修

    `feature/`

  - おばけ画像、3Dモデル追加のみの時は`feature/(画像タイトル)`でbranchを作成する

- 不具合修正

    `bugfix/`

## Component
- propsは以下の条件で定義する
  - `type`を必ず指定する
  - 必須な要素は`required: true`にする
  - `required != true` であれば、defaultを定義する

## Pull Request
- PR作成者以外でコードをレビューし、OKであればレビューした人がmergeする
- タスクごとの粒度はそこまで細かく決めないので、PRのメッセージなどにどこまで対応したか書いていく
- 開発中に出てきた困りごとはissueとして追加していき、後々の対応タスクとして残していく

## Github Projects
1. 手動作成したタスクは実装者へのタスクとし、PR作成時にDoneへ移動させる
1. PR作成時に自動生成されたタスクはProcessingに移動させる
1. PRがmergeされたタイミングでPRのタスクをDoneに移動させる

## 開発時に使うコマンド

### develop server (webpack-dev-server)
- `yarn serve`
- `yarn serve:vr`

### production build (webpack)
- `yarn build`
- `yarn build:dev`

### lint (eslint)
- `yarn lint`
- `yarn lint --fix`