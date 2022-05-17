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


レジスタで渡してるかどうかは、呼び出し側と呼び出される側のバイナリを逆アセンブルすれば確認できる  
デバッグ情報つきでコンパイルして、objdumpのオプションに-Sをつけると、C言語のソースコードと機械語命令を対応づけて表示できる

#### 呼び出す側（ブートローダ側）

edk2でデバッグ情報つけてビルドする方法は3つある 

- Situation A: Setup by overriding file "target.txt"
- Situation B: Use a parameter -b BUILDTARGET when executing building command
- Situation C: Setup in the DSC file of a platform

https://edk2-docs.gitbook.io/edk-ii-build-specification/12_build_changes_and_customizations/121_building_for_debug

教科書どおりにやっていれば、~/edk2/Conf/target.txtでDEBUGが指定されてるので、buildコマンド叩けばDEBUG情報つけたものが出力されている。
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


kernel.elf（clang++の-gオプションでデバッグ情報つけてる。最適化オプションはまず教科書と同じように-O2で）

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
    frame_buffer[i] = i % 256;
  10100d:	48 83 fe 10          	cmp    rsi,0x10
  101011:	73 07                	jae    10101a <KernelMain+0x1a>
  101013:	31 c0                	xor    eax,eax
  101015:	e9 56 01 00 00       	jmp    101170 <KernelMain+0x170>
  10101a:	48 89 f0             	mov    rax,rsi
  10101d:	48 83 e0 f0          	and    rax,0xfffffffffffffff0
  101021:	48 8d 50 f0          	lea    rdx,[rax-0x10]
  101025:	48 89 d1             	mov    rcx,rdx
  101028:	48 c1 e9 04          	shr    rcx,0x4
  10102c:	48 83 c1 01          	add    rcx,0x1
  101030:	41 89 c8             	mov    r8d,ecx
  101033:	41 83 e0 07          	and    r8d,0x7
  101037:	48 83 fa 70          	cmp    rdx,0x70
  10103b:	73 18                	jae    101055 <KernelMain+0x55>
  10103d:	66 0f 6f 15 3b f1 ff 	movdqa xmm2,XMMWORD PTR [rip+0xfffffffffffff13b]        # 100180 <KernelMain-0xe80>
  101044:	ff 
  101045:	31 d2                	xor    edx,edx
  for (uint64_t i = 0; i < frame_buffer_size; ++i) {
  101047:	4d 85 c0             	test   r8,r8
  10104a:	0f 85 ec 00 00 00    	jne    10113c <KernelMain+0x13c>
  101050:	e9 0d 01 00 00       	jmp    101162 <KernelMain+0x162>
  101055:	ba 01 00 00 00       	mov    edx,0x1
    frame_buffer[i] = i % 256;
  10105a:	48 29 ca             	sub    rdx,rcx
  10105d:	49 8d 0c 10          	lea    rcx,[r8+rdx*1]
  101061:	48 83 c1 ff          	add    rcx,0xffffffffffffffff
  101065:	66 0f 6f 15 13 f1 ff 	movdqa xmm2,XMMWORD PTR [rip+0xfffffffffffff113]        # 100180 <KernelMain-0xe80>
  10106c:	ff 
  10106d:	31 d2                	xor    edx,edx
  10106f:	66 44 0f 6f 05 18 f1 	movdqa xmm8,XMMWORD PTR [rip+0xfffffffffffff118]        # 100190 <KernelMain-0xe70>
  101076:	ff ff 
  101078:	66 44 0f 6f 0d cf f0 	movdqa xmm9,XMMWORD PTR [rip+0xfffffffffffff0cf]        # 100150 <KernelMain-0xeb0>
  10107f:	ff ff 
  101081:	66 0f 6f 1d 97 f0 ff 	movdqa xmm3,XMMWORD PTR [rip+0xfffffffffffff097]        # 100120 <KernelMain-0xee0>
  101088:	ff 
  101089:	66 0f 6f 25 9f f0 ff 	movdqa xmm4,XMMWORD PTR [rip+0xfffffffffffff09f]        # 100130 <KernelMain-0xed0>
  101090:	ff 
  101091:	66 0f 6f 2d 07 f1 ff 	movdqa xmm5,XMMWORD PTR [rip+0xfffffffffffff107]        # 1001a0 <KernelMain-0xe60>
  101098:	ff 
  101099:	66 0f 6f 35 9f f0 ff 	movdqa xmm6,XMMWORD PTR [rip+0xfffffffffffff09f]        # 100140 <KernelMain-0xec0>
  1010a0:	ff 
  1010a1:	66 0f 6f 3d c7 f0 ff 	movdqa xmm7,XMMWORD PTR [rip+0xfffffffffffff0c7]        # 100170 <KernelMain-0xe90>
  1010a8:	ff 
  1010a9:	66 0f 6f 0d af f0 ff 	movdqa xmm1,XMMWORD PTR [rip+0xfffffffffffff0af]        # 100160 <KernelMain-0xea0>
  1010b0:	ff 
  1010b1:	66 2e 0f 1f 84 00 00 	nop    WORD PTR cs:[rax+rax*1+0x0]
  1010b8:	00 00 00 
  1010bb:	0f 1f 44 00 00       	nop    DWORD PTR [rax+rax*1+0x0]
  1010c0:	f3 0f 7f 14 17       	movdqu XMMWORD PTR [rdi+rdx*1],xmm2
  1010c5:	66 0f 6f c2          	movdqa xmm0,xmm2
  1010c9:	66 41 0f fc c0       	paddb  xmm0,xmm8
  1010ce:	f3 0f 7f 44 17 10    	movdqu XMMWORD PTR [rdi+rdx*1+0x10],xmm0
  1010d4:	66 0f 6f c2          	movdqa xmm0,xmm2
  1010d8:	66 41 0f fc c1       	paddb  xmm0,xmm9
  1010dd:	f3 0f 7f 44 17 20    	movdqu XMMWORD PTR [rdi+rdx*1+0x20],xmm0
  1010e3:	66 0f 6f c2          	movdqa xmm0,xmm2
  1010e7:	66 0f fc c3          	paddb  xmm0,xmm3
  1010eb:	f3 0f 7f 44 17 30    	movdqu XMMWORD PTR [rdi+rdx*1+0x30],xmm0
  1010f1:	66 0f 6f c2          	movdqa xmm0,xmm2
  1010f5:	66 0f fc c4          	paddb  xmm0,xmm4
  1010f9:	f3 0f 7f 44 17 40    	movdqu XMMWORD PTR [rdi+rdx*1+0x40],xmm0
  1010ff:	66 0f 6f c2          	movdqa xmm0,xmm2
  101103:	66 0f fc c5          	paddb  xmm0,xmm5
  101107:	f3 0f 7f 44 17 50    	movdqu XMMWORD PTR [rdi+rdx*1+0x50],xmm0
  10110d:	66 0f 6f c2          	movdqa xmm0,xmm2
  101111:	66 0f fc c6          	paddb  xmm0,xmm6
  101115:	f3 0f 7f 44 17 60    	movdqu XMMWORD PTR [rdi+rdx*1+0x60],xmm0
  10111b:	66 0f 6f c2          	movdqa xmm0,xmm2
  10111f:	66 0f fc c7          	paddb  xmm0,xmm7
  101123:	f3 0f 7f 44 17 70    	movdqu XMMWORD PTR [rdi+rdx*1+0x70],xmm0
  for (uint64_t i = 0; i < frame_buffer_size; ++i) {

```

うーん、、最適化オプション-O2だとよくわからないなぁ。rdi, rsiを使っていることは確かだが、それが引数として使われているのかよくわからない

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


## コラム 3.1 レッドゾーン

- レッドゾーンはスタックポインタを少し超えたスタック領域のこと
- System V AMD64 ABIではRSPの手前128バイトの領域がレッドゾーンと規定されている
- この領域は実行中の関数により予約されていて、割り込みハンドラが勝手に変更してはならない、と決められている
- すなわち、他の関数を呼び出さない関数（leaf function）はRSPの値を調整することなくレッドゾーンを使って良い。通常、スタックを一時領域としｈて使うにはRSPから使いたい大きさだけ数値を引くが、欲しい領域の大きさが128バイト以下であればRSPの値を調整せずにレッドゾーンを利用できる

例

g.cpp

```cpp
int g(int index) {
  int a[16] = {1, 1};
  for (int i = 2; i < 16; ++i) {
    a[i] = a[i - 2] + a[i - 1];
  }
  return a[index];
}


int main() {
  g(10);
}
```

```
# -mno-red-zoneつけない場合

$ clang++ -O1 -mno-sse -c -g g.cpp
$ objdump -S -d -M intel g.o

===

0000000000000000 <_Z1gi>:

int g(int index) {
  int a[16] = {1, 1};
   0:	48 c7 44 24 f0 00 00 	mov    QWORD PTR [rsp-0x10],0x0
   7:	00 00 
   9:	48 c7 44 24 e8 00 00 	mov    QWORD PTR [rsp-0x18],0x0
  10:	00 00 
  12:	48 c7 44 24 e0 00 00 	mov    QWORD PTR [rsp-0x20],0x0
  19:	00 00 
  1b:	48 c7 44 24 d8 00 00 	mov    QWORD PTR [rsp-0x28],0x0
  22:	00 00 
  24:	48 c7 44 24 d0 00 00 	mov    QWORD PTR [rsp-0x30],0x0
  2b:	00 00 
  2d:	48 c7 44 24 c8 00 00 	mov    QWORD PTR [rsp-0x38],0x0
  34:	00 00 
  36:	48 c7 44 24 c0 00 00 	mov    QWORD PTR [rsp-0x40],0x0
  3d:	00 00 
  3f:	48 b8 01 00 00 00 01 	movabs rax,0x100000001
  46:	00 00 00 
  49:	48 89 44 24 b8       	mov    QWORD PTR [rsp-0x48],rax
  4e:	b8 01 00 00 00       	mov    eax,0x1
  53:	b9 02 00 00 00       	mov    ecx,0x2
  58:	0f 1f 84 00 00 00 00 	nop    DWORD PTR [rax+rax*1+0x0]
  5f:	00 
  for (int i = 2; i < 16; ++i) {
    a[i] = a[i - 2] + a[i - 1];
  60:	03 44 8c b0          	add    eax,DWORD PTR [rsp+rcx*4-0x50]
  64:	89 44 8c b8          	mov    DWORD PTR [rsp+rcx*4-0x48],eax
  for (int i = 2; i < 16; ++i) {
  68:	48 83 c1 01          	add    rcx,0x1
  6c:	48 83 f9 10          	cmp    rcx,0x10
  70:	75 ee                	jne    60 <_Z1gi+0x60>
  }
  return a[index];
  72:	48 63 c7             	movsxd rax,edi
  75:	8b 44 84 b8          	mov    eax,DWORD PTR [rsp+rax*4-0x48]
  79:	c3                   	ret    
  7a:	66 0f 1f 44 00 00    	nop    WORD PTR [rax+rax*1+0x0]
```

```
# -mno-red-zoneつける
$ clang++ -O1 -mno-sse -mno-red-zone -c -g g.cpp
$ objdump -S -d -M intel g.o

0000000000000000 <_Z1gi>:

int g(int index) {
   0:	48 83 ec 48          	sub    rsp,0x48
  int a[16] = {1, 1};
   4:	48 c7 44 24 38 00 00 	mov    QWORD PTR [rsp+0x38],0x0
   b:	00 00 
   d:	48 c7 44 24 30 00 00 	mov    QWORD PTR [rsp+0x30],0x0
  14:	00 00 
  16:	48 c7 44 24 28 00 00 	mov    QWORD PTR [rsp+0x28],0x0
  1d:	00 00 
  1f:	48 c7 44 24 20 00 00 	mov    QWORD PTR [rsp+0x20],0x0
  26:	00 00 
  28:	48 c7 44 24 18 00 00 	mov    QWORD PTR [rsp+0x18],0x0
  2f:	00 00 
  31:	48 c7 44 24 10 00 00 	mov    QWORD PTR [rsp+0x10],0x0
  38:	00 00 
  3a:	48 c7 44 24 08 00 00 	mov    QWORD PTR [rsp+0x8],0x0
  41:	00 00 
  43:	48 b8 01 00 00 00 01 	movabs rax,0x100000001
  4a:	00 00 00 
  4d:	48 89 04 24          	mov    QWORD PTR [rsp],rax
  51:	b8 01 00 00 00       	mov    eax,0x1
  56:	b9 02 00 00 00       	mov    ecx,0x2
  5b:	0f 1f 44 00 00       	nop    DWORD PTR [rax+rax*1+0x0]
  for (int i = 2; i < 16; ++i) {
    a[i] = a[i - 2] + a[i - 1];
  60:	03 44 8c f8          	add    eax,DWORD PTR [rsp+rcx*4-0x8]
  64:	89 04 8c             	mov    DWORD PTR [rsp+rcx*4],eax
  for (int i = 2; i < 16; ++i) {
  67:	48 83 c1 01          	add    rcx,0x1
  6b:	48 83 f9 10          	cmp    rcx,0x10
  6f:	75 ef                	jne    60 <_Z1gi+0x60>
  }
  return a[index];
  71:	48 63 c7             	movsxd rax,edi
  74:	8b 04 84             	mov    eax,DWORD PTR [rsp+rax*4]
  77:	48 83 c4 48          	add    rsp,0x48
  7b:	c3                   	ret    
  7c:	0f 1f 40 00          	nop    DWORD PTR [rax+0x0]

```

## 3.7 ポインタ入門（2）：ポインタとアセンブリ言語


例


foo.cpp

```cpp
void foo() {
  int aa = 1;
  int bb = 2;
  int cc = 3;
}

int main() {
  int a = 1;
  int b = 2;
  foo();
} 
```

```
$ clang++ -g -mno-red-zone foo.cpp
$ objdump -S -d -M intel a.out 
```

```
0000000000401110 <_Z3foov>:
void foo() {
  401110:	55                   	push   rbp
  401111:	48 89 e5             	mov    rbp,rsp
  401114:	48 83 ec 0c          	sub    rsp,0xc
  int aa = 1;
  401118:	c7 45 fc 01 00 00 00 	mov    DWORD PTR [rbp-0x4],0x1
  int bb = 2;
  40111f:	c7 45 f8 02 00 00 00 	mov    DWORD PTR [rbp-0x8],0x2
  int cc = 3;
  401126:	c7 45 f4 03 00 00 00 	mov    DWORD PTR [rbp-0xc],0x3
}
  40112d:	48 83 c4 0c          	add    rsp,0xc
  401131:	5d                   	pop    rbp
  401132:	c3                   	ret    
  401133:	66 2e 0f 1f 84 00 00 	nop    WORD PTR cs:[rax+rax*1+0x0]
  40113a:	00 00 00 
  40113d:	0f 1f 00             	nop    DWORD PTR [rax]

0000000000401140 <main>:

int main() {
  401140:	55                   	push   rbp
  401141:	48 89 e5             	mov    rbp,rsp
  401144:	48 83 ec 10          	sub    rsp,0x10
  int a = 1;
  401148:	c7 45 fc 01 00 00 00 	mov    DWORD PTR [rbp-0x4],0x1
  int b = 2;
  40114f:	c7 45 f8 02 00 00 00 	mov    DWORD PTR [rbp-0x8],0x2
  foo();
  401156:	e8 b5 ff ff ff       	call   401110 <_Z3foov>
  40115b:	31 c0                	xor    eax,eax
}
  40115d:	48 83 c4 10          	add    rsp,0x10
  401161:	5d                   	pop    rbp
  401162:	c3                   	ret    
  401163:	66 2e 0f 1f 84 00 00 	nop    WORD PTR cs:[rax+rax*1+0x0]
  40116a:	00 00 00 
  40116d:	0f 1f 00             	nop    DWORD PTR [rax]
```

図解
https://docs.google.com/spreadsheets/d/1gG41Xx8ncTesHQwiwZVsUEBU5J-hkJBqC1EBcnpocRQ/edit#gid=926203692