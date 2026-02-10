コマンドを実行するのがめんどくさいので作りました
```
#!/bin/bash

if [ $# -ne 3 ]; then
  echo "Usage: $0 <usb_partition> <efi_file_path> <kernel_file_path>"
  echo "Example: $0 sdc1 /home/user/BOOTX64.EFI /home/user/kernel.elf"
  exit 1
fi

DEV="/dev/$1"
EFI_FILE="$2"
KERNEL_FILE="$3"

MNT="/mnt/usbmem"

if [ ! -b "$DEV" ]; then
  echo "Error: $DEV does not exist"
  exit 1
fi

if [ ! -f "$EFI_FILE" ]; then
  echo "Error: EFI file not found: $EFI_FILE"
  exit 1
fi

if [ ! -f "$KERNEL_FILE" ]; then
  echo "Error: Kernel file not found: $KERNEL_FILE"
  exit 1
fi

set -e

sudo umount "$DEV" 2>/dev/null || true
sudo mkfs.fat "$DEV"
sudo mkdir -p "$MNT"
sudo mount "$DEV" "$MNT"
sudo mkdir -p "$MNT/EFI/BOOT"
sudo cp "$EFI_FILE" "$MNT/EFI/BOOT/BOOTX64.EFI"
sudo cp "$KERNEL_FILE" "$MNT"

sync
sudo umount "$MNT"
```