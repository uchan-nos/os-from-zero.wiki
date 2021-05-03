[[home|snaka;-home]]

`osbook_day11b` の実行結果(タイマ割り込み)

[<img src=https://i.gyazo.com/312949b686186ed4ec1fb021864eee99.png width=400>](https://i.gyazo.com/312949b686186ed4ec1fb021864eee99.png)

- `volatile` 修飾子
  - 最適化を抑止する

`osbook_day11d` の改造版の実行結果(複数のタイマを使用してみる)

[<img src=https://i.gyazo.com/053cbc0e8ea73439bf1bdb9029361c3e.gif width=400>](https://i.gyazo.com/053cbc0e8ea73439bf1bdb9029361c3e.gif)

- ACPI
  - Advanced Configuration and Power Interface
- ACPI PM タイマ
  - PM = Power Management
  - 電源管理のためのタイマだが、電源管理以外の用途にも利用可能
  - 利用するためには、レジスタ群のIOポート番号を取得する必要がある
- ACPI PM タイマのレジストリ群のIOポート番号
  - FADT というテーブルに記載されている
- FADT の場所
  - XSDT (Extended System Descriptor Table) に記載されている
- XSDT の場所
  - RSDP (Root System Description Pointer) に記載されている
- RSDP の場所
  - UEFI BIOS から取得する

[<img src=https://i.gyazo.com/c89e4645a76be63f7a86b1de6d9e467e.png width=400>](https://i.gyazo.com/c89e4645a76be63f7a86b1de6d9e467e.png)

[<img src=https://i.gyazo.com/db85d2fa42febc4aee7fecd73695b31b.png width=400>](https://i.gyazo.com/db85d2fa42febc4aee7fecd73695b31b.png)

[<img src=https://i.gyazo.com/fefe463196311d4649e9a29530a291ba.png width=500>](https://i.gyazo.com/fefe463196311d4649e9a29530a291ba.png)
