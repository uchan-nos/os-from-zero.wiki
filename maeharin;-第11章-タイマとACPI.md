## 11.2

[差分](https://github.com/uchan-nos/mikanos/compare/osbook_day11a...osbook_day11b)

- Local APIタイマは1つのCPUコアに1つしか搭載されていない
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
- ACPI PMタイマは3.579545MHz（= 1秒間に3,579,545回カウント）
- ACPI PMタイマが1秒進むのを待って、其の前後でLocal APICタイマのカウンタを読む→実世界での1秒とLocal APICタイマの周期の対応関係が分かる（多少誤差は出る）・・12.2章

最終的にやってることは12.2章にあるので、そのコードをみる

osbook_day12b

```cpp
void InitializeLAPICTimer(std::deque<Message>& msg_queue) {
  timer_manager = new TimerManager{msg_queue};

  //
  //
  // 

  divide_config = 0b1011; // divide 1:1
  lvt_timer = 0b001 << 16; // masked, one-shot

  // initial_countを0xffffffffuに
  StartLAPICTimer();

  // 100ミリ秒wait
  acpi::WaitMilliseconds(100);

  // 現実世界の100ミリ秒間にLocal APICタイマーが何回カウントされたか
  // kCountMax - current_count
  const auto elapsed = LAPICTimerElapsed();

  // initial_count = 0
  StopLAPICTimer();

  // 現実世界の1秒間（= 100ミリ秒 x 10）にLocal APICタイマーが何回カウントされたか = 周波数
  lapic_timer_freq = static_cast<unsigned long>(elapsed) * 10;


  //
  //
  // 

  divide_config = 0b1011; // divide 1:1
  lvt_timer = (0b010 << 16) | InterruptVector::kLAPICTimer; // not-masked, periodic

  // kTimerFreqは1秒間にTick()が呼ばれる回数。100（定数）
  // 100] 1秒間に100回tick_がインクリメントされる。つまり10ミリ秒毎にtick_がインクリメントされる
  // 現実世界の1秒間にLocal APICタイマーが何回カウントされたか / 100 = 約10ミリ秒毎に割り込みが発生するようにする
  initial_count = lapic_timer_freq / kTimerFreq;
}

```

```cpp
void WaitMilliseconds(unsigned long msec) {
  const bool pm_timer_32 = (fadt->flags >> 8) & 1;
  const uint32_t start = IoIn32(fadt->pm_tmr_blk);
  uint32_t end = start + kPMTimerFreq * msec / 1000;
  if (!pm_timer_32) {
    end &= 0x00ffffffu;
  }

  if (end < start) { // overflow
    while (IoIn32(fadt->pm_tmr_blk) >= start);
  }
  while (IoIn32(fadt->pm_tmr_blk) < end);
}
```

やってることをざっくり表すと

- ACPI PMタイマは1秒に3,579,545回カウント
- ACPI PMタイマを使って、1秒にLocal APICタイマは何回カウントされるかを計算する・・(1)
- (1) / 100すれば、10ミリ秒にLocal APICタイマは何回カウントされるかが分かる・・（2）
- (2)をinitial_countにセットすると、割り込みが10ミリ秒毎に発生するようになる
