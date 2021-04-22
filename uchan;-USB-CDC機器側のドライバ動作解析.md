[[親記事|uchan;-MikanOSにUSB-CDCドライバを追加してシリアル通信]]

USB ドライバからデバイスへのデータ送信の方が、データ受信より作りやすいと思います。そのため、次の目標は実験機器に向けてデータを送信することとします。

それを達成するためには、まず実験機器のデータ受信部の処理を学ぶのが近道です。実験機器に書き込んであるプログラムは「Microchip 提供の CDC サンプル」ですから、そのソースコードを読みます。データ受信部分の処理は次のようになっていました。サンプルコードから今回の説明に不要な箇所を削除し、少し整形しました。

<details><summary>ソースコードの著作権表記</summary>

    Copyright 2016 Microchip Technology Inc. (www.microchip.com)
    
    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at
    
        http://www.apache.org/licenses/LICENSE-2.0
    
    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
    
    To request to license the code under the MLA license (www.microchip.com/mla_license), 
    please contact mla_licensing@microchip.com

</details>

```c++
void APP_DeviceCDCBasicDemoTasks() {
    if( USBGetDeviceState() < CONFIGURED_STATE ) {
        return;
    }
    if( USBIsDeviceSuspended()== true ) {
        return;
    }
    if(BUTTON_IsPressed(BUTTON_DEVICE_CDC_BASIC_DEMO) == true) {
        if(buttonPressed == false) {
            if(mUSBUSARTIsTxTrfReady() == true) {
                putrsUSBUSART(buttonMessage);
                buttonPressed = true;
            }
        }
    } else {
        buttonPressed = false;
    }

    LED_On(LED_D2); // uchan により追加

    if( USBUSARTIsTxTrfReady() == true) {
        LED_On(LED_D3); // uchan により追加

        uint8_t i;
        uint8_t numBytesRead;

        numBytesRead = getsUSBUSART(readBuffer, sizeof(readBuffer));

        for(i=0; i<numBytesRead; i++) {
            switch(readBuffer[i]) {
                case 0x0A:
                case 0x0D:
                    writeBuffer[i] = readBuffer[i];
                    break;

                case '1': // uchan により追加
                    LED_On(LED_D4);
                    writeBuffer[i] = '1';
                    break;
                case '2': // uchan により追加
                    LED_Off(LED_D4);
                    writeBuffer[i] = '2';
                    break;

                default:
                    writeBuffer[i] = readBuffer[i] + 1;
                    break;
            }
        }

        if(numBytesRead > 0) {
            putUSBUSART(writeBuffer,numBytesRead);
        }
        LED_Off(LED_D3); // uchan により追加
    }

    LED_Off(LED_D2); // uchan により追加
    CDCTxService();
}
```

先頭 2 つの if 文では USB の状態をチェックしているようです。チェックに合格したことが分かるように `LED_On(LED_D2)` を加え、光り続けることが無いように、関数を抜ける直前に `LED_Off(LED_D2)` も実行します。USB が期待通り設定された状態でこの関数が定期的に呼ばれれば、LED2 が（少し暗く）光るはずです。

3 つ目の if 文でチェックしている条件 `USBUSARTIsTxTrfReady() == true` の具体的な中身はよく分かりませんが、名前から推測すると、デバイス→ホスト方向の通信が準備完了した、というような意味でしょうか？この条件が成り立つと、以降のデータの受信処理が行われます。この条件が成り立っている場合に LED3 が光るようにしました。

Linux から実験機器に対して通信テストをすると LED2/3 が薄く点灯し、コマンド 1/2 を送信すると LED4 が点灯/消灯することが確認できました。一方、試験的に MikanOS の USB ドライバを改造して送信テストをしてみたところ、LED3 が光らず、当然 LED4 の制御もできませんでした。この差を紐解くために、`USBUSARTIsTxTrfReady() == true` という条件式の意味を探ることにします。

## 謎の条件式の意味

条件式を理解するには `USBUSARTIsTxTrfReady()` の実装を見る必要があります。これは usb_device_cdc.h で次のように定義される関数マクロです。

```c++
#define USBUSARTIsTxTrfReady()      (cdc_trf_state == CDC_TX_READY)
```

グローバル変数 `cdc_trf_state` が `CDC_TX_READY` であるときに真となります。MikanOS でのテストで LED3 が光らないということは、if 文に到達した時点で、変数の値が `CDC_TX_READY` ではなくなっているということです。このグローバル変数が変更される部分を探しました。

```c++
void CDCInitEP(void)
{
    ≪中略≫
    cdc_trf_state = CDC_TX_READY;
}//end CDCInitEP
```

これは CDC ドライバの初期化過程で呼び出される関数だそうです。定常的な動作には関係なさそうですね。 `cdc_trf_state` はここで `CDC_TX_READY` に初期化されるため、この後のどこかで異なる値に再設定されている、ということが分かります。

```c++
#define mUSBUSARTTxRam(pData,len)   \
{                                   \
    pCDCSrc.bRam = pData;           \
    cdc_tx_len = len;               \
    cdc_mem_type = USB_EP0_RAM;     \
    cdc_trf_state = CDC_TX_BUSY;    \
}
```

```c++
#define mUSBUSARTTxRom(pData,len)   \
{                                   \
    pCDCSrc.bRom = pData;           \
    cdc_tx_len = len;               \
    cdc_mem_type = USB_EP0_ROM;     \
    cdc_trf_state = CDC_TX_BUSY;    \
}
```

