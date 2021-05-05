[[home|snaka;-home]]

コンパイルされたバイナリに含まれているシンボルを見る

```
$ nm -C kernel/kerne.elf | grep printk
```

`osbook_day20a` の実行結果(OS側で定義している関数をアプリケーション側から直接呼び出してみる)

[<img src=https://i.gyazo.com/dca35f58107bd009e4351113efbfa208.png width=400>](https://i.gyazo.com/dca35f58107bd009e4351113efbfa208.png)

