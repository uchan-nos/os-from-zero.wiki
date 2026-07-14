# 読書記録
## 付録A
https://github.com/uchan-nos/mikanos-build に開発環境構築の方法が書いてあるようだ。やってみよう。
ダメだ。Ansible-playbookが成功しない→調べたらPythonが原因らしい。ymlからPythonの行消すぞ
→動かん...少しサポートサイト見たら有志が作成したDockerイメージがあるらしい。入れてみるか
→成功。うまいこと開発環境構築できた。Dockerは正義。
## 1.1
バイナリ手書きするの面倒。開発環境のところにuchan様が作成したバイナリファイルがあるからそれを使う。
USBメモリに書き込んでみる。そういえばUSBメモリ1つしか無い。仕方ないから実機実行は諦めてQEMUとやらで実行してみよう。Dockerでも動くか不安。
→動いた。Ubuntu26.04でX11廃止になったらしいから動くか心配だったが無事動いた。
## 1.9
$HOME/osbook/day01/cにあるhello.cを利用する。hello.cをClangとLLDでコンパイル＆リンクする。リンクして生成されたhello.efiをrun_qemu.shで実行する。
→無事にHello Worldが表示された。試しにhello.c内の「Hello World」を「Hello shizu」に改変しコンパイル&リンクし実行してみたらちゃんとHello shizuが表示された。
## 1章での知見
・最初の手書きバイナリは16進で書かれていて内容は文字列を画面に表示するための機械語命令、文字列「Hello, world!」、そしてメタデータと呼ばれるデータ本体を説明するための付加情報が含まれている。
・CPUがBOOTX64.EFIの内容を直接読んでHello Worldを表示したのではなくUEFI BIOSがBOOTX64.EFIの内容を読みそれを実行している。
・PCを起動した後、CPUがBIOSに格納されている機械語命令を実行する。その機械語命令の中にはPCの初期化の後ストレージを探索する仕様になっており、探索中にEFI/BOOT/BOOTX64.EFIを発見したらその時点でBIOSの実行を中止しBOOTX64.EFIの内容を実行する。
C言語をコンパイルする際に指定するオプション、「-target x86_64-pc-win32-coff」は、リンクの際にリンカが要求するファイル形式に合わせるためのもの。
同じくリンクする際に指定するオプション、「/subsystem:efi_application」は、Windows用のPEファイルとUEFI用のPEファイルの違いを考慮してUEFI用のPEファイルを生成してくれるオプション。