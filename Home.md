『ゼロからの OS 自作入門』サポート WiKi です。

サポートサイト全体の利用方法はこちら https://zero.osdev.jp/

## 個人ページ

読者の方は 1 人 1 つのメインページと、無制限のサブページを作れます。自己紹介などを載せたページを作って、ここにリンクを追記してください。

<!-- 個人ページのリンクの作り方
個人ページのメインページ名は `名前; home` としてください。
GitHub Wiki の仕様で、半角空白は自動的に「-」に変換されますから、
リンクを `[[名前|名前;-home]]` とするとうまくいきます。

サブページは `名前; タイトル` としてください。例：「uchan; 読書記録 1章」
サブページはここではなく、個人のメインページからリンクしてください。

名前の後の「;」はセミコロンです。
コロン「:」にしてしまうと、このWikiデータをWindowsにダウンロード（git clone）
することに支障が出ます。Windowsでは「:」をファイル名として使えないからです。
-->

- [[uchan|uchan;-home]]
- [[mratassyu|mratassyu;-home]]
- [[zulinx86|zulinx86;-home]]
- [[Sorakime|Sorakime; Home]]
- [[Gorira-Tatsu|Gorira-Tatsu;-home]]
- [[kaz399|kaz399;-home]]
- [[HonokaNo|HonokaNo; home]]
- [[0918nobita|0918nobita; Home]]
- [[rocasfero|rocasfero;-home]]
- [[snaka|snaka;-home]]
- [[ponono-ponono|ponono-ponono;-home]]
- [[rkarsnk|カナやんのページ]]
- [[rintositenaioda|rintositenaioda;-home]]
- [[PG_MANA|PG_MANA;-home]]
- [[maeharin|maeharin;-home]]
- [[three|three]]
- [[roiroi140|roiroi140;-home]]
- [[uyuki234|uyuki234;-home]]
- [[shizu-r|shizu-r;-home]]
## FAQ

[よくある質問と回答はこちら](https://zero.osdev.jp/faq.html)

## 何が分からないか分からないときの質問の仕方

これについて良い記事があったのでリンクを張っておきます。  
[大学の恩師に教わった、「なにがわからないか、わからない」ときの質問のしかた。
](https://blog.tinect.jp/?p=68951)  

「分からない」と言えることは素晴らしいことです。恥ずかしさやプライドが邪魔して、意外となかなか「分からないこと」を表明するのは難しいです。

それに加えて、良い質問の仕方を知っていると、効果的に「分からない」を「分かった」に変えられます。

**一般的な良い質問の書き方** については [技術系メーリングリストで質問するときのパターン・ランゲージ
](https://www.hyuki.com/writing/techask.html)  が参考になります。

## これだけは知っておきたい Linux コマンド

本書で Linux を初めて触る、という方向けに、本書で多用するコマンドについてさくっと解説します。
[これだけは知っておきたい Linux コマンド](./Basic-Linux-Commands)

## いろんな環境でビルド、実行する方法に関するリンク集

※注意：ここにリンクしてある記事は、必ずしも同様の環境すべてで上手くいく保証はありません。また、本書の最後まで対応しているとも限りません。あくまで参考としてお読みください。（記事を新たに書いた方、発見した方は、勝手に行を増やしてリンクを追加して OK です）

| 開発環境 | 主な開発ツール | 記事へのリンク |
|---------|---------------|---------------|
| macOS BigSur, Intel Mac/Apple Silicon Mac | LLVM, Nasm | [Mac で始める「ゼロからのOS自作入門」](https://qiita.com/yamoridon/items/4905765cc6e4f320c9b5) |
| Docker (Windows, macOS, Linux) | | <ul><li>[Docker ではじめる "ゼロからのOS自作入門"](https://zenn.dev/sarisia/articles/6b57ea835344b6)<li> [sarisia/mikanos-docker: Docker Image for developing MikanOS](https://github.com/sarisia/mikanos-docker)</ul> |
| Target:AArch64<br>WSL2 (Ubuntu 20.04) | clang, aarch64-linux-gnu-gcc, musl libc | [AArch64向けの環境構築手順](https://github.com/uchan-nos/os-from-zero/wiki/kaz399;-AArch64%E5%90%91%E3%81%91%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E6%89%8B%E9%A0%86)
| iPad + Raxpberry Pi4 (headless) | （本の内容）+ VNCによる画面転送 | [パソコンを持っていない私が「ゼロからのOS自作入門」した](https://full-stuck-engineer.dev/osbook-start/) |
| Webブラウザ | GitHub Codespaces + VNC | [ブラウザだけでOS自作入門しよう](https://zenn.dev/sarisia/articles/8dbe4fe2f1c656) |
| Linux + zsh | clang, ld | [zsh上でコンパイル&リンクする方法(osbook_day03c)](https://github.com/uchan-nos/os-from-zero/wiki/ponono-ponono;-%E3%82%B7%E3%82%A7%E3%83%AB%E3%81%ABZSH%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88%E3%81%AE%E3%83%9D%E3%82%A4%E3%83%B3%E3%83%88-(osbook_day03c)) |
| x86-64   | Rust         | MikanOS の Rust 移植 [Mandarin OS](https://github.com/algon-320/mandarin) は USB ドライバも Rust に移植している |
| x86-64   | Rust         | MikanOS の Rust 移植 [sabios](https://github.com/gifnksm/sabios) 解説記事→ [ゼロからのOS自作入門 カテゴリーの記事一覧 - gifnksmの雑多なメモ](http://gifnksmasdlknhuifibo.hatenablog.jp/archive/category/%E3%82%BC%E3%83%AD%E3%81%8B%E3%82%89%E3%81%AEOS%E8%87%AA%E4%BD%9C%E5%85%A5%E9%96%80) |
| Linux | make (Makefile) | [buildenv.shやqemuの実行を取り込んだMakefile](https://github.com/uchan-nos/os-from-zero/wiki/ponono-ponono;-buildenv.sh%E3%82%84qemu%E3%81%AE%E5%AE%9F%E8%A1%8C%E3%82%92%E5%8F%96%E3%82%8A%E8%BE%BC%E3%82%93%E3%81%A0Makefile) |

## Debugに関する参考情報

| 開発環境 | 主な開発ツール | 記事へのリンク |
|---------|---------------|---------------|
|Ubuntu 20.04 x86_64| LLVM10 | [GDBでEFIアプリケーションをデバッグする](https://github.com/rkarsnk/SaintOS/blob/main/docs/HOW_TO_DEBUG.md)