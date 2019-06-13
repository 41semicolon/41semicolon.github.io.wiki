## Youtube to DVD
**概要**: youtube-dl を使ってYotubeプレイリストをまとめてローカルに保存。DVDStylerを使ってオーサリング。ImgBurnで焼く

**youtube-dl**: `pip install youtube-dl`で簡単に導入できる。コマンドラインツールとして利用する。保存ファイル名をある程度柔軟に指定できるのでその機能を使った方が良い。典型的には以下のような使い方になりそう

```
youtube-dl https://www.youtube.com/watch?list=RDPs7Q84YE9is -o %(playlist_index)s-%(title)s.%(ext)s
```

`youtube-dl`の各種オプションは必要になったら[公式ドキュメント](https://github.com/ytdl-org/youtube-dl/blob/master/README.md)をみる