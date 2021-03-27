作成: 2021年3月26日

---

ここでは僕の進捗状況や詰まった時のメモなどを書き留めていきます。

# 進捗状況
- 3/22 30ページくらいまで
- 3/23 38ページくらいまで
- 3/24~25 43ページくらいで詰まった
- 3/26 なんとか詰まったのを解消、現在50ページでgitに苦労したwwww
- 3/27 69ページまででーす

# メモ
よく詰まる。

## 3/26(日): USBに書き込んだけど動かん
そのまま。解消したのが3/26ね。<br>
最初exFATで 4GBのUSBメモリをフォーマットしてましたけど[このIssues](https://github.com/uchan-nos/os-from-zero/issues/17)を見てわかった。勝手に間違ったこと思ってただけみたい。<br>
結局FAT32にフォーマットし直したらできましたわ。よかった

## 3/26(日): Gitがわからん
ということで、十分間の検索タイム。結局[こちらのサイト](https://qiita.com/iaoiui/items/fc318fa75cce3227b638)にお世話になった。結局はQiita最高だってよ。<br>
ローカルに`~/workspace`ディレクトリを作ってからその中に`cd`で移動して
```bash
$ git clone https://github.com/uchan-nos/mikanos.git -b osbook_day02a --depth 1
```
したら成功。いぇい。
そのまま読み続ければいいのかな。
```bash
$ cd $HOME/workspace/mikanos
$ git checkout osbook_day02a
```
自分はどうやら成功したみたい。やったー