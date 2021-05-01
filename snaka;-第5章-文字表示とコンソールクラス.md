[環境](https://github.com/uchan-nos/os-from-zero/wiki/snaka%3B-home#%E7%92%B0%E5%A2%83)


`osbook_day05a` の実行結果

<img src=https://i.gyazo.com/a24c47c73347217f01299554e01cad12.png width=400>

`objcopy` のオプション

```
$ objcopy -I binary -O elf64-x86-64 -B i386:x86-64 hankaku.bin hankaku.o

[-I bfdname|--input-target=bfdname]
    Consider the source file's object format to be bfdname, rather than attempting to deduce it.

[-O bfdname|--output-target=bfdname]
     Write the output file using the object format bfdname.

[-B bfdarch|--binary-architecture=bfdarch]
     Useful when transforming a architecture-less input file into an object file.  In this case the output architecture can be set to bfdarch.
     This option will be ignored if the input file has a known bfdarch.  You can access this binary data inside a program by referencing the
     special symbols that are created by the conversion process.  These symbols are called _binary_objfile_start, _binary_objfile_end and
     _binary_objfile_size.  e.g. you can transform a picture file into an object file and then access it in your code using these symbols.
```

`osbook_day05c` の実行結果

<img src=https://i.gyazo.com/e51a07fc834edfb8ff5d93314e2521d5.png width=400>

`osbook_day05d` の実行結果

<img src=https://i.gyazo.com/42cdca477bade9025b8b9b2a79f1033c.png width=400>

`osbook_day05e` の実行結果

<img src=https://i.gyazo.com/64ecb988ee4cd35dae9ca0c5de8b83a8.png width=400>
