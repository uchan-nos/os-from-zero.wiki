# マウスが動かない

QEMUでは動作するが実機で動作しない場合があったのでトラブルシュートしたメモを残す。

## 発生事象

以下エラーメッセージが表示されマウスが動かない。

` Error while ProcessEvent: kTransferFailed at usb/xhci/device.cpp:241 `

## 解決方法

MikanOSの[マウスのクラスドライバ](https://github.com/uchan-nos/mikanos/blob/master/kernel/usb/classdriver/mouse.cpp)の10行目で指定しているTransfer Lengthの大きさを3から4に変更する。

## 事象発生確認デバイス

- BUFFALO 有線BlueLEDマウス 静音/5ボタンタイプ ブラック BSMBU19BK
- ロジクール M705m (※マウスとして認識させた場合。MikanOSでは何もしなければキーボードとして認識されるので別途処理追加必要。記事追加次第リンク追加する。)

## トラブルシュート詳細

まずはBabble detected errorとは何のことであるかを調べる。これは[xHC(拡張ホストコントローラー)](https://www.intel.co.jp/content/www/jp/ja/products/docs/io/universal-serial-bus/extensible-host-controler-interface-usb-xhci.html)の仕様を調べるとわかる。4.10.2.4 Babble Detected Errorに記載がある。これを見るとホストコントローラーが想定しているよりも長いデータがデバイス側から送付された時発生するエラーだという事がわかる。また、一度このエラーが発生すると当該Endpointが無効化され、それ以降通信が止められる事も解る。

次にxHCがどのような長さのデータが来ると想定しているか調べて、その長さをデバイスが送付してくるデータの長さまで拡張する。このためxHCとデバイスの通信を確立するまでの仕様を調べることになるのだが、概念図などを使った概要説明なしに上記資料を全て読むのは非常に大変。このため何らかの技術書から前提知識を得る方が良い。USBデバイスとホストコントローラーICの関係性や、やりとりするデータのフォーマットについてはuchanさんの[USB 3.0 ホストドライバ自作入門](https://uchan.booth.pm/items/1056355)が分かり易かった。本書籍はキーボード入力までの解説だがマウスもほぼ同様のデバイスなので基本的な通信路設定までの処理は同等となる。マウスから送られてくるデータのフォーマットは https://usb.org にある[HID仕様](https://www.usb.org/sites/default/files/hid1_11.pdf)から知ることが出来る。

最終的に問題が起きていたのはInterrupt In Endpointであり、そのTransfer Lengthが上記クラスドライバで固定長で3に設定されていたため、これを8にした結果(4で良かったが最大値なので大きめにした)上記デバイスにおけるエラーは発生しなくなった。

TBD : デバイス(コンフィギュレーション?)ディスクリプタから送られてくるデータ長を設定すると出来るかも、とのコメントがあった。例えばlinuxではどうしてるのか、ディスクリプタ類のデータフォーマットを調べてみる。