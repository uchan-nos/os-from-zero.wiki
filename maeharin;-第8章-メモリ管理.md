
## 疑問

### P185。スタック領域、GDT、ページテーブルを「OSが所有するメモリ領域（IsAvailable()が未使用と判定しないメモリ領域）」に移動するとあるが、それぞれなんでOSが所有するメモリ領域に移動できたといえるのか？

スタック領域、GDT、ページテーブルいずれもグローバル変数。なので、これはkernel.elfのBSSセクション？（初期値なしグローバル変数なので）。kernel.elfは--image-baseで指定したアドレスにロードしており、そのアドレスは「メモリマップを確認してEfiConventionalMemoryとなっている十分な大きさの領域」（P77)を設定しているはずなので、EfiConventionalMemoryの中のどこかになる。あれ、、これだとIsAvailable()が未使用と判別してしまうのでは？つまり，カーネルが読み込まれたメモリ領域を上書きしてしまう可能性があるのでは？

それともkernel.elfをロードした段階でEfiConventionalMemoryではなくなっているのか


```c
  status = gBS->AllocatePages(AllocateAddress, EfiLoaderData,
                              num_pages, &kernel_first_addr);
```

この部分で該当メモリ領域がEfiConventionalMemoryではなく、違う種別にラベルづけされる？

https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_final.pdf

第2引数について
> MemoryType The type of memory to allocate. The type EFI_MEMORY_TYPE is
defined in “Related Definitions” below. These memory types are also
described in more detail in Table 29 and Table 30. Normal
allocations (that is, allocations by any UEFI application) are of type
EfiLoaderData. MemoryType values in the range
0x70000000..0x7FFFFFFF are reserved for OEM use. MemoryType
values in the range 0x80000000..0xFFFFFFFF are reserved for use by
UEFI OS loaders that are provided by operating system vendors. 

そして関数の説明として以下がある
>The AllocatePages() function allocates the requested number of pages and returns a pointer to the
base address of the page range in the location referenced by Memory. The function scans the memory
map to locate free pages. When it finds a physically contiguous block of pages that is large enough and
also satisfies the allocation requirements of Type, it changes the memory map to indicate that the pages
are now of type MemoryType. 

つまり、上記のAllocatePagesメソッド実行によって、kernel.elfの読み込み先メモリ領域はEfiLoaderDataとしてラベル付けされるから、その領域はIsAvailable()では使用中として扱われる。よって問題にならないということか？


### P190 SetCodeSegmentは結局何のためにやってるのか？

P193,194を読むと、CS（gdt[1])の方は64bitモードでも有効に作用するとあるので、ここの設定は重要なはず。


```cpp
void SetupSegments() {
  gdt[0].data = 0;
  SetCodeSegment(gdt[1], DescriptorType::kExecuteRead, 0, 0, 0xfffff);
  SetDataSegment(gdt[2], DescriptorType::kReadWrite, 0, 0, 0xfffff);
  LoadGDT(sizeof(gdt) - 1, reinterpret_cast<uintptr_t>(&gdt[0]));
}
```

CSに関する設定は `SetCodeSegment(gdt[1], DescriptorType::kExecuteRead, 0, 0, 0xfffff);` の部分

```cpp
void SetCodeSegment(SegmentDescriptor& desc,
                    DescriptorType type,
                    unsigned int descriptor_privilege_level,
                    uint32_t base,
                    uint32_t limit) {
  desc.data = 0;

  desc.bits.base_low = base & 0xffffu;
  desc.bits.base_middle = (base >> 16) & 0xffu;
  desc.bits.base_high = (base >> 24) & 0xffu;

  desc.bits.limit_low = limit & 0xffffu;
  desc.bits.limit_high = (limit >> 16) & 0xfu;

  desc.bits.type = type;
  desc.bits.system_segment = 1; // 1: code & data segment
  desc.bits.descriptor_privilege_level = descriptor_privilege_level;
  desc.bits.present = 1;
  desc.bits.available = 0;
  desc.bits.long_mode = 1;
  desc.bits.default_operation_size = 0; // should be 0 when long_mode == 1
  desc.bits.granularity = 1;
}
```

- desc: gdt[1]
- type: DescriptorType::kExecuteRead（読み込み可能、実行可能）
- descriptor_privilege_level（ディスクリプタの権限レベル）: 0（もっとも高い権限）
- base（セグメントの開始アドレス）: 0
- limit（セグメントのバイト数-1）: 0xfffff（約1MB）

ということになるが、これは一体何のためにやってるのか？

まず、baseが0, limitが0xfffffというのは、教科書に以下の記載がある通り、適当な値（なんでもよい？）を設定しているのだと思われる

> 64ビットモードではそもそもbaseとlimitは無視されるため値を設定する必要はありませんが、なんとなく値を設定できるようにしておきました (P190)

となると、

- type: DescriptorType::kExecuteRead（読み込み可能、実行可能）
- descriptor_privilege_level（ディスクリプタの権限レベル）: 0（もっとも高い権限）

はどういう意味になるのか？

> system_segmentフィールドとtypeフィールドを組み合わせてディスクリプタのタイプが決定されます。system_segmentを1、typeを10とすると、読み込み可能、実行可能なセグメントという意味になります。実行可能なセグメントのことをコードセグメントと呼びます。...(P190-191)

> descriptor_privilege_levelは略してDPLと呼ばれ、CPUの動作権限のレベルを0から3の数値で指定します。...今回のようなコードセグメントディスクリプタに対するDPLの場合は、CPUの現在の権限レベル（CPL*5)を設定する役割があります。後述するSetCSSS()でCPUが参照するコードセグメントを切り替えますが、そのときにDPLの値がCPUの権限レベルとしてセットされます。CPUの権限レベルは特権命令の使用可否やページングでアクセス制限をするときなどに影響を及ぼします。(P191)

> 例外はCS（コードセグメントレジスタ）です。CSは64ビットモードでも有効に作用し（ただしlimitとbaseは無視されます）、すべての命令は実行時にCSが指すディスクリプタの設定内容に基づいてアクセス権の検査が行われます.. (P193)

とあるので、メモリの区間は全く関係なく、現在のCPUの権限レベルをセットしていると考えればよい？