# 紹介

IO_Zlib は、zlib 形式 (RFC 1950) と、その中身の deflate 形式 (RFC 1951) を PHP だけで分解するライブラリです。
zlib ヘッダと deflate のブロックを読み (`parse()`)、ハフマン符号を解いたリテラルや長さ・距離の列を 1 つずつ表示し (`dump()`)、元のデータに戻します (`inflate()`)。符号ごとに、zlib データの中のバイト位置とビット位置を持つので、圧縮データの中身を調べるのに向いています。
圧縮 (`deflate()`) は無圧縮のブロック (BTYPE 0) しか作れません。速さが要るときは PHP の zlib 関数 (`gzuncompress()` など) を使ってください。
ビット単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.6 以降と IO_Bit (`^4.0`) が必要です。

```
% composer require yoya/io_zlib
```

include_path に置く場合は、IO_Bit と一緒に `IO/` を置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_Zlib.git
% php -d include_path=.:IO_Bit:IO_Zlib IO_Zlib/sample/zlibdump.php input.zlib
```

## できること

- zlib ヘッダ (CMF, FLG, FDICT のときの DICTID) と末尾の ADLER32 を読む
- deflate の 3 種類のブロック (BTYPE 0: 無圧縮、1: 固定ハフマン、2: 動的ハフマン) を読み、リテラル・長さと距離・ブロックの終わりを、符号の位置 (バイトとビット) と長さ (ビット) 付きで配列にする
- 符号の列を 1 行ずつ表示する (`sample/zlibdump.php`)。`-h` で、ヘッダ・各ブロック・ADLER32 のバイト列も 16 進で出す
- parse した構造を書き出す (`build()`、`sample/zlibrebuild.php`)。編集しなければ入力と同じバイト列になる。符号の値や無圧縮ブロックの中身を書き換えて書き出せる
- 伸長する (`inflate()`、`sample/zlibinflate.php`)。結果は PHP の `gzuncompress()` と突き合わせてテストしている
- 無圧縮の zlib データを作る (`deflate()`、`sample/zlibdeflate.php`)。`gzuncompress()` で戻せる
- zlib ヘッダの無い deflate データ (`gzdeflate()` の形) を `IO_Zlib_Deflate` で扱う
- 別のデータの途中にある zlib データを、位置を指定して読む (`parse($data, $offset)`)

## できないこと

- 圧縮 (ハフマン符号や長さ・距離を使った圧縮)。`build()` も圧縮し直さず、parse した符号を書き直すだけ
- ADLER32, FCHECK, NLEN の検査 (読むだけ)
- プリセット辞書を使うデータの伸長 (DICTID は読むが、辞書を参照すると Exception)
- gzip 形式 (RFC 1952) のヘッダ

ほかの制限は [[設計|Design]] の「既知の制限」にあります。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_Zlib/wiki/Design) | クラスの構成、`compressed_data` の形、parse・inflate・build の流れ、ハフマン表の作り方、エラーの扱い、既知の制限 |
| [利用方](https://github.com/yoya/IO_Zlib/wiki/Usage) | 構造の表示 (`-h`)・伸長・ADLER32 の確認・符号の統計・書き換えて書き出す・無圧縮データの作成・deflate データを扱うコード例 |
| [機能](https://github.com/yoya/IO_Zlib/wiki/API) | 公開メソッドとプロパティ (`build()`, `dump()` の 16 進ダンプを含む)、サンプルスクリプトの一覧 |
| [zlib 形式](https://github.com/yoya/IO_Zlib/wiki/Format) | zlib と deflate の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_PNG](https://github.com/yoya/IO_PNG/wiki) | PNG の IDAT は zlib 形式 |
| [IO_Zip](https://github.com/yoya/IO_Zip/wiki) | ZIP の圧縮方式 8 は deflate |
| [IO_SWF](https://github.com/yoya/IO_SWF/wiki) | CWS 形式の SWF は本体が zlib で圧縮されている |

IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は vendor/ (composer install) か include_path から読みます。RFC から 1 ビットずつ組み立てた `tests/data/` の合成データ (`tests/data/make.php` で作り直せる) と、PHP の zlib 関数の結果を使います。失敗すると終了コード 1 を返します。
