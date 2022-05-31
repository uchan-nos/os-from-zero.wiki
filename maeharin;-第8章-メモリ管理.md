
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


### P190 特に0番地から0xfffffバイト分というのはどこから出てきた？