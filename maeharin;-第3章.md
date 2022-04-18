## 輪読会資料

https://docs.google.com/presentation/d/1-e6PZot13EfjeBECQUuUzoimdlQSBK4Z9Tggvds8r_k

## ブートローダからカーネルを呼び出す部分

### 関数呼び出しの規約

System V AMD64 ABIでは、64ビットまでの整数やポインタを引数にする場合、先頭からRDI、RSI、RDX、RCX、R8、R9の順でレジスタを割り当てる

https://refspecs.linuxbase.org/  
System V Application Binary Interface x86-64 Architecture Processor Supplement Draft Version  
のv0.99 


![Screenshot from 2022-04-18 13-58-24](https://user-images.githubusercontent.com/1523308/163756956-80dde6f3-3cad-4c34-83e9-2b33bd69467b.png)

### 関数呼び出し時、引数をレジスタで渡してる様子を確認する


レジスタで渡してるかどうかは、呼び出し型と呼び出される側のバイナリを逆アセンブルすれば確認できる  
デバッグ情報つきでコンパイルして、objdumpのオプションに-Sをつけると、C言語のソースコードと機械語命令を対応づけて表示できる

#### 呼び出す側（ブートローダ側）

edk2でデバッグ情報つけてビルドする方法は3つある 

- Situation A: Setup by overriding file "target.txt"
- Situation B: Use a parameter -b BUILDTARGET when executing building command
- Situation C: Setup in the DSC file of a platform

https://edk2-docs.gitbook.io/edk-ii-build-specification/12_build_changes_and_customizations/121_building_for_debug

教科書どおりにやっていれば、target.txtでDEBUGが指定されてるので、buildコマンド叩けばDEBUG情報つけたものが出力されている。
ちなみにデバッグ情報付きのファイルはLoader.elfとは別にLoader.debugというファイルで出力される模様

```
$ cd ~/edk2
$ objdump -S -d -M intel Build/MikanLoaderX64/DEBUG_CLANG38/X64/Loader.debug | grep -A 10 -B 3 entry_point

  // #@@range_begin(call_kernel)
  typedef void EntryPointType(UINT64, UINT64);
  EntryPointType* entry_point = (EntryPointType*)entry_addr;
  entry_point(gop->Mode->FrameBufferBase, gop->Mode->FrameBufferSize);
     69d:	48 8b 4d b8          	mov    rcx,QWORD PTR [rbp-0x48]
     6a1:	48 8b 49 18          	mov    rcx,QWORD PTR [rcx+0x18]
     6a5:	48 8b 79 18          	mov    rdi,QWORD PTR [rcx+0x18]
     6a9:	48 8b 71 20          	mov    rsi,QWORD PTR [rcx+0x20]
     6ad:	ff 50 18             	call   QWORD PTR [rax+0x18]
  // #@@range_end(call_kernel)

  Print(L"All done\n");
     6b0:	48 83 ec 20          	sub    rsp,0x20
     6b4:	48 8d 0d 81 17 00 00 	lea    rcx,[rip+0x1781]        # 1e3c <.L.str.34>
```

確かに、callする直前にrdiとrsiに値をセットしていることが分かる

#### 呼び出される側（カーネル側）


kernel.elf（clang++の-gオプションでデバッグ情報つける）

```
$ cd ~/workspace/mikanos/kernel/
$ source ~/osbook/devenv/buildenv.sh
$ clang++ $CPPFLAGS  -O2   -Wall   -g   --target=x86_64-elf   -ffreestanding   -mno-red-zone   -fno-exceptions   -fno-rtti   -std=c++17   -c   main.cpp
$ ld.lld   --entry KernelMain   -z norelro   --image-base 0x100000   --static   -o kernel.elf   main.o
```

```
objdump -S -d -M intel kernel.elf
```

```
セクション .text の逆アセンブル:

0000000000101000 <KernelMain>:
#include <cstdint>

extern "C" void KernelMain(uint64_t frame_buffer_base,
                           uint64_t frame_buffer_size) {
  101000:	55                   	push   rbp
  101001:	48 89 e5             	mov    rbp,rsp
  uint8_t* frame_buffer = reinterpret_cast<uint8_t*>(frame_buffer_base);
  for (uint64_t i = 0; i < frame_buffer_size; ++i) {
  101004:	48 85 f6             	test   rsi,rsi
  101007:	0f 84 73 01 00 00    	je     101180 <KernelMain+0x180>
```

うーん、、最適化オプションを-O2にするとよくわからない。。

最適化オプションを-O0にしｈて逆アセンブルしてみる

```
$ clang++ $CPPFLAGS  -O0   -Wall   -g   --target=x86_64-elf   -ffreestanding   -mno-red-zone   -fno-exceptions   -fno-rtti   -std=c++17   -c   main.cpp
$ ld.lld   --entry KernelMain   -z norelro   --image-base 0x100000   --static   -o kernel.elf   main.o
```

```
objdump -S -d -M intel kernel.elf
```

```
セクション .text の逆アセンブル:

0000000000101000 <KernelMain>:
#include <cstdint>

extern "C" void KernelMain(uint64_t frame_buffer_base,
                           uint64_t frame_buffer_size) {
  101000:	55                   	push   rbp
  101001:	48 89 e5             	mov    rbp,rsp
  101004:	48 83 ec 20          	sub    rsp,0x20
  101008:	48 89 7d f8          	mov    QWORD PTR [rbp-0x8],rdi
  10100c:	48 89 75 f0          	mov    QWORD PTR [rbp-0x10],rsi
  uint8_t* frame_buffer = reinterpret_cast<uint8_t*>(frame_buffer_base);
  101010:	48 8b 75 f8          	mov    rsi,QWORD PTR [rbp-0x8]
  101014:	48 89 75 e8          	mov    QWORD PTR [rbp-0x18],rsi

```

確かにrdi, rsiから値を取り出していることがわかる