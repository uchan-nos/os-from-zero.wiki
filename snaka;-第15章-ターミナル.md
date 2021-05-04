[[home|snaka;-home]]

`osbook_day15c` の実行結果(ターミナルっぽいものが表示されるようになった)

[<img src=https://i.gyazo.com/bdb096b43c62fd9500872be0de9a96eb.png width=400>](https://i.gyazo.com/bdb096b43c62fd9500872be0de9a96eb.png)

なぜか TaskB のウインドウが一瞬表示されたあと消えてしまうようになった｡
なにかバグがあるのか???



## 疑問

terminal.cpp を読んだときの疑問

```cpp
while(true) {
  __asm__("cli");    // 割り込みを禁止
  auto msg = task.ReceiveMessage();
  if (!msg) {
    task.Sleep();
    __asm__("sti");  // 割り込みを許可
    continue;
  }

  // 略

}
```


のようなコードがあり、`if` の条件に合致しない場合に割り込み禁止のままになってしまわないのはなぜか?

