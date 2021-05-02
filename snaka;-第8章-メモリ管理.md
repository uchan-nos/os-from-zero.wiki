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

[<img src=https://gyazo.com/0e5feafb2b2f4bd58349d50da70533bf.png width=400>](https://gyazo.com/0e5feafb2b2f4bd58349d50da70533bf)

- セグメントレジスタ
  - GDTのインデックス番号を保持する
  - メモリの読み書きの際のその番号のディづくりプタの属性にもとづいてメモリ保護を行う
  - x86-64 の 64 ビットモードでは利用されない
- スタックセグメントレジスタ(SS)
  - 本書では実質的に利用されない
- コードセグメントレジスタ
  - すべての命令は CS が指すディスクリプタの設定内容に従ってアクセス権の検査が行われる

[<img src=https://i.gyazo.com/07fe668485f3984c77d7b60a33f32bbd.png width=500>](https://i.gyazo.com/07fe668485f3984c77d7b60a33f32bbd.png)

