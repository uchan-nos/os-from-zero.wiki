[[home|snaka;-home]]

- `sbrk()` とは
  - プログラムブレークを設定する関数
  - プログラムブレークとは
    - Unix システムにおいて各プロセスが使えるメモリ領域の末尾を指すアドレス
  - プログラムブレークを後ろに移動することでプロセスが利用可能なメモリ領域を拡張する
  - 参考: [Ubuntu Manpage: brk, sbrk - データセグメントのサイズの変更する](http://manpages.ubuntu.com/manpages/bionic/ja/man2/brk.2.html)

`osbook_day09a` の実行結果(描画レイヤーの概念ができた)

[<img src=https://i.gyazo.com/dd89120efd9614608991384a542d499d.png width=400>](https://i.gyazo.com/dd89120efd9614608991384a542d499d.png)

 (「ゼロからのOS自作入門」内田公太著、マイナビ出版 P.xxx から引用)

[<img src=https://i.gyazo.com/4f6c11638369e139626e36031a08d747.png width=400>](https://i.gyazo.com/4f6c11638369e139626e36031a08d747.png)

- タイマを処理時間計測の目的で単発で利用する
  - Divide Configuration での分周比は 1 (`0b1011`)
  - LVT Timer
    - Mask は `1` (=割り込み不許可)
    - Timer Mode は `0` (=単発モード)

[<img src=https://i.gyazo.com/2a6a9694f01dd5a1d8c51ea296e06148.png width=400>](https://i.gyazo.com/2a6a9694f01dd5a1d8c51ea296e06148.png)

`osbook_day09b` の実行結果(改善前) 

[<img src=https://i.gyazo.com/1420cc018910a929f3e00cf93d276a21.gif width=400>](https://i.gyazo.com/1420cc018910a929f3e00cf93d276a21.gif)

`osbook_day09e` の実行結果(memcopyで速度改善)

[<img src=https://i.gyazo.com/3988206832ded3b3a35acab92aeff5de.gif width=400>](https://i.gyazo.com/3988206832ded3b3a35acab92aeff5de.gif)