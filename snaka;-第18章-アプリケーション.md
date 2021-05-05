[[home|snaka;-home]]

[<img src=https://i.gyazo.com/fff27e814f4b1377773bdb212e035462.jpg width=400>](https://i.gyazo.com/fff27e814f4b1377773bdb212e035462.jpg)

`osbook_day18a` の実行結果 (catコマンドでファイルの中身をターミナルに出力してみた)

[<img src=https://i.gyazo.com/4614f2d8341872bb743e857bf28229fc.png width=400>](https://i.gyazo.com/4614f2d8341872bb743e857bf28229fc.png)

ビルド方法の変更

```
$ source ~/.profile
$ source ~/osbook/devenv/buildenv.sh
$ cd ~/workspace/mikanos

# カーネルとアプリケーションの make と QEMU の起動まで
$ ./build.sh run
```