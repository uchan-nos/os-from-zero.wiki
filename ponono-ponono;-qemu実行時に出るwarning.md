```
(qemu) qemu-system-x86_64: warning: TCG doesn't support requested feature: CPUID.01H:ECX.vmx [bit 5]
```

この警告メッセージ、調べたらqemuの実行パラメータに-machine ubuntuを追加すると良いみたいなのをQ&Aサイトで見かけて、試したけど変化なし。そして、更に調べてみるとどうやらCPUがAMD Ryzenだと出る警告っぽい。Ryzenがリリースされてから時間が経ってるんだから、それぐらい対応してほしいなぁと思いつつも、Q&Aサイトで見られるようなこの警告が出た後にqemuがフリーズするというようなことはなく、ちゃんとQEMU monitorにも入力できるので、実質、実害はないかな。  
