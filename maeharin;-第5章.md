## 疑問点

### P120 ビット演算

```cpp
if ((kFontA[dy] << dx) & 0x80u) {
```

kFontA[dy]が仮に 0b11000001 = 0xc1の場合

表5.1が8bitではなく16bitで表示されているのはなぜ？