これら 2 つの関数マクロは RAM 上または ROM 上のバイト列を送出するための関数マクロです。前者は `void putUSBUSART(uint8_t *data, uint8_t length)` と `void putsUSBUSART(char *data)` から呼ばれます。後者は `void putrsUSBUSART(const char *data)` から呼ばれます。PIC マイコンは RAM と ROM のアドレス空間が分かれている（ハーバードアーキテクチャ）ため、このようにそれぞれ別の関数になっているわけです。

いずれの関数でも `cdc_trf_state` を `CDC_TX_BUSY` に更新します。ということは、これらの関数がコマンド 1/2 の受信の前に呼ばれていると、MikanOS からのデータが受信できない原因になるかもしれませんね。`APP_DeviceCDCBasicDemoTasks()` の中の `putrsUSBUSART(buttonMessage);` という処理が怪しいです。これを頭の片隅に起きつつ、先に `CDC_TX_BUSY` から `CDC_TX_READY` へと復帰させる処理を特定しようと思います。

`cdc_trf_state` を変更している箇所で残るは 2 つの関数だけです。

```c++
bool USBCDCEventHandler(USB_EVENT event, void *pdata, uint16_t size) {
    switch( (uint16_t)event ) {
        case EVENT_TRANSFER_TERMINATED:
            if(pdata == CDCDataOutHandle) {
                CDCDataOutHandle = USBRxOnePacket(CDC_DATA_EP,(uint8_t*)&cdc_data_rx,sizeof(cdc_data_rx));
            } if(pdata == CDCDataInHandle) {
                cdc_trf_state = CDC_TX_READY;
                cdc_tx_len = 0;
            }
            break;
        default:
            return false;
    }
    return true;
}
```

`USBCDCEventHandler()` は、関数のドキュメントを読む限り、CDC クラスが処理すべきイベントが発生したら呼ばれるようです。ただ、いくら検索しても呼び出している箇所が見つからないので、もしかしたら Microchip のサンプル（CDC Basic）では全く呼ばれないのかもしれません。

次は `CDCTxService()` です。この関数は `APP_DeviceCDCBasicDemoTasks()` の最後に呼び出されます。したがって、定期的に実行される関数です。

```c++
void CDCTxService(void) {
    uint8_t byte_to_send;
    uint8_t i;

    USBMaskInterrupts();
    CDCNotificationHandler();

    if(USBHandleBusy(CDCDataInHandle)) {
        USBUnmaskInterrupts();
        return;
    }
    if(cdc_trf_state == CDC_TX_COMPLETING)
        cdc_trf_state = CDC_TX_READY;

    if(cdc_trf_state == CDC_TX_READY) {
        USBUnmaskInterrupts();
        return;
    }

    if(cdc_trf_state == CDC_TX_BUSY_ZLP) {
        CDCDataInHandle = USBTxOnePacket(CDC_DATA_EP,NULL,0);
        cdc_trf_state = CDC_TX_COMPLETING;
    } else if(cdc_trf_state == CDC_TX_BUSY) {
        if(cdc_tx_len > sizeof(cdc_data_tx))
            byte_to_send = sizeof(cdc_data_tx);
        else
            byte_to_send = cdc_tx_len;
        cdc_tx_len = cdc_tx_len - byte_to_send;

        ≪中略≫

        if(cdc_tx_len == 0) {
            if(byte_to_send == CDC_DATA_IN_EP_SIZE)
                cdc_trf_state = CDC_TX_BUSY_ZLP;
            else
                cdc_trf_state = CDC_TX_COMPLETING;
        }//end if(cdc_tx_len...)
        CDCDataInHandle = USBTxOnePacket(CDC_DATA_EP,(uint8_t*)&cdc_data_tx,byte_to_send);

    }//end if(cdc_tx_sate == CDC_TX_BUSY)

    USBUnmaskInterrupts();
}//end CDCTxService
```

`cdc_trf_state` が更新される流れを注意深く見ると、この関数が何回か呼ばれると必ず `CDC_TX_COMPLETING` を経て `CDC_TX_READY` にたどり着くように見えます。しかし現実はそうなっていないわけです。1 つの仮説は `USBHandleBusy(CDCDataInHandle)` が真であり続けているのではないか、という仮説が立ちます。

## 受信処理を追加する

今発生している問題を整理すると次の通りです。

- MikanOS で Bulk Out 転送を用いたテスト送信が上手くいかない。
    - LED4 が On/Off しない。
    - LED3 も光らない（Linux での実験では光る）。
- LED3 が光らないのは `USBUSARTIsTxTrfReady() == true` が偽であるため。
- `USBUSARTIsTxTrfReady()` が `true` を返すためには `cdc_trf_state` が `CDC_TX_READY` でなければならない。
- `CDCTxService()` を何回か呼べば `cdc_trf_state` が `CDC_TX_READY` に更新されるはずだが、現実はそうではない。
- ということは `USBHandleBusy(CDCDataInHandle)` が常に真でありつづけているのではないか。

`USBHandleBusy(CDCDataInHandle)` の実装は PIC マイコンの USB ハードウェアに関して詳しくならないと理解できそうもありません。ただ、変数名から考えると、DataIn、すなわちデバイス→ホスト方向の通信が処理中の場合に busy であると判定されるのだろうと推測されます。`CDCTxService()` の中から呼ばれていることとも符合します。

ということで、試験的に受信処理（Bulk In）を毎回実行するようにしてみたところ、LED3 が点灯し、LED4 の On/Off を制御できるようになりました。