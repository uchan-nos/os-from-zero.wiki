通常のnewは引数を取らずにヒープ領域にインスタンスを生成する。
配置newではnewが引数をとることができ、引数に指定したメモリ領域の上にインスタンスを生成できるようになる。

第4章（本文リスト4.10）で配置newを使用するためにnew演算子を定義している

```
void* operator new(size_t size, void* buf) {
  return buf;
}
```

なぜこのような簡単な定義だけで配置newが使用可能になるのか？という疑問に答えるためにC++の仕様書を読んだ。

[仕様書（C++11）](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3337.pdf)

5.3.4 New にnew演算子の記法が記載されている。

> new-expression:  
> ::<sub>opt</sub>new new-placement<sub>opt</sub> new-type-id new-initializer<sub>opt</sub>  
> ::<sub>opt</sub>new new-placement<sub>opt</sub>( type-id ) new-initializer<sub>opt</sub>

添字の<sub>opt</sub>はその左にある要素はあってもなくてもいいという意味である。
配置newはnewとは異なる演算子ではなく、あくまでnew演算子を記述する際の記述する際のパターンの一つだということがわかる。
