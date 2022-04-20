### 知りたいこと
通常のnewは引数を取らずにヒープ領域にインスタンスを生成する。  
配置newではnewが引数をとることができ、引数に指定したメモリ領域の上にインスタンスを生成できるようになる。

例：本文リスト4.8より抜粋

```
pixel_writer = new(pixel_writer_buf) RGBResv8BitPerColorPixelWriter{frame_buffer_config};
```

この記述を可能にするために、第4章（本文リスト4.10）でnew演算子を定義している

```
void* operator new(size_t size, void* buf) {
  return buf;
}
```

なぜこのような簡単な定義だけで配置newが使用可能になるのか？ということが分からないので、C++の仕様書を読んでみる。　　
　　
### 仕様書に書いてあったこと

[仕様書（C++11）](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3337.pdf)

**2.13 Operators and punctuators**  

newは演算子/区切り記号の1つとして定義されている。

**5.3.4 New**  

new式（new-expression）の記法が記載されている。

> new-expression:  
> ::<sub>opt</sub>new new-placement<sub>opt</sub> new-type-id new-initializer<sub>opt</sub>  
> ::<sub>opt</sub>new new-placement<sub>opt</sub>( type-id ) new-initializer<sub>opt</sub>

添字の<sub>opt</sub>はその左にある要素はあってもなくてもいいという意味である。  
配置newはnewとは異なる演算子ではなく、あくまでnew演算子のパターンの一つだということか。

> If the entity is a non-array object, the new-expression returns a pointer to the object created.  
> If it is an array, the new-expression returns a pointer to the initial element of the array.

new式は生成したオブジェクトのポインターを返すと記載がある。

> A new-expression passes the amount of space requested to the allocation function as the first argument of
> type std::size_t.

new式は、要求された領域の大きさを割り当て関数（allocation function）の第一引数として渡すという記載がある。  
ここでいう割り当て関数が本文リスト4.10のnew演算子の定義だとすると、演算子の定義では`size_t size, void* buf`という2つの引数を要求しているが  
実際に配置newを実行してインスタンスを生成するときは`pixel_writer_buf`という2つ目の引数のみを渡して呼び出していることの説明がつく。

**13.5 Overloaded operators**  

> A function declaration having one of the following operator-function-ids as its name declares an operator function.  

多重定義ができる演算子リストの中にnewが含まれている。

> The allocation and deallocation functions, operator new, operator new[],   
> operator delete and operator delete[], are described completely in 3.7.4.  

newやdeleteに関しては別の節を見よ、という誘導があったのでそちらを見てみる。

**3.7.4 Dynamic storage duration**  

> Objects can be created dynamically during program execution (1.9),   
> using new-expressions (5.3.4), and destroyed using delete-expressions (5.3.5).  
> A C++ implementation provides access to, and management of, dynamic storage via  
> the global allocation functions operator new and operator new[] and the global  
> deallocation functions operator delete and operator delete[].
> The library provides default definitions for the global allocation and deallocation functions.  
> Some global allocation and deallocation functions are replaceable (18.6.1).

C++ではnewやdeleteによる動的なオブジェクト生成がグローバルなallocation/deallocation functionを通して可能になっているという記載がある。そしてそれらは置き換え可能である。

**3.7.4.1 Allocation functions**  

> The return type shall be void*. The first parameter shall have type std::size_t (18.2).  
> The first parameter shall not have an associated default argument (8.3.6). 

戻り値の型が`void*`であること、1つ目の仮引数(parameter)が`std::size_t`であること、1つ目の引数はデフォルトの値を持つべきではないことが書かれている。

### 通常のnewの実装も見てみる（未解決）

配置newではないnew（引数を取らない、ヒープ領域にインスタンスを生成するnew）はどのように定義されているのか。
配置newとは違って呼び出し側からどこにインスタンスを生成するかの指定を行わないため、allocation functionの中でmallocのようなメモリ管理関数を呼び出してヒープ領域の中から使える領域を探し出していると予想。
手元にあるC++ライブラリのファイルはコンパイルされているので、代わりにOSSとして公開されているC++ライブラリを見てみる。

[Microsoft's C++ Standard Library](https://github.com/microsoft/STL)  
grepしたが、各クラスの中に定義されたoperator newしか見つからなかった。  
グローバル領域のnewはどこにあるんだろうか・・・

### まとめ  

C++の仕様書を始めて読んだ。  
なかなか大変だったが、確かに仕様書を満たすためにはリスト4.10のような定義になりそうだということが理解できた。
