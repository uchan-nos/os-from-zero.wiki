[[home|snaka;-home]]

メモリマップの表示 (`osbook_day08a` 実行結果)

[<img src=https://i.gyazo.com/dcd21c92777bb6d9d8ccbcb70bf54403.png width=400>](https://i.gyazo.com/dcd21c92777bb6d9d8ccbcb70bf54403.png)

- `IsAvailable() が未使用と判定しないメモリ領域`
  - 二重否定でわかりにくい
  - 言い換えると `IsAvailable() が使用可能と判定するメモリ領域` か
- メモリ割当の前に UEFI 管理領域から OS 管理領域へ移動するべきデータ構造
  - スタック領域
    - RSP レジスタの値が指し示すアドレス
  - GDT (Global Descriptor Table)
    - セグメンテーションによって CPU の動作権限を決める
  - ページテーブル

 (「ゼロからのOS自作入門」内田公太著、マイナビ出版 P.xxx から引用)

[<img src=https://gyazo.com/0e5feafb2b2f4bd58349d50da70533bf.png width=400>](https://gyazo.com/0e5feafb2b2f4bd58349d50da70533bf)

- セグメントレジスタ
  - GDTのインデックス番号を保持する
  - メモリの読み書きの際のその番号のディづくりプタの属性にもとづいてメモリ保護を行う
  - x86-64 の 64 ビットモードでは利用されない
- スタックセグメントレジスタ(SS)
  - 本書では実質的に利用されない
- コードセグメントレジスタ
  - すべての命令は CS が指すディスクリプタの設定内容に従ってアクセス権の検査が行われる

 (「ゼロからのOS自作入門」内田公太著、マイナビ出版 P.xxx から引用)

[<img src=https://i.gyazo.com/07fe668485f3984c77d7b60a33f32bbd.png width=500>](https://i.gyazo.com/07fe668485f3984c77d7b60a33f32bbd.png)


- <a id="CR3">CR3 レジスタ</a>
  - CPU がアドレス変換をする際に使用する PML4 (Page Map Level 4) テーブルの物理アドレスを設定する

- size_t
  > size_tは、オブジェクトのバイト数を表現できる程度に十分に大きい符号なし整数型である。
  >
  > [cpprefjp - C++日本語リファレンス](https://cpprefjp.github.io/reference/cstddef/size_t.html) より引用

`osbook_day08c` の実行結果(勝手に再起動を繰り返すが､なにか問題あるんだろうか... 🤔 )
[<img src=https://i.gyazo.com/82f3f8efface39deee1cdc534410513b.gif width=600>](https://i.gyazo.com/82f3f8efface39deee1cdc534410513b.gif)

↑ブートローダのコンパイルし直しが必要だったっぽい
