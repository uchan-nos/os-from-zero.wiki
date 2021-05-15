ほのかのです。
自作OSにはまって早数年。
みかん本読みつつ自作のOSをちまちま製作中。
私のサブページに限っては、ライセンスは完全フリーです。
もちろん責任は負いませんが。

# 今までの記事
[ACPI電断処理適当まとめ書き](HonokaNo;-ACPI電断処理適当まとめ書き)

# Links
[Twitter](https://twitter.com/Unk_nowned)<br>
[はりぼて改造したやつ(いろいろあってビルドするには修正必須)](https://github.com/HonokaNo/NNOS)

# 雑記
mikanosをすぐ開発再開するためのシェルファイル
___
cd edk2/<br>
source edksetup.sh<br>
cd ..<br>
cd osbook/devenv/<br>
source buildenv.sh<br>
cd ../../<br>
cd mikanos/<br>
clear<br>
___
これをmikanos.shとでもしておいて
source mikanos.sh
とすればいつでも開発が再開できる!

コードの変更点をブラウザで<br>
github.com/uchan-nos/mikanos/compare/ブランチ1...ブランチ2
