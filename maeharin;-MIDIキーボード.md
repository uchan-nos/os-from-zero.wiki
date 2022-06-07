**調査中です。以下の記述は大いに間違っている可能性があります**

## 目的

USB MIDIキーボードをmikanosにつないで、音を出せるようにしたい

## 仕様等

- [Universal Serial Bus Device Class Definition for MIDI Devices 1.0 1999](https://www.usb.org/sites/default/files/midi10.pdf)
- [Universal Serial Bus Device Class Definition for Audio Devices 1.0 1998](https://www.usb.org/sites/default/files/audio10.pdf)

## 参考

- https://pcm1723.hateblo.jp/entry/20141206/1417861340
- http://picmidi.seesaa.net/article/150728556.html
- https://www.renesas.com/jp/ja/application/key-technology/usb-technology/usb1-1

## 環境

- KORG USB MIDIキーボード microKEY-25 

## USB MIDIキーボードをQEMUで認識する

QEMUでMIDIキーボード認識するには、uchanさんが書いてくれてるこちらをやれば出来た

https://github.com/uchan-nos/os-from-zero/wiki/uchan%3B-MikanOS%E3%81%ABUSB-CDC%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%A6%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1

MIDIキーボードが繋がってることをmikanosで確認したぞ。繋がってるだけで、キーボードは反応してない。ここからスタート。（まだ何もコード変更してない） 

![FT1G0h4akAAw67V](https://user-images.githubusercontent.com/1523308/170816978-4a2e3816-dde5-43f8-9eab-bf8ea77e8016.jpeg)



## MIDIクラスドライバを作る

USB MIDIデバイスのbDeviceClassは0みたい。mikanosでデバッグしてもそうだった。bDeviceClassが0なら、mikanosのNewClassDriver()内の分岐でmidi用のクラスドライバをnewすればよさそう

ここの分岐

https://github.com/uchan-nos/mikanos/blob/86b63b36e438ae40d37e91a4bda2166f06e31a71/kernel/usb/device.cpp#L82-L100


![スクリーンショット 2022-05-28 17 04 45](https://user-images.githubusercontent.com/1523308/170817013-5850392c-42e3-410e-a378-26715821431d.png)


bInterfaceClass, bInterfaceSubClassは「Universal Serial Bus Device Class Definition for Audio Devices」を参照とのこと。bInterfaceProtocolは0

![スクリーンショット 2022-05-28 17 08 22](https://user-images.githubusercontent.com/1523308/170817032-98cc0924-7b7d-4db4-88ff-234615b5aa76.png)

Universal Serial Bus Device Class Definition for Audio Devices
https://www.usb.org/sites/default/files/audio10.pdf


色々種類ありそう。。
いずれもbInterfaceClassは0x01

mikanosでデバッグしたら、bInterfaceClass, bInterfaceSubClass, bInterfaceProtocolはそれぞれ「1, 3, 0」だったので、この値の場合はmidi用のクラスドライバをnewするようにすればよさそう

## endpointの設定

前提として、転送方法の種類は以下4つがある

1. control
2. isochronous
3. bulk
4. interrupt

mikanos上だとここで定義されてる

```cpp
namespace usb {
  enum class EndpointType {
    kControl = 0,
    kIsochronous = 1,
    kBulk = 2,
    kInterrupt = 3,
  };
```

https://github.com/uchan-nos/mikanos/blob/d4048a3a0eda64c6c533bcdba0e2f494d17c3b06/kernel/usb/endpoint.hpp#L12-L17

MIDIはエンドポイントでの転送方法にbulkを使うみたい

> 3.2.1 MIDI Endpoints and Embedded MIDI Jacks
The USB-MIDI Converter typically contains one or more MIDI IN and/or MIDI OUT endpoints. These
endpoints use bulk transfers to exchange data with the Host. Consequently, a large quantity of USB-MIDI
data can simultaneously be sent by an application without missing any MIDI events. Therefore, music
applications can perform complex MIDI operations, including sending many MIDI Note On messages at the
same time to more smoothly play the most complex music.


うーん、midiキーボード押下しても何も反応しない。
仕様と挙動をちゃんと理解する必要がある
以下にメモしていく

- [[maeharin;-MIDIキーボードをubuntuで調査]]


