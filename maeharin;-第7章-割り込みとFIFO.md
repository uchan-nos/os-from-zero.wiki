## 7.1 割り込み


> - 事前準備
>   - イベント発生時に実行する割り込みハンドラを準備
>   - 割り込みハンドラをIDT(割り込みハンドラ記述子テーブル）に登録
> - イベント発生時
>   - ハードウェア（場合によってはソフトウェア）がイベントをCPUに通知
>   - CPUは現在の処理を中断し、イベントの種類に応じて登録された割り込みハンドラに処理を移す
>   - 割り込みハンドラの処理が終わると中断していた処理を再開

## 7.2 割り込みハンドラ


### `__attribute__((interrupt))`

`__attribute__((interrupt))` で割り込みハンドラであることをコンパイラに伝える。コンパイラが割り込みハンドラに必要になる前処理と後処理を挿入してくれる（コンテキストの保存と復帰処理。13.2参照）

```cpp
__attribute__((interrupt))
void IntHandlerXHCI(InterruptFrame* frame) {
  while (xhc->PrimaryEventRing()->HasFront()) {
    if (auto err = ProcessEvent(*xhc)) {
      Log(kError, "Error while ProcessEvent: %s at %s:%d\n",
          err.Name(), err.File(), err.Line());
    }
  }
  NotifyEndOfInterrupt();
}
```

### 割り込み処理の終了通知

割り込みハンドラは処理が終わったら、割り込み処理の終了をCPUに伝える。0xfee00b0番地（End of Interruptレジスタ）に適当な値を書き込む（値は何でもよい）。0xfee00000〜0xfee00400までの1024バイトにはメインメモリは配置されておらず、CPUのレジスタが置かれている


### volatile修飾子

volatile修飾子を変数につけると、その変数が揮発性であることをC++コンパイラに伝えられる。volatileをつけた変数は最適化の対象にならない。最適化で消えてしまったら困る変数につける

## 7.3 割り込みベクタ

割り込みベクタ = 割り込み要因番号。固定で番号が割り当てられているものもあれば、OS作者が勝手に番号決めてよいものもある。例えば、0除算割り込みの割り込みベクタは0番とCPUの仕様で決まっている。

### IDT（割り込み記述子テーブル：Interrupt Descriptor Table）

IDTとは割り込みベクタと割り込みハンドラを対応付けるためのテーブル。メインメモリ上に配置する。0〜255のインデックス。
IDTの1要素は割り込みハンドラのアドレスと各種属性で構成される

```cpp
std::array<InterruptDescriptor, 256> idt;
```

```cpp
// 割り込み記述子を表す構造体
// 計16バイト
// __attribute__((packed))を使うことでパディング防止してる
// `__attribute__((packed))` とは構造体の各フィールドを詰めて配置するためのコンパイラ拡張
// ハードウェアの仕様で定まったデータ構造を構造体として表現するには、コンパイラが勝手にパディング入れたらまずいから
struct InterruptDescriptor {
  // offset_low, offset_middle, offset_highの3つは組み合わせて64ビットアドレスを表現すうｒ
  // 割り込みハンドラのアドレスを設定するフィールド
  // 3つを組み合わせて64ビットアドレスを表現。3つに別れているのは歴史的経緯
  uint16_t offset_low;

  // この割り込みハンドラを実行する際のコードセグメント
  // コードセグメントとは実行可能コードがおいてあるメモリ区間（セグメント）
  // セグメンテーション機能について：x86-64の64ビットモードでは、メモリを区間に分ける機能は無効化されており、
  // 単にメモリ全体の属性を指定するだけの機能になっている
  uint16_t segment_selector;

  InterruptDescriptorAttribute attr;

  // 前述の通り
  uint16_t offset_middle;
  uint32_t offset_high;

  // 予約フィールド
  uint32_t reserved;
} __attribute__((packed));

union InterruptDescriptorAttribute {
  uint16_t data;
  // 型 フィード名 : ビット幅 という書き方でビットフィールドになる
  // 構造体の通常のフィールドは1バイト単位でしか名前を付けられないが、
  // ビットフィールドを用いるとビット単位で名前を付けられる
  // 各行に書いてある型はあまり重要ではなく、ビット幅以上の幅を持つ符号なし整数を指定すればOK
  struct {
    // 本書では常に0
    uint16_t interrupt_stack_table : 3;

    uint16_t : 5;

    // 記述子の種別（設定可能な値は14(Interrupt Gate)か15（Trap Gate）のみ。通常の割り込みなら14を設定）
    DescriptorType type : 4;

    uint16_t : 1;

    // DPL: 割り込みハンドラの実行権限。20.2を参照。割り込み記述子のDPLには殆どの場合0で大丈夫
    uint16_t descriptor_privilege_level : 2;

    // 記述子が有効であるかどうかのフラグ。1にする
    uint16_t present : 1;
  } __attribute__((packed)) bits;
} __attribute__((packed));
```


## 7.4 割り込み記述子の設定

```cpp
  // 現在のコードセグメントのセレクタ値を取得
  const uint16_t cs = GetCS();

  // 
  SetIDTEntry(
    idt[InterruptVector::kXHCI],
    MakeIDTAttr(DescriptorType::kInterruptGate, 0),
    reinterpret_cast<uint64_t>(IntHandlerXHCI),
    cs
  );

  LoadIDT(
    sizeof(idt) - 1,
    reinterpret_cast<uintptr_t>(&idt[0])
  );
```

```asm
global GetCS  ; uint16_t GetCS(void);
GetCS:
    xor eax, eax  ; also clears upper 32 bits of rax
    mov ax, cs ; csレジスタの値が現在のコードセグメントのセレクタ値？
    ret
```

```cpp
void SetIDTEntry(InterruptDescriptor& desc,
                 InterruptDescriptorAttribute attr,
                 uint64_t offset,
                 uint16_t segment_selector) {
  desc.attr = attr;
  desc.offset_low = offset & 0xffffu;
  desc.offset_middle = (offset >> 16) & 0xffffu;
  desc.offset_high = offset >> 32;
  desc.segment_selector = segment_selector;
}
```

```cpp
constexpr InterruptDescriptorAttribute MakeIDTAttr(
    DescriptorType type,
    uint8_t descriptor_privilege_level,
    bool present = true,
    uint8_t interrupt_stack_table = 0) {
  InterruptDescriptorAttribute attr{};
  attr.bits.interrupt_stack_table = interrupt_stack_table;
  attr.bits.type = type;
  attr.bits.descriptor_privilege_level = descriptor_privilege_level;
  attr.bits.present = present;
  return attr;
}
```

```asm
global LoadIDT  ; void LoadIDT(uint16_t limit, uint64_t offset);
LoadIDT:
    push rbp
    mov rbp, rsp
    sub rsp, 10
    mov [rsp], di  ; limit
    mov [rsp + 2], rsi  ; offset
    lidt [rsp] ; この命令でIDTの場所をCPUに登録
    mov rsp, rbp
    pop rbp
    ret
```

ここまでで事前準備は完了。ここからは割り込みをどうやって発生させるか

## 7.5 MSI割り込み

- xHCIでは割り込みの発生方法として PCI規格が定めるMSI（Mwssage Signaled Interrupts)を採用
- MSI（および拡張規格のMSI-X)は信号制は使わず、メモリバスへの書き込み動作により割り込みを発生させる
- MSIおよびMSI-Xわりい込みでは、特定のメモリアドレス（Message Address）に対して32ビットの値（Message Data）を書き込むことで割り込みを発生させる
- メモリアドレスと値のフォーマットはPCI規格の外側（CPU側）の仕様で規定されている
  - x86-64の場合のフォーマット：
    - Message Addressレジスタ: Destination IDには割り込みを通知するCPUコアの番号（Local APIC ID)を設定
    - Message Dataレジスタ：Vectorには割り込みベクタ番号を設定

