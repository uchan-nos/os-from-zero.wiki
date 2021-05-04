[[home|snaka;-home]]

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

