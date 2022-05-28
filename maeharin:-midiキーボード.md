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