```cpp
  const uint8_t bsp_local_apic_id = *reinterpret_cast<const uint32_t*>(0xfee00020) >> 24;

  // xHCに対してMSI割り込みを設定する
  // ※bsp_local_apic_idで指定されるCPUコアに対し、InterruptVector::kXHCIで指定される割り込みを発生させるという設定になる
  pci::ConfigureMSIFixedDestination(
      *xhc_dev,
      bsp_local_apic_id,
      pci::MSITriggerMode::kLevel,
      pci::MSIDeliveryMode::kFixed,
      InterruptVector::kXHCI,
      0
  );
```

```cpp
  Error ConfigureMSIFixedDestination(
      const Device& dev, uint8_t apic_id,
      MSITriggerMode trigger_mode, MSIDeliveryMode delivery_mode,
      uint8_t vector, unsigned int num_vector_exponent) {
    uint32_t msg_addr = 0xfee00000u | (apic_id << 12);
    uint32_t msg_data = (static_cast<uint32_t>(delivery_mode) << 8) | vector;
    if (trigger_mode == MSITriggerMode::kLevel) {
      msg_data |= 0xc000;
    }
    return ConfigureMSI(dev, msg_addr, msg_data, num_vector_exponent);
  }

  Error ConfigureMSI(const Device& dev, uint32_t msg_addr, uint32_t msg_data,
                     unsigned int num_vector_exponent) {
    uint8_t cap_addr = ReadConfReg(dev, 0x34) & 0xffu;
    uint8_t msi_cap_addr = 0, msix_cap_addr = 0;
    while (cap_addr != 0) {
      auto header = ReadCapabilityHeader(dev, cap_addr);
      if (header.bits.cap_id == kCapabilityMSI) {
        msi_cap_addr = cap_addr;
      } else if (header.bits.cap_id == kCapabilityMSIX) {
        msix_cap_addr = cap_addr;
      }
      cap_addr = header.bits.next_ptr;
    }

    if (msi_cap_addr) {
      return ConfigureMSIRegister(dev, msi_cap_addr, msg_addr, msg_data, num_vector_exponent);
    } else if (msix_cap_addr) {
      return ConfigureMSIXRegister(dev, msix_cap_addr, msg_addr, msg_data, num_vector_exponent);
    }
    return MAKE_ERROR(Error::kNoPCIMSI);
  }

  /** @brief 指定された MSI レジスタを設定する */
  Error ConfigureMSIRegister(const Device& dev, uint8_t cap_addr,
                            uint32_t msg_addr, uint32_t msg_data,
                            unsigned int num_vector_exponent) {
    auto msi_cap = ReadMSICapability(dev, cap_addr);

    if (msi_cap.header.bits.multi_msg_capable <= num_vector_exponent) {
      msi_cap.header.bits.multi_msg_enable =
        msi_cap.header.bits.multi_msg_capable;
    } else {
      msi_cap.header.bits.multi_msg_enable = num_vector_exponent;
    }

    msi_cap.header.bits.msi_enable = 1;
    msi_cap.msg_addr = msg_addr;
    msi_cap.msg_data = msg_data;

    WriteMSICapability(dev, cap_addr, msi_cap);
    return MAKE_ERROR(Error::kSuccess);
  }

  /** @brief 指定された MSI レジスタを設定する */
  Error ConfigureMSIXRegister(const Device& dev, uint8_t cap_addr,
                             uint32_t msg_addr, uint32_t msg_data,
                             unsigned int num_vector_exponent) {
    return MAKE_ERROR(Error::kNotImplemented);
  }
```


