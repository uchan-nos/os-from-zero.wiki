USB MIDIキーボードをmikanosにつないで、音を出せるようにしたい

## 仕様等

- [Universal Serial Bus Device Class Definition for MIDI Devices 1.0 1999](https://www.usb.org/sites/default/files/midi10.pdf)
- [Universal Serial Bus Device Class Definition for Audio Devices 1.0 1998](https://www.usb.org/sites/default/files/audio10.pdf)

## 参考

- https://pcm1723.hateblo.jp/entry/20141206/1417861340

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


## lsusb

```
maeharin@maeharin-ThinkPad-T450s:~$ lsusb
Bus 001 Device 002: ID 8087:8001 Intel Corp. 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 004: ID 04f2:b449 Chicony Electronics Co., Ltd Integrated Camera
Bus 002 Device 003: ID 8087:0a2a Intel Corp. 
Bus 002 Device 002: ID 138a:0017 Validity Sensors, Inc. VFS 5011 fingerprint sensor
Bus 002 Device 017: ID 0944:0121 KORG, Inc. microKEY-25
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

```
maeharin@maeharin-ThinkPad-T450s:~$ lsusb -v -s 2:17

Bus 002 Device 017: ID 0944:0121 KORG, Inc. microKEY-25
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               1.10
  bDeviceClass            0 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x0944 KORG, Inc.
  idProduct          0x0121 
  bcdDevice            1.50
  iManufacturer           1 KORG INC.
  iProduct                2 microKEY-25
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0053
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass         1 Audio
      bInterfaceSubClass      3 MIDI Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      MIDIStreaming Interface Descriptor:
        bLength                 7
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               1.00
        wTotalLength       0x0025
      MIDIStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (MIDI_IN_JACK)
        bJackType               1 Embedded
        bJackID                16
        iJack                   3 microKEY-25 _ CTRL
      MIDIStreaming Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (MIDI_OUT_JACK)
        bJackType               2 External
        bJackID                64
        bNrInputPins            1
        baSourceID( 0)         16
        BaSourcePin( 0)         1
        iJack                   0 
      MIDIStreaming Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (MIDI_OUT_JACK)
        bJackType               1 Embedded
        bJackID                48
        bNrInputPins            1
        baSourceID( 0)         32
        BaSourcePin( 0)         1
        iJack                   4 microKEY-25 _ KEYBOARD
      MIDIStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (MIDI_IN_JACK)
        bJackType               2 External
        bJackID                32
        iJack                   0 
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
        bRefresh                0
        bSynchAddress           0
        MIDIStreaming Endpoint Descriptor:
          bLength                 5
          bDescriptorType        37
          bDescriptorSubtype      1 (GENERAL)
          bNumEmbMIDIJack         1
          baAssocJackID( 0)      16
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
        bRefresh                0
        bSynchAddress           0
        MIDIStreaming Endpoint Descriptor:
          bLength                 5
          bDescriptorType        37
          bDescriptorSubtype      1 (GENERAL)
          bNumEmbMIDIJack         1
          baAssocJackID( 0)      48
can't get debug descriptor: Resource temporarily unavailable
Device Status:     0x0000
  (Bus Powered)
```

## ubuntuでどう動いてるか

```
$ sudo apt install alsa-utils
```

https://wiki.archlinux.jp/index.php/USB_MIDI_%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89


https://github.com/torvalds/linux/blob/master/sound/usb/midi.c
