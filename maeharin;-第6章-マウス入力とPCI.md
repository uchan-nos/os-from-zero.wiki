## p140,141

PCIデバイス、xHC、USBデバイスあたりの用語整理

- PCI: 部品とマザーボードを繋ぐための規格
- PCIデバイス: PCI規格に準拠した部品（xHC、NVMe SSD、高精度タイマ、ネットワークカード、GPU等）
- xHC: xHCIに準拠したホストコントローラのこと。xHCI規格では、xHCはPCIデバイスであると定められている
- USBデバイス: PCIデバイスとUSBデバイスを混同してたが、そうではない。xHCのポートにUSBデバイスが接続されるぽい

<img src="https://user-images.githubusercontent.com/1523308/167562113-5a9b1501-be40-4067-ad73-91dcc50db981.png" width="500px">

intelのxhci仕様書：
https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/extensible-host-controler-interface-usb-xhci.pdf


## p142

PCIコンフィギュレーション空間ってどの単位で存在する？

バス, デバイス, ファンクション番号を指定すればPCIコンフィグレーション空間を特定できるということは、PCIコンフィグレーション空間はデバイス毎ではなくファンクション毎に存在してるということか