## 7.6 割り込みのまとめ

教科書に書いてあるとおり

## 7.7 割り込みハンドラの高速化

差分を見るのがわかりやすい

https://github.com/uchan-nos/mikanos/compare/osbook_day07a...osbook_day07b


## 7.8 FIFOとFILO


## 7.9 キューの実装


## 7.10 キューを使った割り込み高速化




## 疑問

- P169で「MSIおよび、、、を書き込むことで割り込みを発生させます」とあるが、コード見る限りマウスのイベント発生ごとにこの書き込みをおこなっているわけえはなう、1回だけpci::ConfigureMSIFixedDestinationを実行しているように見える。つまり、これを一回実行しておけば、あとはマウスのイベントが発生する度に割り込みハンドラが呼び出されるという理解であってる？
- マウスだけでなく、キーボードなど他のUSB機器が増えたときは、割り込みベクタ番号とそれに対応する割り込みハンドラを増やしてpci::ConfigureMSIFixedDestinationの呼び出しを増やす？いや、xHCに対して1つでよいのか？
- p178で処理が軽くなるのは、`__asm__("cli")` 〜 `__asm__("sti")` で割り込みを受け取るようにして（つまり割り込みブロックを解除して）、次の割り込みを受け取れるようになるから？？うーん、、なら割り込みハンドラの中で 同じようにしても同じでは？
- NotifyEndOfInterruptメソッドがやってること（end_of_interruptレジスタ（0xfee000b0）への書き込み）と、`__asm__("sti")` は同じ意味？