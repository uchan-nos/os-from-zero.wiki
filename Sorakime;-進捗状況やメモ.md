作成: 2021年3月26日<br>
最終更新: 2021年3月30日

---

ここでは僕の進捗状況や詰まった時のメモなどを書き留めていきます。

# 進捗状況
- 3/22 30ページくらいまで
- 3/23 38ページくらいまで
- 3/24~25 43ページくらいで詰まった
- 3/26 なんとか詰まったのを解消、現在50ページでgitに苦労したwwww
- 3/27 69ページまで
- 3/28 71ページまで
- 3/28~29 いろいろあって泣いてた
- 3/30 82ページくらいまで
- 3/31~4/1 わからん(83ページまでは行けた)
- 4/2~4 帰省したため停滞
- 4/6~7 疲れたため停滞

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


## 3/30(火): コマンド入力で手こずった
やり方はわかってる。
```bash
$ clang++ -02 -Wall -g -target=x86_64-elf -ffreestanding -mno-red-zone \
> -fno-exceptions -fno-rtti -std=c++17 -c main.cpp
```

ただ、なぜかめっちゃミスる。入力で。はじめはこれだよ!
```bash
$ clang++ -02 -Wall -g -target=x86_64-elf -ffreestanding -mno-red-zone \
> -fno-exceptions -fno-rtti -std=c kernel/main.cpp
```
あと、カレントディレクトリを移動してないせいで最後のところ`kernel/main.cpp`ってなってましたけど、これは普通にいけました。<br>
正直、表記が
```bash
$ clang++ -O2 -Wall -g --target=x86_64-elf -ffreestanding -mno-red-zone \
 -fno-exceptions -fno-rtti -std=c++17 main.cpp
```
てなってるのは読みにくいかな(´・ω・`)<br>
どうせならもっと上に書いた感じに書いてくれたら読みやすいのになぁ。。

## 3/30(火曜日)?: `$HOME/edk2`で`build`できない
シンプルな理由。<br>
```bash
$ source edksetup.sh 
```
これ実行してないからだったわ。環境がおかしいとかなんとか、そういう話じゃなくてよかった。。。<br>
とりあえず[ここ](https://teratail.com/questions/210793)見てました。

## 3/30(火曜日)?: どうやってディレクトリ丸まる削除すんねん()
```bash
$ rm -rf <削除したいディレクトリ>
```
だそうです。以上

---
間違えてたら連絡ください。iztob1350[あっと]yahoo.co.jpにメールください。よくある感じで[あっと]は@に変えてください。スパム防止ー