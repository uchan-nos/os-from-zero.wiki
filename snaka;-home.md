## 自己紹介

- [Twitter (snaka)](https://twitter.com/snaka)
- [Github (snaka)](https://github.com/snaka)

## 環境

- 開発環境: Windows10 WSL2 (Ubuntu-20.04)
- テスト環境: QEMU 

## 準備

前提

- WSL2 の環境は用意済み
- X Server (VcXsrv) インストール済み

### ディレクトリ構成

```
$HOME/edk2
$HOME/osbook
$HOME/workspace/mikanos
```

### X Server 起動

<details>

XLaunch を実行

<img src=https://i.gyazo.com/b150ad26165266c04180827aca9c5aae.png width=400>

"start no client" を選択

<img src=https://i.gyazo.com/dee4957b7ea04fac6961be46b31047c8.png width=400>

"Disable access control" を選択

<img src=https://i.gyazo.com/2606000be5ec24c3c9c768dffc8b3b69.png width=400>

</details>

## 読書記録

- [x] 第1章 PC の仕組みとハローワールド
- [x] [[第2章 EDKⅡ 入門とメモリマップ|snaka; 第2章 EDKⅡ 入門とメモリマップ]]
  - <details>

    ブートローダのビルド

    ```bash
    $ cd ~/edk2
    $ source ~/.profile
    $ source edksetup.sh
    $ build
    ```

    QEMU で実行
    ```bash
    $ ~/osbook/devenv/run_qemu.sh Build/MikanLoaderX64/DEBUG_CLANG38/X64/Loader.efi   ~/workspece/mikanos/kernel/kernel.elf
    ```

    </details>
- [x] [[第3章 画面表示の練習とブートローダ|snaka; 第3章 画面表示の練習とブートローダ]]
  - <details>

    kernel のビルド
    ```bash
    $ cd ~/workspace/mikanos/kernel
    $ source ~/osbook/devenv/buildenv.sh
    $ make
    ```

    </details>
- [x] [[第4章 ピクセル描画とmake入門|snaka; 第4章 ピクセル描画とmake入門|]]
- [x] [[第5章 文字表示とコンソールクラス|snaka; 第5章 文字表示とコンソールクラス]]
- [x] [[第6章 マウス入力とPCI|snaka; 第6章 マウス入力とPCI]]
- [x] [[第7章 割り込みとFIFO|snaka; 第7章 割り込みとFIFO]]
- [x] [[第8章 メモリ管理|snaka; 第8章 メモリ管理]]
- [x] [[第9章 重ね合わせ処理|snaka; 第9章 重ね合わせ処理]]
- [x] [[第10章 ウィンドウ|snaka; 第10章 ウィンドウ]]
- [x] [[第11章 タイマとACPI|snaka; 第11章 タイマとACPI]]
- [x] [[第12章 キー入力|snaka; 第12章 キー入力]]
- [x] [[第13章 マルチタスク(1)|snaka; 第13章 マルチタスク(1)]]
- [x] [[第14章 マルチタスク(2)|snaka; マルチタスク(2)]]
- [x] [[第15章 ターミナル|snaka; 第15章 ターミナル]]
- ここまでの整理
  - [[day15 クラス図|snaka; day15-クラス図]]
  - [[day15 シーケンス図 ターミナル起動まで|snaka; day15-シーケンス図-ターミナル起動まで]]
- [x] [[第16章 コマンド|snaka; 第16章 コマンド]]
- [x] [[第17章 ファイルシステム|snaka; 第17章 ファイルシステム]]
- [x] [[第18章 アプリケーション|snaka; 第18章 アプリケーション]]
  - <details>

    kernel とアプリケーションをまとめてビルドし､その結果を QEMU で実行する方法
    ```bash
    $ source ~/.profile
    $ source ~/osbook/devenv/buildenv.sh
    $ cd ~/workspace/mikanos
    
    # カーネルとアプリケーションの make と QEMU の起動まで
    $ ./build.sh run
    ```

    </details>
- [ ] [[第19章 ページング|snaka; 第19章 ページング]]
- [ ] [[第20章 システムコール|snaka; 第20章 システムコール]]
- [ ] 第21章
- [ ] 第22章
- [ ] 第23章
- [ ] 第24章
- [ ] 第25章
- [ ] 第26章
- [ ] 第27章
- [ ] 第28章
- [ ] 第29章
- [ ] 第30章

### ページテンプレート

```md
[[home|snaka;-home]]
```

## Tips

### WSL から Windows のクリップボードにコピー

- 参照: [WSLの標準出力の内容をWindowsのクリップボードに流し込む](https://qiita.com/snaka/items/9e2bebc3bd835540ee7a)

### git diff で差分を見る

｢3.3 初めてのカーネル(`osbook_day03a`)｣ と｢3.4 ブートローダからピウセルを描く(`osbook_day03b`)｣の差分を確認したい場合以下のコマンドで確認できる｡

```
$ git diff osbook_day03a..osbook_day03b
```
<details>
  <summary>実行結果</summary>

```diff
diff --git a/MikanLoaderPkg/Main.c b/MikanLoaderPkg/Main.c
index f7f50be..e214c58 100644
--- a/MikanLoaderPkg/Main.c
+++ b/MikanLoaderPkg/Main.c
@@ -2,6 +2,7 @@
 #include  <Library/UefiLib.h>
 #include  <Library/UefiBootServicesTableLib.h>
 #include  <Library/PrintLib.h>
+#include  <Library/MemoryAllocationLib.h>
 #include  <Protocol/LoadedImage.h>
 #include  <Protocol/SimpleFileSystem.h>
 #include  <Protocol/DiskIo2.h>
@@ -108,6 +109,48 @@ EFI_STATUS OpenRootDir(EFI_HANDLE image_handle, EFI_FILE_PROTOCOL** root) {
   return EFI_SUCCESS;
 }
 
+EFI_STATUS OpenGOP(EFI_HANDLE image_handle,
+                   EFI_GRAPHICS_OUTPUT_PROTOCOL** gop) {
+  UINTN num_gop_handles = 0;
+  EFI_HANDLE* gop_handles = NULL;
+  gBS->LocateHandleBuffer(
+      ByProtocol,
+      &gEfiGraphicsOutputProtocolGuid,
+      NULL,
+      &num_gop_handles,
+      &gop_handles);
+
+  gBS->OpenProtocol(
+      gop_handles[0],
+      &gEfiGraphicsOutputProtocolGuid,
+      (VOID**)gop,
+      image_handle,
+      NULL,
+      EFI_OPEN_PROTOCOL_BY_HANDLE_PROTOCOL);
+
+  FreePool(gop_handles);
+
+  return EFI_SUCCESS;
+}
+
+const CHAR16* GetPixelFormatUnicode(EFI_GRAPHICS_PIXEL_FORMAT fmt) {
+  switch (fmt) {
+    case PixelRedGreenBlueReserved8BitPerColor:
+      return L"PixelRedGreenBlueReserved8BitPerColor";
+    case PixelBlueGreenRedReserved8BitPerColor:
+      return L"PixelBlueGreenRedReserved8BitPerColor";
+    case PixelBitMask:
+      return L"PixelBitMask";
+    case PixelBltOnly:
+      return L"PixelBltOnly";
+    case PixelFormatMax:
+      return L"PixelFormatMax";
+    default:
+      return L"InvalidPixelFormat";
+  }
+}
+
+
 EFI_STATUS EFIAPI UefiMain(
     EFI_HANDLE image_handle,
     EFI_SYSTEM_TABLE* system_table) {
@@ -128,7 +171,25 @@ EFI_STATUS EFIAPI UefiMain(
   SaveMemoryMap(&memmap, memmap_file);
   memmap_file->Close(memmap_file);
 
-  // #@@range_begin(read_kernel)
+  // #@@range_begin(gop)
+  EFI_GRAPHICS_OUTPUT_PROTOCOL* gop;
+  OpenGOP(image_handle, &gop);
+  Print(L"Resolution: %ux%u, Pixel Format: %s, %u pixels/line\n",
+      gop->Mode->Info->HorizontalResolution,
+      gop->Mode->Info->VerticalResolution,
+      GetPixelFormatUnicode(gop->Mode->Info->PixelFormat),
+      gop->Mode->Info->PixelsPerScanLine);
+  Print(L"Frame Buffer: 0x%0lx - 0x%0lx, Size: %lu bytes\n",
+      gop->Mode->FrameBufferBase,
+      gop->Mode->FrameBufferBase + gop->Mode->FrameBufferSize,
+      gop->Mode->FrameBufferSize);
+
+  UINT8* frame_buffer = (UINT8*)gop->Mode->FrameBufferBase;
+  for (UINTN i = 0; i < gop->Mode->FrameBufferSize; ++i) {
+    frame_buffer[i] = 255;
+  }
+  // #@@range_end(gop)
+
   EFI_FILE_PROTOCOL* kernel_file;
   root_dir->Open(
       root_dir, &kernel_file, L"\\kernel.elf",
@@ -149,7 +210,6 @@ EFI_STATUS EFIAPI UefiMain(
       (kernel_file_size + 0xfff) / 0x1000, &kernel_base_addr);
   kernel_file->Read(kernel_file, &kernel_file_size, (VOID*)kernel_base_addr);
   Print(L"Kernel: 0x%0lx (%lu bytes)\n", kernel_base_addr, kernel_file_size);
-  // #@@range_end(read_kernel)
 
   // #@@range_begin(exit_bs)
   EFI_STATUS status;
```

</details>

### 現在 checkout されている tag を調べる

```bash
$ git describe --tags
```

## トラブルシュート

- [[QEMU が起動しない|snaka; QEMU が起動しない]]
- [[make が失敗する|snaka; make が失敗する]]


# 参考文献

- intel 64 and IA-32 Architectures Software Developer' s Manual - 2019 年 Intel Corporation
  - https://software.intel.com/en-us/articles/intel-sdm
