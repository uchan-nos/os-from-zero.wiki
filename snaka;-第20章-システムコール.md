[[home|snaka;-home]]

コンパイルされたバイナリに含まれているシンボルを見る

```
$ nm -C kernel/kerne.elf | grep printk
```

`osbook_day20a` の実行結果(OS側で定義している関数をアプリケーション側から直接呼び出してみる)

[<img src=https://i.gyazo.com/dca35f58107bd009e4351113efbfa208.png width=400>](https://i.gyazo.com/dca35f58107bd009e4351113efbfa208.png)

保護のリング

[<img src=https://i.gyazo.com/3fbdff7e31f9672db34261bbc8e70802.png width=200>](https://i.gyazo.com/3fbdff7e31f9672db34261bbc8e70802.png)

- リング0 : すべての命令が実行できる
- リング3 : `hlt` 命令が実行できない

- CS レジスタ
  - セグメントレジスタ
  - [<img src=https://i.gyazo.com/4fec90a9eaa28c3c8cf2ab6bfb85904d.jpg width=200>](https://i.gyazo.com/4fec90a9eaa28c3c8cf2ab6bfb85904d.jpg)
  - RPL フィールドは CPL (Current Privilege Level) = CPU の現在の動作権限レベル

`osbook_day20b` の実行結果( `rpn` アプリの実行結果が表示されないので動いているのかが分かりづらい)

[<img src=https://i.gyazo.com/e80aaf46a77a3cd3f1429f774261ee90.png width=400>](https://i.gyazo.com/e80aaf46a77a3cd3f1429f774261ee90.png)
