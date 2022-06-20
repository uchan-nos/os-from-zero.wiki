## osbook_day18b〜

```
$ cd $HOME/workspace/mikanos
# 引数にrunをつけるとビルドしたあとでQEMUを起動する
$ ./build.sh run

# ブートローダ側のビルドが必要な場合、別ターミナルで以下を実行してブートローダを最新に更新してから上記コマンド実行
$ cd $HOME/edk2
$ build
```