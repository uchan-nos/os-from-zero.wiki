[[home|snaka;-home]]

## `Unable init server` と出て QEMU が起動しない

### 症状

Windows を再起動したら起動しなくなった
再起動前は普通に起動していた

(エラーメッセージ詳細)

```
Unable to init server: Could not connect: Connection refused
QEMU 4.2.1 monitor - type 'help' for more information
(qemu) gtk initialization failed
```

### DISPLAY 環境変数が未設定だった

`.profile` が読み込まれていなくて､ `DISPLAY` 環境変数が未設定の状態だった

```
source ~/.profile
```

を実行したら QEMU が動くようになった｡

