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
union InterruptDescriptorAttribute {
  uint16_t data;
  struct {
    uint16_t interrupt_stack_table : 3;
    uint16_t : 5;
    DescriptorType type : 4;
    uint16_t : 1;
    uint16_t descriptor_privilege_level : 2;
    uint16_t present : 1;
  } __attribute__((packed)) bits;
} __attribute__((packed));


struct InterruptDescriptor {
  uint16_t offset_low;
  uint16_t segment_selector;
  InterruptDescriptorAttribute attr;
  uint16_t offset_middle;
  uint32_t offset_high;
  uint32_t reserved;
} __attribute__((packed));
```

## 7.4 割り込み記述子の設定



## 7.5 MSI割り込み


## 7.6 割り込みのまとめ


