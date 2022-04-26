## 疑問点

```cpp
if ((kFontA[dy] << dx) & 0x80u) {
```

### p120

`& 0x80u` の結果がなんでtrue/falseになるの？

c++では演算結果が0ならfalse。「それ以外なら」trueになるから。  

`& 0x80u` つまり、`& 0b10000000` よって、

- 左辺の8桁目が0 => 0000 0000 (0x00) => false
- 左辺の8桁目が1 => 1000 0000 (0x80) => true

となる。

例：kFontA[dy]が0xc1（0b11000001）の時

|-|-|-|-|-|-|-|-|-|-|
|-|-|-|-|-|-|-|-|-|-|
|左辺|0xc1 << 0|1|1|0|0|0|0|0|1|
|右辺|0x80u|1|0|0|0|0|0|0|0|

=> 1000 0000 => true

|-|-|-|-|-|-|-|-|-|-|
|-|-|-|-|-|-|-|-|-|-|
|左辺|0xc1 << 1|1|0|0|0|0|0|1|0|
|右辺|0x80u|1|0|0|0|0|0|0|0|

=> 1000 0000 => true

|-|-|-|-|-|-|-|-|-|-|
|-|-|-|-|-|-|-|-|-|-|
|左辺|0xc1 << 2|0|0|0|0|0|1|0|0|
|右辺|0x80u|1|0|0|0|0|0|0|0|

=> 0000 0000 => false

### p120

表5.1が8bitではなく16bitで表示されているのはなぜ？  

kFontAは uint8_tの配列なので、要素1つあたり8bitのはず。であれば  kFont[dy] << dxの結果も8bitのはずなのに、なんで16bit分表に書かれている？

サンプル

```cpp
#include <cstdint>

int main() {
  uint8_t a = 16;
  int b = 2;
  if (a << b) {
    // do notion
  }
}
```

```
clang++ -O0 -g main.cpp
objdump -S -M intel -d a.out
```

```
0000000000401110 <main>:
#include <cstdint>

int main() {
  401110:       55                      push   rbp
  401111:       48 89 e5                mov    rbp,rsp
  401114:       c7 45 fc 00 00 00 00    mov    DWORD PTR [rbp-0x4],0x0
  uint8_t a = 16;
  40111b:       c6 45 fb 10             mov    BYTE PTR [rbp-0x5],0x10
  int b = 2;
  40111f:       c7 45 f4 02 00 00 00    mov    DWORD PTR [rbp-0xc],0x2
  if (a << b) {
  401126:       0f b6 45 fb             movzx  eax,BYTE PTR [rbp-0x5]
  40112a:       8b 4d f4                mov    ecx,DWORD PTR [rbp-0xc]
  40112d:       d3 e0                   shl    eax,cl
  40112f:       83 f8 00                cmp    eax,0x0
  401132:       0f 84 05 00 00 00       je     40113d <main+0x2d>
    // do notion
  }
  401138:       e9 00 00 00 00          jmp    40113d <main+0x2d>
}
  40113d:       8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]
  401140:       5d                      pop    rbp
  401141:       c3                      ret    
  401142:       66 2e 0f 1f 84 00 00    nop    WORD PTR cs:[rax+rax*1+0x0]
  401149:       00 00 00 
  40114c:       0f 1f 40 00             nop    DWORD PTR [rax+0x0]

```

### p125

hankaku.binはどういうファイル？

```
# 1ビットずつ、1行1バイト（8bit）で表示
$ xxd -c 1 -b hankaku.bin
```

asciiコードで0は48。16x48=768=0x300 あたりを見てみる。たしかに0っぽいフォントになりそう

