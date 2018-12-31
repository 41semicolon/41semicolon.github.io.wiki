手元のPC (Xiaomi Notebook) で機械学習の環境設定をした際のメモ

## GPU設定
グラボの名称を調べ MX150であることを確認。NVIDIAのWebサイトからドライバをダウンロード(500MBくらい）。ポチポチクリックしてドライバの最新化。[公式サイト](https://www.geforce.com/hardware/notebook-gpus/geforce-mx150)でCUDA対応していることを確認。

## Conda/Notebook設定
生のPythonを入れるよりも、全部入りの環境であるAnacondaを入れた方が楽なので、AnacondaのWebサイトから Python3.7対応のインストーラーをダウンロードしてポチポチやる。起動しやすいようにAnacondaプロンプトをタスクバーにピン止め。`python -V`でバージョンを確認。Ctrl+Z でREPLが終わることを確認。

`pip install notebook` でインストールして `jupyter notebook`で起動&Webブラウザが勝手に立ち上がることを確認。Python 3のノートが作れる＆pythonの実行ができることを確認。



