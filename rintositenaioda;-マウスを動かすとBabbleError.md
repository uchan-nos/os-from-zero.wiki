# マウスが動かない

QEMUでは動作するが実機で動作しない場合があったのでトラブルシュートしたメモを残す。

## 発生事象

以下エラーメッセージが表示されマウスが動かない。

Error while ProcessEvent: kTransferFailed at usb/xhci/device.cpp:241

## 解決方法

10行目の3を4に変更する。

https://github.com/uchan-nos/mikanos/blob/master/kernel/usb/classdriver/mouse.cpp

## 発生デバイス

tbd

