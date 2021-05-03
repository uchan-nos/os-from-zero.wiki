[[home|snaka;-home]]

## 症状

Windows 再起動後、 `make` を実行すると、以下のように 標準ライブラリが見つからずにエラーとなる｡
再起動前は問題なかった｡

```
main.cpp:7:10: fatal error: 'cstdint' file not found
#include <cstdint>
         ^~~~~~~~~
1 error generated.
make: *** [Makefile:29: main.o] エラー 1
```

## 原因

以下を実行していなかった｡

```
source ~/osbook/devenv/buildenv.sh
```

