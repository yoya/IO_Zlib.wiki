[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]]、ビットの並びは [[zlib 形式|Format]] にあります。

## クラス

| クラス | ファイル | 役割 |
|---|---|---|
| `IO_Zlib` | `IO/Zlib.php` | zlib データ全体 (RFC 1950)。ヘッダと ADLER32 を読み、中身を `IO_Zlib_Deflate` に任せる |
| `IO_Zlib_Deflate` | `IO/Zlib/Deflate.php` | deflate データ (RFC 1951)。ブロックと符号を読み、伸長し、無圧縮のブロックを作る |
| `IO_Zlib_HuffmanReader_Custom` | `IO/Zlib/Deflate.php` | 符号長の列からハフマン符号の逆引き表を作り、符号を 1 つ読む (BTYPE 2 だけで使う) |
| `IO_Bit` (別パッケージ) | | ビット単位の読み込み。deflate は下位ビットから詰めるので `getUIBitLSB()`, `getUIBitsLSB()` を使う |

```mermaid
flowchart LR
    Z["IO_Zlib<br>cmf, flg, dictid, adler32"] -- "deflate プロパティ" --> D["IO_Zlib_Deflate<br>compressed_data"]
    D -- "BTYPE 2 のとき<br>3 つ作る" --> H["IO_Zlib_HuffmanReader_Custom<br>(符号長の符号 / リテラル・長さ / 距離)"]
    Z --> B["IO_Bit"]
    D --> B
    H --> B
```

`IO/Zlib.php` と `IO/Zlib/Deflate.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。

## データの持ち方

`IO_Zlib` のプロパティです。

| プロパティ | 内容 |
|---|---|
| `cmf` | 1 バイト目 (下位 4 ビットが CM、上位 4 ビットが CINFO) |
| `flg` | 2 バイト目 (FLEVEL 2 ビット、FDICT 1 ビット、FCHECK 5 ビット) |
| `dictid` | FDICT が 1 のときの DICTID (UI32BE)。それ以外は `null` |
| `deflate` | 中身を読んだ `IO_Zlib_Deflate` |
| `adler32` | deflate データの後ろの 4 バイト (UI32BE)。4 バイト無ければ `null` |

`IO_Zlib_Deflate` の `compressed_data` は、ブロックの配列です。

| キー | BTYPE | 内容 |
|---|---|---|
| `(BFINAL)` | すべて | 最後のブロックなら 1 |
| `BTYPE` | すべて | 0: 無圧縮、1: 固定ハフマン、2: 動的ハフマン |
| `LEN`, `NLEN` | 0 | 中身の長さと、その 1 の補数 (検査はしない) |
| `HLIT`, `HDIST`, `HCLEN` | 2 | リテラル・長さ符号の数、距離符号の数、符号長の符号の数。ファイルの値に 257, 1, 4 を足した値 (仕様上の範囲は 257〜286, 1〜30, 4〜19) |
| `Data` | 0 | 中身の文字列 |
| `Data` | 1, 2 | 符号の配列 (下表) |

BTYPE 1 と 2 の `Data` の要素は、次のどれかです。

| 種類 | キー | 意味 |
|---|---|---|
| リテラル | `Value` | 1 バイト (0〜255) |
| 長さと距離 | `Length`, `LengthExtend`, `Distance`, `DistanceExtend` | `Length + LengthExtend` バイトを、`Distance + DistanceExtend` バイト前からコピーする。`Length` と `Distance` は符号から引いた基準値、`*Extend` は拡張ビットの値 |
| ブロックの終わり | (上のどれも無い) | 符号 256 |

どの要素も `_byte_offset`, `_bit_offset` (符号の始まる位置。ビットは最下位を 0 として数える) と `_bit_length` (符号の長さ。長さと距離では拡張ビットも含む) を持ちます。`dump()` はこれを `(offset:0x09.03 bitlen:14)` の形で出します。

## parse の流れ

```mermaid
flowchart TD
    A["IO_Zlib::parse($data, $offset)"] --> B["CMF, FLG を読む"]
    B --> C{"CM = 8?"}
    C -- いいえ --> X1["Exception: unknown compression method"]
    C -- はい --> D{"FDICT?"}
    D -- はい --> E["DICTID を読む"]
    D -- いいえ --> F
    E --> F["IO_Zlib_Deflate::parse(): ブロックを読む"]
    F --> G["BFINAL (1 ビット), BTYPE (2 ビット)"]
    G --> H{"BTYPE"}
    H -- 0 --> I["LEN, NLEN, 中身を読む"]
    H -- 1 --> J["固定ハフマン: 7〜9 ビットの符号を読み分ける"]
    H -- 2 --> K["HLIT, HDIST, HCLEN → 符号長の表 → リテラル・長さ表と距離表を作る"]
    H -- 3 --> X2["Exception: Error BTYPE(3)"]
    J --> L["符号 256 まで、リテラル / 長さ+距離を配列に積む"]
    K --> L
    I --> M{"BFINAL = 1?"}
    L --> M
    M -- いいえ --> G
    M -- はい --> N["バイト境界にそろえ、deflate データの長さを返す"]
    N --> O["残りが 4 バイト以上なら ADLER32 を読む"]
