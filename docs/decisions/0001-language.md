# 開発言語の選定

## 要件

GitHub Actions の composite action として、利用先のワークフローから版を固定して呼び出せること。
LICENSE の年を書き換え、更新用のブランチと PR を作る処理だけを持つ。

## 候補

composite action（bash）と、JavaScript action、Docker action を比べた。

## 選定理由

composite action（bash）を採用する。処理は sed と git、gh の呼び出しだけで、
ビルドや依存のロックが要らず、利用先の runner でそのまま動くため。

## 検証範囲

アプリケーションのテストとビルドはない。lint と整形の確認は lefthook で、
action.yml、ワークフロー、Markdown、設定ファイルに対して行う。
