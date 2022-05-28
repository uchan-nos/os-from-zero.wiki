自作OSモクモクめも

MIDIキーボードが繋がってることをmikanosで確認したぞ。繋がってるだけで、キーボードは反応してない。ここからスタート。（まだ何もコード変更してない） 

![FT1G0h4akAAw67V](https://user-images.githubusercontent.com/1523308/170816978-4a2e3816-dde5-43f8-9eab-bf8ea77e8016.jpeg)

hikaliumさんに教えてもらったMIDIデバイス用のUSBクラス定義

https://www.usb.org/sites/default/files/midi10.pdf

QEMUでMIDIキーボード認識するには、uchanさんが書いてくれてるこちらをやれば出来た

https://github.com/uchan-nos/os-from-zero/wiki/uchan%3B-MikanOS%E3%81%ABUSB-CDC%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%A6%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1

USB MIDIデバイスのbDeviceClassは0みたい。mikanosでデバッグしてもそうだった。bDeviceClassが0なら、mikanosのNewClassDriver()内の分岐でmidi用のクラスドライバをnewすればよさそう

ここの分岐

![スクリーンショット 2022-05-28 17 04 45](https://user-images.githubusercontent.com/1523308/170817013-5850392c-42e3-410e-a378-26715821431d.png)

https://github.com/uchan-nos/mikanos/blob/86b63b36e438ae40d37e91a4bda2166f06e31a71/kernel/usb/device.cpp#L82-L100

bInterfaceClass, bInterfaceSubClassは「Universal Serial Bus Device Class Definition for Audio Devices」を参照とのこと。bInterfaceProtocolは0

![スクリーンショット 2022-05-28 17 08 22](https://user-images.githubusercontent.com/1523308/170817032-98cc0924-7b7d-4db4-88ff-234615b5aa76.png)




```cpp
  usb::ClassDriver* NewClassDriver(usb::Device* dev, const usb::InterfaceDescriptor& if_desc) {
    // bInterfaceClass, bInterfaceSubClass, bInterfaceProtocol
    // 1, 3, 0: usb audio & midi
    // 3, 1, 1: keyboard
    // 3, 1, 2: mouse
    //
    // HID の bInterfaceClass は 3
    // usb midiのbInterfaceClassは1
    // https://wiki.onakasuita.org/pukiwiki/?bInterfaceClass
    // MIDISTREAMINGのsubは3
    // https://wiki.onakasuita.org/pukiwiki/?USB%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA
    //
    if (if_desc.interface_class == 3 &&
        if_desc.interface_sub_class == 1) {  // HID boot interface
      if (if_desc.interface_protocol == 1) {  // keyboard
        Log(kWarn, "maeharin: new HIDKeyboardDriver\n");
        auto keyboard_driver = new usb::HIDKeyboardDriver{dev, if_desc.interface_number};
        if (usb::HIDKeyboardDriver::default_observer) {
          keyboard_driver->SubscribeKeyPush(usb::HIDKeyboardDriver::default_observer);
        }
        return keyboard_driver;
      } else if (if_desc.interface_protocol == 2) {  // mouse
        Log(kWarn, "maeharin: new HIDMouseDriver\n");
        auto mouse_driver = new usb::HIDMouseDriver{dev, if_desc.interface_number};
        if (usb::HIDMouseDriver::default_observer) {
          mouse_driver->SubscribeMouseMove(usb::HIDMouseDriver::default_observer);
        }
        return mouse_driver;
      }
    } else if (if_desc.interface_class == 1 && if_desc.interface_sub_class == 3 && if_desc.interface_protocol == 0) {
      Log(kWarn, "maeharin: new MidiDriver\n");

      // in_packet_sizeって？
        auto midi_driver = new usb::MidiDriver{dev, if_desc.interface_number, 8};
        // if (usb::MidiDriver::default_observer) {
        //   midi_driver->SubscribeMouseMove(usb::MidiDriver::default_observer);
        // }
        return midi_driver;
    }
    return nullptr;
  }
```