```

- 固定ハフマン (BTYPE 1) は表を作らず、最初の 7 ビットの値で、さらに 1 ビット・2 ビット読むかを決めます (RFC 1951 3.2.6 の 4 つの範囲)。距離は 5 ビットの固定長です。
- 動的ハフマン (BTYPE 2) は、`IO_Zlib_HuffmanReader_Custom` を 3 つ作ります。1 つ目は 19 種類の符号長の符号 (16, 17, 18, 0, 8, 7, ... の順に 3 ビットずつ)、それで読んだ HLIT + HDIST 個の符号長 (16: 直前の長さを 3〜6 回、17: 0 を 3〜10 回、18: 0 を 11〜138 回) から、2 つ目 (リテラル・長さ) と 3 つ目 (距離) を作ります。

## ハフマン表の作り方

`IO_Zlib_HuffmanReader_Custom` は、符号長の配列 (添字が値、要素がその値の符号長、0 は使わない) から、RFC 1951 3.2.2 の正準ハフマン符号を割り当てます。

- 短い符号長から順に、同じ長さの中では値の小さい順に、連続した符号を割り当てます。次の長さに移るときに符号を 2 倍 (1 ビット左にずらす) します。
- 表は `[符号長][符号] => 値` の逆引きで持ちます。`getValue()` は、最短の符号長分のビットを読んでから 1 ビットずつ足し、表にある符号になったら値を返します。最長の符号長まで見つからなければ `Exception("Illegal Huffman Code")` です。
- ハフマン符号は上位ビットから並ぶので、ビットは `getUIBitLSB()` で 1 つずつ読んで左から詰めます。拡張ビットや HLIT などの数値は `getUIBitsLSB()` でまとめて読みます。
- 符号長がすべて 0 の表 (全部リテラルで距離符号が無いときなど) も作れます。その表から読もうとすると `Exception("Illegal Huffman Code")` です。

## inflate の流れ

`IO_Zlib_Deflate::inflate()` は `compressed_data` を先頭から順に処理します。

- 無圧縮のブロックは中身をそのまま足します。
- リテラルは 1 バイト足します。長さと距離は、出力済みのデータの `距離` バイト前から `長さ` バイトを 1 バイトずつコピーします。1 バイトずつなので、距離より長い長さ (繰り返し) も正しく展開されます。
- 距離が出力済みのデータより長いと `Exception("data_len:... < distance:...")` です (プリセット辞書を参照するデータもこれになる)。
- まだ parse していないとき、または渡されたデータが前に parse したデータ (`_deflatedata`) と違うときは、渡されたデータを位置 0 から parse し直します。同じデータなら parse し直さないので、parse したときの位置と `compressed_data` の書き換えがそのまま使われます。`IO_Zlib::inflate()` は、必ず位置 0 から `parse()` し直してから、これを呼びます。

## deflate (無圧縮) の流れ

`IO_Zlib_Deflate::deflate()` は、データを 65535 バイトずつに分け、`BFINAL/BTYPE` の 1 バイト (`01` か `00`)、LEN、NLEN (どちらも UI16LE)、中身の順に並べます。空のデータでも、長さ 0 のブロックを 1 つ作ります。`IO_Zlib::deflate()` は、その前に `78 01` (CINFO 7、CM 8、FLEVEL 0、FCHECK が合う値) を、後ろに ADLER32 (UI32BE) を付けます。

## build の流れ

`IO_Zlib::build()` は、`cmf`, `flg`、(FDICT のとき) `dictid`、`IO_Zlib_Deflate::build()` の結果、`adler32` の順に書きます。`IO_Zlib_Deflate::build()` は、ブロックごとに次のことをします。

- BFINAL と BTYPE を書く。
- BTYPE 0: バイト境界までの詰め物ビット (parse した値。ビット位置がずれて数が合わなければ 0)、LEN (`Data` の長さ)、NLEN (LEN が変わっていなければ parse した値)、中身。
- BTYPE 1: 固定ハフマンの表で、符号を上位ビットから書く。長さと距離は、基準値から符号を引き、拡張ビットを続ける。
- BTYPE 2: HLIT, HDIST, HCLEN、符号長の符号長 (読んだ順)、ランレングス符号化された符号長の列を parse した通りに書く。その列から、parse と同じ割り当て方でリテラル・長さ表と距離表を作り直し、符号を書く。
- 最後に、バイト境界までの詰め物ビットを parse した値で書く。

parse した値を書き直すので、編集しなければ入力と同じバイト列になります (`tests/data` のデータと、`gzcompress()` のレベル 0, 1, 6, 9 の出力で確かめています)。

`dump()` の 16 進ダンプには、parse が残した入力 (`_zlibdata`, `_deflatedata`) と各要素の位置 (`_header_offset`, `_blocks` のビット範囲, `_adler32_offset`) を使います。

## エラーの扱い

| 状況 | 例外 |
|---|---|
| CM が 8 でない | `Exception("unknown compression method=...")` |
| BTYPE が 3 | `Exception("Error BTYPE(3)")` |
| 表に無いハフマン符号 | `Exception("Illegal Huffman Code")` |
| 長さの符号が 286 以上、距離の符号が 30 以上 | `Exception("length_value=...")`, `Exception("distance_value=...")` |
| 距離が出力済みのデータより長い (inflate) | `Exception("data_len:... < distance:...")` |
| データが途中で切れている | `IO_Bit_Exception` |
| build で書けない値 (表に無い符号、範囲外の拡張ビット、65535 バイトを超える無圧縮ブロック、ブロックの終わりが無い) | `Exception("build: ...")` |

サンプルスクリプトは、どれもメッセージを標準エラーに出して終了コード 1 で終わります。

# 既知の制限

- `deflate()` は無圧縮のブロックしか作りません。出力は入力より 5 バイト × ブロック数 + 6 バイト大きくなります。
- ADLER32、FCHECK、NLEN は読むだけで検査しません。
- `build()` は圧縮し直しません。ADLER32 も計算し直さないので、データを変えたら `adler32` を設定してください。編集でビット位置がずれたときの詰め物ビットは 0 で書きます。ADLER32 の後のバイト (ADLER32 が無いときは残りの 1〜3 バイト) は parse で読まないので、build でも書きません。
- プリセット辞書 (FDICT) は DICTID を読むだけです。辞書を参照するデータの inflate は Exception になります。
- gzip 形式 (RFC 1952) のヘッダは読めません。ヘッダを自分で飛ばして、中の deflate データを `IO_Zlib_Deflate` に渡すことはできます。
- 符号を 1 つずつ配列に持つので、メモリを多く使います (元のデータ 1 バイトにつき数百バイト程度)。大きなデータの伸長には PHP の zlib 関数を使ってください。
- `dump()` は、リテラルの文字を制御文字も含めてそのまま表示します。
