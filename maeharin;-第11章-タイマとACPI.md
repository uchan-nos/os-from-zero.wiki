## 11.2

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day11a...osbook_day11b)

- 1度に1系統の時間計測しかできない→複数のタイマを同時並行で動かしたい。短い時間でLocal APICタイマを周期動作させて、その回数を数えて時間計測する
- Local APICタイマを周期モードで実行させ、時間が来るたびに割り込みを発行させる

## 11.3

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day11b...osbook_day11c)

- Local APICタイマを短い周期で動作させる

```diff
-  initial_count = kCountMax; // 0xffffffffu
+  initial_count = 0x1000000u;
```