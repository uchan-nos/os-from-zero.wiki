```
(qemu) qemu-system-x86_64: warning: TCG doesn't support requested feature: CPUID.01H:ECX.vmx [bit 5]
```

         この警告メッセージ、調べたらqemuの実行パラメータに-machine ubuntuを  
         追加すると良いみたいなのをQ&Aサイトで見かけて、試したけど変化なし。  
         そして、更に調べてみるとどうやらCPUがRyzenだと出る警告っぽい。Ryzenが  
         リリースされてから時間が経ってるんだから、それぐらい対応してほしいなぁと  
         思いつつも、Q&Aサイトで見られるようなこの警告が出た後にqemuがフリーズすると  
         いうようなことはなく、ちゃんとQEMU monitorにも入力できるので、実質、  
         実害はないかな。  
