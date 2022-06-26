## osbook_day05d〜

```
$ cd $HOME/workspace/mikanos/kernel
$ source $HOME/osbook/devenv/buildenv.sh
$ make
```

```
$ cd $HOME/edk2
$ source edksetup.sh
$ build
$ $HOME/osbook/devenv/run_qemu.sh Build/MikanLoaderX64/DEBUG_CLANG38/X64/Loader.efi $HOME/workspace/mikanos/kernel/kernel.elf 
```

## osbook_day18b〜

```
$ cd $HOME/workspace/mikanos
# 引数にrunをつけるとビルドしたあとでQEMUを起動する
$ ./build.sh run
```

## osbook_day25a〜

```
$ cd $HOME/workspace/mikanos
$ APPS_DIR=apps ./build.sh run
```

## osbook_day28b〜

```
$ cd $HOME/workspace/mikanos
$ APPS_DIR=apps RESOURCE_DIR=resource ./build.sh run
```


## 補足

```
# ブートローダ側のビルドが必要な場合、別ターミナルで以下を実行してブートローダを最新に更新する
$ cd $HOME/edk2
$ build
```