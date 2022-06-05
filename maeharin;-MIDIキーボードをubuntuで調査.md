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

alsa-utilsで動作確認

参考
https://wiki.archlinux.jp/index.php/USB_MIDI_%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89

```
$ sudo apt install alsa-utils
```

```
$ aconnect -i
client 0: 'System' [type=カーネル]
    0 'Timer           '
    1 'Announce        '
client 14: 'Midi Through' [type=カーネル]
    0 'Midi Through Port-0'
client 24: 'microKEY-25' [type=カーネル,card=2]
    0 'microKEY-25 microKEY-25 _ CTRL'
```

```
$ aseqdump -p 24
Waiting for data. Press Ctrl+C to end.
Source  Event                  Ch  Data
 24:0   Note on                 0, note 52, velocity 78
 24:0   Note off                0, note 52, velocity 64
 24:0   Note on                 0, note 52, velocity 78
 24:0   Note off                0, note 52, velocity 64
 24:0   Note on                 0, note 52, velocity 66
```


## tsharkでパケットキャプチャ

```
$ lsusb | grep KORG
Bus 002 Device 018: ID 0944:0121 KORG, Inc. microKEY-25
```

midiキーボードはバス2に接続されてる

```
$ tshark -i usbmon2
Capturing on 'usbmon2'
    1   0.000000         host → 2.18.0       USB 64 GET DESCRIPTOR Request DEVICE
    2   0.000124       2.18.0 → host         USB 82 GET DESCRIPTOR Response DEVICE
    3   0.000188         host → 2.1.0        USBHUB 64 GET_STATUS Request     [Port 6]
    4   0.000202        2.1.0 → host         USBHUB 68 GET_STATUS Response    [Port 6]
    5   0.000208         host → 2.1.0        USBHUB 64 CLEAR_FEATURE Request  [Port 6: PORT_SUSPEND]
    6   0.046876        2.1.0 → host         USBHUB 64 CLEAR_FEATURE Response [Port 6: PORT_SUSPEND]
    7   0.046877        2.1.1 → host         USB 66 URB_INTERRUPT in
    8   0.046885         host → 2.1.1        USB 64 URB_INTERRUPT in
    9   0.094973         host → 2.1.0        USBHUB 64 GET_STATUS Request     [Port 6]
   10   0.094998        2.1.0 → host         USBHUB 68 GET_STATUS Response    [Port 6]
   11   0.095008         host → 2.1.0        USBHUB 64 CLEAR_FEATURE Request  [Port 6: C_PORT_SUSPEND]
   12   0.095017        2.1.0 → host         USBHUB 64 CLEAR_FEATURE Response [Port 6: C_PORT_SUSPEND]
   13   0.114972         host → 2.2.0        USB 64 GET STATUS Request
   14   0.115143        2.2.0 → host         USB 66 GET STATUS Response
   15   0.115198         host → 2.1.0        USBHUB 64 GET_STATUS Request     [Port 6]
   16   0.115214         host → 2.2.0        USB 64 GET DESCRIPTOR Request DEVICE
   17   0.115222        2.1.0 → host         USBHUB 68 GET_STATUS Response    [Port 6]
   18   0.116433        2.2.0 → host         USB 82 GET DESCRIPTOR Response DEVICE
   19   2.614937         host → 2.1.0        USBHUB 64 SET_FEATURE Request    [Port 6: PORT_SUSPEND]
   20   2.634949        2.1.0 → host         USBHUB 64 SET_FEATURE Response   [Port 6: PORT_SUSPEND]
```

この状態でmidiキーボード押しても何も反応しない。。なんでだ
もしかしてaseqdumpすると何かが有効化されて反応するようになる？
試してみる。

tsharkを実行している状態で、別ターミナルで以下を実行

```
aseqdump -p 24
```

するとtsharkの方に反応が。bulkの場合はmidiキーボード押下されたら割り込み発生するわけではなく、ポーリングみたいな仕組みなのか？




## linuxはどうやってるか

https://github.com/torvalds/linux/blob/master/sound/usb/midi.c
