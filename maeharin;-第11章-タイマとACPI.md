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


## 11.4

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day11c...osbook_day11d)

## 11.5

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day11d...osbook_day11e)

- これまで使ってきたLocal APICタイマは1カウントが何秒かわからない→動作周波数がわかっているタイマを使ってLocal APICタイマの周期を測定する
- 動作周波数がわかっているタイマ: ACPI PMタイマ
- ACPI PMタイマは3.579545MHz
- ACPI PMタイマが1秒進むのを待って、其の前後でLocal APICタイマのカウンタを読む→実世界での1秒とLocal APICタイマの周期の対応関係が分かる（多少誤差は出る）・・12.2章
