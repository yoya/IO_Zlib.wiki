[[Home]] > [[機能|API]]

# 機能

公開メソッドとプロパティの一覧です。`compressed_data` の形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_Zlib

| メソッド | 内容 |
|---|---|
| `parse($zlibdata, $offset = 0)` | `$offset` から zlib データを読み、`cmf`, `flg`, `dictid`, `deflate`, `adler32` に入れる。戻り値は無い |
| `dump($opts = array())` | ヘッダ (CMF, FLG と各フィールド, DICTID)、deflate の符号の列、ADLER32 を標準出力に表示する。`$opts['hexdump']` が真なら、ヘッダ・各ブロック・ADLER32 の後にそのバイト列の 16 進ダンプを出す |
| `build($opts = array())` | parse した構造を zlib データ (文字列) にして返す。ヘッダ、`deflate->build()`、ADLER32 の順。DICTID は FLG の FDICT が 1 のときだけ書き、`dictid` が `null` なら `Exception`。ADLER32 は `adler32` の値のまま (計算し直さない)。`null` なら書かない。parse 前は `Exception("build: not parsed")` |
| `inflate($zlibdata)` | 位置 0 から `parse()` して、伸長したデータを返す |
| `deflate($data)` | 無圧縮のブロックで zlib データを作って返す (ヘッダ `78 01`、末尾に ADLER32) |
| `adler32($data)` | `$data` の ADLER-32 を計算して返す (整数) |

| プロパティ | 内容 |
|---|---|
| `cmf`, `flg` | ヘッダの 2 バイト (整数) |
| `dictid` | FDICT のときの DICTID。無ければ `null` |
| `deflate` | `IO_Zlib_Deflate` のオブジェクト |
| `adler32` | 読んだ ADLER32 (整数)。末尾に 4 バイト無ければ `null`。メソッド `adler32()` とは別物 |

定数 `MOD_ADLER` (65521) を `define()` で定義します。

## IO_Zlib_Deflate

| メソッド | 内容 |
|---|---|
| `parse($deflatedata, $offset)` | `$offset` から deflate のブロックを最後 (BFINAL) まで読み、`compressed_data` に入れる。deflate データの長さ (バイト。最後のバイトの途中で終わっても 1 バイトと数える) を返す |
| `dump($opts = array())` | ブロックと符号の列を標準出力に表示する。`$opts['hexdump']` が真なら、ブロックごとに、そのビットがかかるバイトすべての 16 進ダンプを出す |
| `build($opts = array())` | parse したブロックをビット単位でそのまま書き直した deflate データを返す (下記) |
| `inflate($deflatedata)` | 伸長したデータを返す。parse していないとき、または `$deflatedata` が前に parse したデータと違うときは、`$deflatedata` を位置 0 から parse し直す。同じデータなら parse し直さず、parse したときの位置と `compressed_data` の書き換えを使う |
| `deflate($data)` | 無圧縮のブロック (65535 バイトずつ) で deflate データを作って返す |

| プロパティ | 内容 |
|---|---|
| `compressed_data` | ブロックの配列。parse 前は `null` |
| `IO_Zlib_Deflate::$lzss_length_table` | 長さの符号 (257〜285) の基準値 |
| `IO_Zlib_Deflate::$lzss_distance_table` | 距離の符号 (0〜29) の基準値 |

parse は `dump()` の 16 進ダンプと `build()` のために、`compressed_data` とは別のプロパティに情報を残します (`IO_Zlib` の `_zlibdata`, `_header_offset`, `_adler32_offset`、`IO_Zlib_Deflate` の `_deflatedata`, `_blocks`, `_final_padding`, `_final_padding_bits`)。`_blocks` は `compressed_data` と同じ添字で、ブロックのビット範囲、無圧縮ブロックの前の詰め物ビット、BTYPE 2 の符号長の符号長とランレングス符号化された符号長の列を持ちます。ふつうは触りません。

### build() が書くもの

圧縮し直すのではなく、`compressed_data` の符号を parse したハフマン表で符号化し直します。

| 項目 | 書く値 |
|---|---|
| BFINAL, BTYPE | `compressed_data` の値 |
| 無圧縮ブロックの前の詰め物ビット、最後のブロックの後の詰め物ビット | parse した値 (編集でビット位置がずれたときは 0) |
| `LEN` | `Data` の長さ (計算し直す) |
| `NLEN` | LEN が parse した値と同じなら parse した値、変わったら LEN の 1 の補数 |
| `HLIT`, `HDIST`, `HCLEN`、符号長の符号長、ランレングス符号化された符号長の列 | parse した値 |
| 符号 (BTYPE 1) | 固定ハフマンの表で符号化し直す |
| 符号 (BTYPE 2) | parse した符号長から作り直した正準ハフマン表で符号化し直す |

次のときは `Exception` です。表に符号の無い値 (BTYPE 2 で符号長が 0 のリテラルなど。`build: no Huffman code for literal(122)`)、基準値でない `Length` / `Distance`、範囲外の `LengthExtend` / `DistanceExtend`、ブロックの終わりの無い `Data`、65535 バイトを超える無圧縮ブロック、parse していないとき。

## IO_Zlib_HuffmanReader_Custom

`IO_Zlib_Deflate` の中で使うクラスです。

| メソッド | 内容 |
|---|---|
| `__construct($hclen_list)` | 符号長の配列 (添字が値) から逆引き表を作る。配列でないと `Exception` |
| `getValue(&$reader)` | IO_Bit から符号を 1 つ読み、値を返す。表に無い符号は `Exception("Illegal Huffman Code")` |

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/zlibdump.php [-h] <file>` | `parse()` して `dump()` する。`-` で標準入力。`-f <file>` でも指定できる。`-h` で 16 進ダンプも出す |
| `sample/zlibinflate.php <file>` | 伸長したデータを標準出力に出す |
| `sample/zlibdeflate.php <file>` | 無圧縮の zlib データを標準出力に出す |
| `sample/zlibrebuild.php -f <file>` | `parse()` して `build()` した zlib データを標準出力に出す。`-f -` で標準入力 |

どれも、読めないファイルを渡すと (zlibrebuild.php は `-f` が無いときも) 使い方を標準エラーに出して終了コード 1 で終わります。zlibdump.php、zlibinflate.php、zlibrebuild.php は、例外が出たときもメッセージを標準エラーに出して終了コード 1 で終わります。
