## 疑問点

### P120 ビット演算

```cpp
if ((kFontA[dy] << dx) & 0x80u) {
```

kFontA[dy]が仮に 0b11000001 = 0xc1の場合

表5.1が8bitではなく16bitで表示されているのはなぜ？


### p125

objcopyコマンドの結果出力される hankaku.oのファイル形式はelf?（要確認）


### p132

```cpp
char console_buf[sizeof(Console)];
```

char型の配列にするのはなぜ？uint8_tの配列でもよくない？

charは1バイトであることが保証されている？（要確認）