![Screenshot from 2022-04-25 23-29-50](https://user-images.githubusercontent.com/1523308/165110394-4e443924-0002-4f26-a403-06ad9af42bba.png)

### p125

objcopyコマンドの結果出力される hankaku.oとは？

```
$ objcopy -I binary -O elf64-x86-64 -B i386:x86-64 hankaku.bin hankaku.o
```

※オプションの意味は？

|option|意味|
|---|---|
|-I bfdname --input-target=bfdname|Consider the source file’s object format to be bfdname, rather than attempting to deduce it. See Target Selection, for more information.|
|-O bfdname --output-target=bfdname|Write the output file using the object format bfdname. See Target Selection, for more information.|
|-B bfdarch --binary-architecture=bfdarch|Useful when transforming a architecture-less input file into an object file. In this case the output architecture can be set to bfdarch. This option will be ignored if the input file has a known bfdarch. You can access this binary data inside a program by referencing the special symbols that are created by the conversion process. These symbols are called _binary_objfile_start, _binary_objfile_end and _binary_objfile_size. e.g. you can transform a picture file into an object file and then access it in your code using these symbols.|

以下のコマンドで List object formats & architectures supported できるみたいだが、それぞれがどういう意味なのか解読できない。。


```
objcopy --info
```

```
BFD ヘッダファイルバージョン (GNU Binutils for Ubuntu) 2.34
elf64-x86-64
 (header リトルエンディアン, data リトルエンディアン)
  i386
elf32-i386
 (header リトルエンディアン, data リトルエンディアン)
  i386
```

elf形式

```
$ readelf -a hankaku.o
```

```
Symbol table '.symtab' contains 5 entries:
   番号:      値         サイズ タイプ  Bind   Vis      索引名
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000000000000     0 SECTION LOCAL  DEFAULT    1 
     2: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT    1 _binary_hankaku_bin_start
     3: 0000000000001000     0 NOTYPE  GLOBAL DEFAULT    1 _binary_hankaku_bin_end
     4: 0000000000001000     0 NOTYPE  GLOBAL DEFAULT  ABS _binary_hankaku_bin_size
```


### p125

ここの処理の理解をクリアにしたい

```cpp
extern const uint8_t _binary_hankaku_bin_start;
extern const uint8_t _binary_hankaku_bin_end;
extern const uint8_t _binary_hankaku_bin_size;

const uint8_t* GetFont(char c) {
  auto index = 16 * static_cast<unsigned int>(c);
  if (index >= reinterpret_cast<uintptr_t>(&_binary_hankaku_bin_size)) {
    return nullptr;
  }
  return &_binary_hankaku_bin_start + index;
}
```

- なんでuint8_t？
- indexは0, 16, 32, 48, 64...と進んでいく
- サイズを取得するのに、なんで `_binary_hankaku_bin_size` ではなく `&_binary_hankaku_bin_size`? うーん、objcopyの仕様？_start, _endはアドレスを取得したいので&使うのは分かるのだが、size（値）を取得したいのになんで&を使うんだ？
- objcopyのmanを見ても詳細は書かれてない
- 参考になりそう？うーん、どうしてアドレスで取得するのかは分からない。objcopyの仕様ぽい
  - https://www.ujiya.net/linux/0107
- `_binary_hankaku_bin_size`とかは「シンボル」。「シンボル」はアドレスで取得する？
- `&_binary_hankaku_bin_start` は_binary_hankaku_bin_start変数のアドレス
- _binary_hankaku_bin_start変数は8bit(1byte)なので、そのアドレスである`&_binary_hankaku_bin_start`に整数を足すと、整数1 = 1byteとして増えていく。そして、indexは0, 16, 32..と進んでいくので、`&_binary_hankaku_bin_start + index` は、&_binary_hankaku_bin_startが仮に `0x101000` だとすると、 `0x101000`, `0x101010`, `0x101020` のように16byteごと増えていく。ちなみに、 `_binary_hankaku_bin_start + index`とすると当然おかしくなってしまう。
- _binary_hankaku_bin_startが実際に何を指しているのかよくわからない。`&`をつけると先頭アドレスを取得できる？


こういうイメージ?

![スクリーンショット 2022-04-25 20 40 51](https://user-images.githubusercontent.com/1523308/165082031-ee54d57e-b98d-4aaf-9147-8cdce9ff4a47.png)



### p132

```cpp
char console_buf[sizeof(Console)];
```

char型の配列にするのはなぜ？uint8_tの配列でもよくない？

charは1バイトであることが保証されている？（要確認）