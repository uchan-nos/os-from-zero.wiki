CDC は Communication Device Class の略で、通信を行うことが主目的となる USB 機器向けのクラスです。
サブクラス CDC ACM は、RS-232C 通信をエミュレートする USB 機器でよく採用されます。

MikanOS に CDC ACM クラスドライバを搭載して、自作の CDC ACM 機器を制御する方法を探求します。

## Linux でディスクリプタを確認する

とりあえず、開発に用いる CDC ACM 機器は [秋月のPIC18F14K50使用USB対応超小型マイコンボード](https://akizukidenshi.com/catalog/g/gK-05499) に、Microchip 提供の CDC サンプルをそのまま書き込んだものを用います。これが動くことが確認できたら、他のプログラムを書いて色々遊ぶ作戦です。

使用した Microchip のサンプルプログラムは mla\v2018_11_26\apps\usb\device\cdc_basic\firmware\low_pin_count_usb_development_kit_pic18f14k50.x です。このプログラムを書き込んだマイコンを USB で PC につなぎ、USB ディスクリプタの内容を確認します。

まず、接続した機器のバス番号とデバイス番号を調べます。

```
$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 002: ID 04f2:b683 Chicony Electronics Co., Ltd 
Bus 001 Device 003: ID 8087:0aaa Intel Corp. 
Bus 001 Device 021: ID 04d8:000a Microchip Technology, Inc. CDC RS-232 Emulation Demo
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

バス 1、デバイス 21 ということが分かりました。再度 lsusb コマンドを使ってディスクリプタを取得します。

```
$ lsusb -v -s 1:21

Bus 001 Device 021: ID 04d8:000a Microchip Technology, Inc. CDC RS-232 Emulation Demo
Couldn't open device, some information will be missing
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            2 Communications
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0         8
  idVendor           0x04d8 Microchip Technology, Inc.
  idProduct          0x000a CDC RS-232 Emulation Demo
  bcdDevice            1.00
  iManufacturer           1 
  iProduct                2 
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           67
    bNumInterfaces          2
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xc0
      Self Powered
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         2 Communications
      bInterfaceSubClass      2 Abstract (modem)
      bInterfaceProtocol      1 AT-commands (v.25ter)
      iInterface              0 
      CDC Header:
        bcdCDC               1.10
      CDC ACM:
        bmCapabilities       0x02
          line coding and serial state
      CDC Union:
        bMasterInterface        0
        bSlaveInterface         1 
      CDC Call Management:
        bmCapabilities       0x00
        bDataInterface          1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x000a  1x 10 bytes
        bInterval               2
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass        10 CDC Data
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
```

## CDC の仕様を確認する

CDC の仕様書「USB Class Definitions for Communications Devices」によると、各ディスクリプタの値は次のように決まっています。

- デバイスディスクリプタ
    - bDeviceClass: 2
    - bDeviceSubClass, bDeviceProtocol: 0
- Communication Class のインタフェースディスクリプタ
    - bInterfaceClass: 2
    - bInterfaceSubClass: サブクラスコード。ACM なら 2。
    - bInterfaceProtocol: サポートするコマンド体系を表すコード。実験機器での値は 1（AT-commands V.250）
- Data Class のインタフェースディスクリプタ
    - bInterfaceClass: 10
    - bInterfaceSubClass: 0
    - bInterfaceProtocol: データフォーマットを表す（？）コード。実験機器での値は 0（規定しない）

CDC では、インタフェースディスクリプタの後ろにファンクショナルディスクリプタ（Functional Descriptors）が並ぶ構造になっています。仕様書には「Header Functional Descriptor」や「Union Functional Descriptor」などが記載されています。lsusb の出力にある「CDC Header」や「CDC ACM」、「CDC Union」等がファンクショナルディスクリプタのようですね。ACM 独自のファンクショナルディスクリプタについては「USB Communications Class Subclass Specification for PSTN Devices」の方に規定されています。

実験機器の情報から、特に重要そうな項目に関して仕様を確認してみます。今回調べる項目を抜き出して再掲します。

```
    Interface Descriptor:
      ……
      bInterfaceClass         2 Communications
      bInterfaceSubClass      2 Abstract (modem)
      bInterfaceProtocol      1 AT-commands (v.25ter)
      ……
      CDC Header:
        bcdCDC               1.10
      CDC ACM:
        bmCapabilities       0x02
          line coding and serial state
      CDC Union:
        bMasterInterface        0
        bSlaveInterface         1 
      CDC Call Management:
        bmCapabilities       0x00
        bDataInterface          1
      Endpoint Descriptor:
        ……
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        ……
    Interface Descriptor:
      ……
      bInterfaceClass        10 CDC Data
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 
      ……
      Endpoint Descriptor:
        ……
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        ……
      Endpoint Descriptor:
        ……
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        ……
```

## コミュニケーションクラス

実験機器には 2 つのインタフェースディスクリプタがあります。「コミュニケーションクラス」と「データクラス」です。まずはコミュニケーションクラスから調査します。

コミュニケーションクラスのインタフェースディスクリプタには、サブクラスが ACM、プロトコルが AT Commands V.250 だということが記されています（lsusb の出力ではプロトコルが「v.25ter」となっていますが、CDC 仕様書にはプロトコル 1 は「AT Commands: V.250 etc」と定められています）。

AT コマンドは知らなかったのですが、どうやらモデムを制御するコマンド体系だそうです。コマンド名が「AT」から始まるので「AT コマンド」というそうです。AT コマンドについては [AT コマンドの概要 - SORACOM で学ぶ AT コマンド入門](https://zenn.dev/bearmini/books/12ebf8331d6f9ea1d90d/viewer/78fdbc90b0a54e0c0a31) などが詳しそうな感じがします。RS-232C はもともとモデム（アナログ電話回線に通信データを流すための装置）を制御することに多用されていたので AT コマンドが登場するのかな？と思っていますが、真偽は不明です。

さて、インタフェースディスクリプタの直後から続くファンクショナルディスクリプタを調べていきます。

CDC Header は、この CDC 機器が対応している CDC リビジョン番号を表します。実験機器では 1.10 ですから、1998 年に発行された規格に準拠しますよ、という意味だと思います。2007 年に 1.2 が発行されているので、ちょっと古い規格に準拠しているな、ということが分かりました。

CDC ACM は、この ACM 機器（正確には、このコンフィギュレーション）がサポートする機能を表します。ビットマップになっており、それぞれのビットが特定の機能を表します。実験機器では、ビット 1 だけが ON になっています。このビットが ON になっているので、機器は Set_Line_Coding, Set_Control_Line_State, Get_Line_Coding というリクエストと Serial_State という通知をサポートしていることが分かります。それぞれがどんな意味かは、後で調べようと思います。

CDC Union は複数のインタフェース間の関係性を記述するものです。複数のインタフェースのうち 1 つは、全体の制御専用インタフェースです。lsusb の出力では「bMasterInterface」となっていますが、最新の CDC 仕様では「bControlInterface」という名前になっているようです。残りのインタフェースは、制御専用インタフェースと組み合わさって 1 つの機能を構成するものです。lsusb では「bSlaveInterface」ですが、仕様では「bSubordinateInterface0」となっています。ここに書かれているインタフェース番号は、このコンフィギュレーション内での 0 始まりのインデックスだそうです。

実験機器では、bMasterInterface は 1 つ目のインタフェース（bInterfaceClass が 2 Communications となっているもの）を指していて、bSlaveInterface は 2 つ目のインタフェース（bInterfaceClass が 10 CDC Data となっているもの）を指しているということが分かりますね。

CDC 仕様の「3.5.1 Communications Class Endpoint Requirements」に、機器に対するリクエストは「the default endpoint」を使う、とあります。これはエンドポイント 0（デフォルトコントロールパイプ）のことだろうと思います。さらに、CDC 機器は通知のために interrupt エンドポイントを使うこともある、ということが記されています。このエンドポイントはまさに、実験機器の 1 つ目のインタフェースに含まれるエンドポイント（bEndpointAddress が 0x81  EP 1 IN となっているもの）のことですね。

CDC Call Management はコールの処理に関するものだそうです。「コール」の意味が筆者はよく分かっていませんが、CDC ACM がモデム用の仕様だということを考えると、電話をかけたり、受けたりすることをコールと呼ぶのかなと想像します。

bmCapabilities のビット 0 は、この機器がコールに対応するかどうかを表しています。実験機器では 0 なので、そもそもコールに対応する能力が無いということですね。パソコンと通信することだけが目的の機器なので、まあ当然かなと思います。bDataInterface はコール処理に使うインタフェース番号が記入されています。といっても、そもそもコール処理には対応しないと言っているので、この番号が使われることは無いんだろうと思いますが。

ここまでで、コミュニケーションクラス専用のディスクリプタたちを説明しました。データクラスにはクラス専用ディスクリプタは（今のところは）規定されていません。実際、実験機器にもデータクラスのインタフェースには標準ディスクリプタしか含まれませんね。

## CDC ACM リクエストと通知

ここでは CDC ACM の bmCapabilities に設定された値を詳しく調査していきます。lsusb の出力には bmCapabilities=0x02 とあり、このコンフィギュレーションが Set_Line_Coding, Set_Control_Line_State, Get_Line_Coding というリクエストと Serial_State という通知をサポートしている、ということが分かります。それぞれ、どういう意味でしょうか。

前者 3 つのリクエストは CDC ACM 仕様の「6.3 PSTN Subclass Specific Requests」に載っています。順番に見ていきます。

Set_Line_Coding、Get_Line_Coding は UART の通信パラメタを設定、取得するリクエストです。ビットレート（9600bps とか）、ストップビット数、パリティの種類、データビット幅を設定、取得できます。

Set_Control_Line_State は制御信号を設定します。制御信号をビットマップで指定します。ビット 1 は RTS、ビット 0 は DTR に対応します。RTS は Request To Send の意味で、1 にすると相手側機器（ここでは、実験機器そのもの）に送信を要求するという意味になります。DTR は Data Terminal Ready の意味で、1 にすると自身（ここでは、実験機器に繋がったパソコン）が存在することを表明します。これらと対になる 2 つの制御信号 CTS と DSR は、実験機器からパソコンへの方向の信号であるため、パソコンからのリクエストで変化させるのではなく、機器自身が変化させることになります。

残るは Serial_State という通知についてです。これは CDC ACM 仕様の「6.5 PSTN Subclass Specific Notifications」に記載されています。通知のデータはビットマップになっていて、この中に DSR と DCD が含まれます。あれ？CTS はありませんね。CTS を機器からパソコンに送りたい場合、どうするんでしょうね？

## USB パケットキャプチャによる確認

ここまででディスクリプタの仕様があらかた分かりました。MikanOS 向けの CDC ACM ドライバを開発しようと思ったら、ディスクリプタが分かるだけでは不十分です。エンドポイントを流れるパケットがどのようなものなのかを知らなければなりません。

パケットを知るには実験機器のソースコードを読むか、実際のパケットを見る方法がありそうです。ソースコードを少し読もうとしたところ、サンプルコードはかなり複雑な作りになっており、実際にどのようなデータが送受信されるのかが非常に分かりにくい構造になっていました。そこで、まずは USB パケットのキャプチャを試みます。

軽く調べたところ、Wireshark で USB パケットをキャプチャできるようです。ネットワークだけかと思っていたので驚きです。Wireshark のターミナル版である tshak のインストールから実際にパケットをキャプチャするまでの手順を簡単にメモしておきます。Wireshark のセットアップ手順 https://wiki.wireshark.org/CaptureSetup/USB を参考にしました。

- sudo apt install tshark: tshark をインストールします。
    - 途中で非特権ユーザで dumpcap を使えるようにするか、というようなダイアログが出ます。先に示した Wireshark のセットアップ手順では「はい」を選ぶことになっています。
- sudo adduser $USER wireshark: ユーザを wireshark グループに追加します。
- sudo setfacl -m u:$USER:r /dev/usbmon*
    - /dev/usbmon* を現在のユーザが読めるようにします。setfacl コマンドを使うと UNIX の古典的なアクセス制御（所有者、グループ、その他）よりも細かくアクセス権を設定できるようです。所有者は root でありながらも $USER に対してのみ Read 権限を付与する、ということをやりたいわけです。
- sudo chmod o+x /usr/bin/dumpcap
    - これは先の手順には書いてありませんが、自分の環境ではこの手順をしないと一般ユーザで usbmon のキャプチャができませんでした。
- sudo modprobe usbmon: usbmon モジュールをロードします。
    - モジュールをロードすると /sys/kernel/debug/usb/usbmon が生成されるはずです。

これで準備完了です。後はキャプチャしたい USB 機器のバス番号を調べ、`tshark -i usbmon<バス番号> -V -x` でキャプチャをスタートします。
