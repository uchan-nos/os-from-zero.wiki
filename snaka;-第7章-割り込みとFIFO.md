[[home|snaka;-home]]

割り込みの終了は､`0xfee000b0` 番地(End of Interrupt レジスタと呼ばれる)に何かしら値を書き込むとCPUに伝えられる

```cpp
  volatile auto end_of_interrupt = reinterpret_cast<uint32_t*>(0xfee000b0);
  *end_of_interrupt = 0;
```

コンパイラの最適化の影響を避けるため `volatile` が必要｡

- IDT
  - Interrupt Descriptor Table (割り込み記述子テーブル)
  - 割り込み要因番号と割り込みハンドラを対応付けるためのテーブル

<img src=https://i.gyazo.com/4a20b6fa3d99bb73793be79d983b8be7.png width=500>

- ビットフィールド
  - ビット単位に名前をつけられる
  - 型にあまり意味はなく､設定されているビット幅以上の符号なし整数を指定する

<img src=https://i.gyazo.com/81df2d93c1c96047cf473aab6a0f75eb.png>