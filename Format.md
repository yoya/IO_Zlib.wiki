[[Home]] > [[zlib 形式|Format]]

# zlib 形式 (と deflate)

zlib のデータと、その中身の deflate の圧縮データがどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_Zlib で読みたい人は「レベル 3」から読んでください。
IO_Zlib の使い方は [README](https://github.com/yoya/IO_Zlib#readme) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 圧縮を使ったことがある人 | zlib と deflate とは何か、gzip・ZIP との関係 |
| 2. 基礎 | バイナリを読んでみたい人 | zlib のヘッダ、ブロック、ビットの読み方、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 3 種類のブロック、固定ハフマン符号、長さと距離、動的ハフマン符号 |
| 4. 実務 | 実際のデータを扱う人 | 落とし穴、安全、道具 |

例に使う `test.zlib` は、PHP の `gzcompress('hello, hello, hello!')` で作った 18 バイトのデータです。

# レベル 1: 入門

## zlib と deflate とは

**deflate** は、データを劣化なしに圧縮する方式です。PKZIP の作者 Phil Katz が考え、1996 年に RFC 1951 として仕様が公開されました。
**zlib** は、deflate のデータに 2 バイトのヘッダと 4 バイトのチェックサムを付けた形式 (RFC 1950) です。同じ名前の C のライブラリ (Jean-loup Gailly と Mark Adler が作ったもの) が広く使われています。

deflate は、2 つの方法を組み合わせて圧縮します。

1. **LZ77**: 前に出てきた文字列の繰り返しを、「何バイト前から何バイト写す」(距離と長さ) に置き換えます。
2. **ハフマン符号**: よく出る値に短いビット列、あまり出ない値に長いビット列を割り当てます。

## gzip・ZIP との関係

同じ deflate のデータが、いろいろな入れ物に入って使われています。

![同じ deflate データを包む 3 つの形](https://raw.githubusercontent.com/wiki/yoya/IO_Zlib/images/zlib-wrappers.svg)

| 形 | 使われているところ | PHP の関数 |
|---|---|---|
| 生の deflate | ZIP の中身 ([IO_Zip の Format](https://github.com/yoya/IO_Zip/wiki/Format))、WebSocket の圧縮 (permessage-deflate) | `gzdeflate()` / `gzinflate()` |
| zlib | PNG の IDAT ([IO_PNG の Format](https://github.com/yoya/IO_PNG/wiki/Format))、PDF の FlateDecode、Git のオブジェクト | `gzcompress()` / `gzuncompress()` |
| gzip | `.gz` ファイル、HTTP の `Content-Encoding: gzip` | `gzencode()` / `gzdecode()` |

IO_Zlib の `IO_Zlib` は zlib を、`IO_Zlib_Deflate` は生の deflate を読みます。gzip のヘッダは読めません。

# レベル 2: 基礎

## zlib の形

| 位置 | 大きさ | 内容 | IO_Zlib のプロパティ |
|---|---|---|---|
| 0 | 1 | CMF (圧縮方式と窓の大きさ) | `cmf` |
| 1 | 1 | FLG (フラグと検査用の値) | `flg` |
| 2 | 4 | 辞書の ID (FLG の FDICT が 1 のときだけ) | `dictid` |
| | | deflate のデータ | `deflate` (`IO_Zlib_Deflate`) |
| 最後 | 4 | 元のデータの ADLER-32 (ビッグエンディアン) | `adler32` |

![zlib のヘッダのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_Zlib/images/zlib-header.svg)

先頭が `78` のデータは、たいてい zlib です。

## deflate はビットの並び

deflate のデータは、バイトではなくビットの並びです。

- ビットは、各バイトの**下位ビットから**順に読みます。
- 数 (ブロックのヘッダ、長さの追加ビットなど) は、最初に読んだビットを最下位にして組み立てます。
- **ハフマン符号だけは**、最初に読んだビットを最上位にして組み立てます。

![deflate のビットの読み方](https://raw.githubusercontent.com/wiki/yoya/IO_Zlib/images/deflate-bits.svg)

deflate のデータは、1 つ以上のブロックでできています。各ブロックは 3 ビットのヘッダで始まります。

| ビット | 名前 | 内容 |
|---|---|---|
| 1 | BFINAL | 1 なら最後のブロック |
| 2 | BTYPE | 0: 無圧縮、1: 固定ハフマン符号、2: 動的ハフマン符号、3: 使わない (エラー) |

ブロックの境目はバイトの境目と揃いません。

## 実際のバイト列

```
% xxd test.zlib
00000000: 789c cb48 cdc9 c9d7 51c8 40a2 1401 4b1e  x..H....Q.@...K.
00000010: 06f6                                     ..
```

- `78 9c`: zlib のヘッダ (deflate、32 KiB の窓、標準の圧縮)。
- `cb 48 ... 01`: deflate のデータ (固定ハフマン符号のブロック 1 つ)。
- `4b 1e 06 f6`: `hello, hello, hello!` の ADLER-32 (0x4B1E06F6 = 1260259062)。

## IO_Zlib で見る

`sample/zlibdump.php` は、ハフマン符号を解いた値を 1 つずつ表示します。

```
% php sample/zlibdump.php test.zlib
CMF:78(CINFO=7 CM=8) FLG:0x9C(FLEVEL=2 FDICT=0 FCHECK=28)
(BFINAL)=1 BTYPE:1
[000000] 68(h) (offset:0x02.03 bitlen:8)
[000001] 65(e) (offset:0x03.03 bitlen:8)
[000002] 6C(l) (offset:0x04.03 bitlen:8)
[000003] 6C(l) (offset:0x05.03 bitlen:8)
[000004] 6F(o) (offset:0x06.03 bitlen:8)
[000005] 2C(,) (offset:0x07.03 bitlen:8)
[000006] 20( ) (offset:0x08.03 bitlen:8)
[000007] 68(h) (offset:0x09.03 bitlen:8)
[000008] Length:11 LengthExtend:0 Distance:7 DistanceExtend:0 (offset:0x0a.03 bitlen:14)
[000013] 21(!) (offset:0x0c.01 bitlen:8)
(Terminate) (offset:0x0d.01 bitlen:7)
ADLER32:1260259062
```

- `[ ]` は元のデータでの位置 (16 進)、`offset` はその符号が始まる zlib データ中のバイトとビットの位置、`bitlen` は符号のビット数です。
- `hello, h` の 8 文字はリテラル (文字そのもの) です。
- `[000008]` の `Length:11 Distance:7` は、「7 バイト前から 11 バイト写す」です。`ello, hello` の 11 文字になります。写す範囲が書き出し中の部分に重なってもかまいません。
- `(Terminate)` はブロックの終わりの符号 (256) です。

# レベル 3: 詳細

## 無圧縮のブロック (BTYPE 0)

ヘッダの 3 ビットの後、次のバイトの境目まで読み飛ばし、次の形が続きます。

| 大きさ | 内容 | IO_Zlib のキー |
|---|---|---|
| 2 | LEN: データの長さ (リトルエンディアン) | `LEN` |
| 2 | NLEN: LEN のビットを反転したもの | `NLEN` |
| LEN | データそのもの | `Data` |

1 つのブロックは 65535 バイトまでです。IO_Zlib の `deflate()` はこのブロックだけを作ります。

```
% php sample/zlibdeflate.php hello.txt > stored.zlib
% xxd stored.zlib
00000000: 7801 0105 00fa ff68 656c 6c6f 062c 0215  x......hello.,..
% php sample/zlibdump.php stored.zlib
CMF:78(CINFO=7 CM=8) FLG:0x01(FLEVEL=0 FDICT=0 FCHECK=1)
(BFINAL)=1 BTYPE:0
[000000] LEN:5 NLEN:65530 Data:hello
ADLER32:103547413
```

`01` が BFINAL = 1、BTYPE = 0 (残りの 5 ビットは読み飛ばす)、`05 00` が LEN、`fa ff` が NLEN です。

## 値の種類 (リテラル・長さ)

ハフマン符号で表す値は 0〜285 で、意味は次のとおりです。

| 値 | 意味 |
|---|---|
| 0〜255 | リテラル (そのバイトを出す) |
| 256 | ブロックの終わり |
| 257〜285 | 長さ。この後に追加ビットと距離の符号が続く |

長さの符号と追加ビット (一部)

| 符号 | 追加ビット | 長さ |
|---|---|---|
| 257〜264 | 0 | 3〜10 |
| 265〜268 | 1 | 11〜18 (2 ずつ) |
| 269〜272 | 2 | 19〜34 (4 ずつ) |
| 273〜276 | 3 | 35〜66 |
| 277〜280 | 4 | 67〜130 |
| 281〜284 | 5 | 131〜257 |
| 285 | 0 | 258 |

距離の符号は 0〜29 で、0〜3 が距離 1〜4、その後は 2 つの符号ごとに追加ビットが 1 つ増え、29 が 24577〜32768 (追加ビット 13) です。距離の上限 32768 が「窓」の大きさです。

IO_Zlib は、符号が表す基本の値を `Length` / `Distance` に、追加ビットの値を `LengthExtend` / `DistanceExtend` に分けて持ちます。実際の長さと距離はそれぞれの和です。`test.zlib` の長さ 11 は、符号 265 (11〜12) と追加ビット 0 です。

## 固定ハフマン符号 (BTYPE 1)

あらかじめ決まった符号表を使います。表を持たなくてよいので、短いデータに向きます。

| 値 | ビット数 | 符号 |
|---|---|---|
| 0〜143 | 8 | `00110000`〜`10111111` |
| 144〜255 | 9 | `110010000`〜`111111111` |
| 256〜279 | 7 | `0000000`〜`0010111` |
| 280〜287 | 8 | `11000000`〜`11000111` |

距離の符号は、固定ハフマン符号では 5 ビットの数そのものです。
`test.zlib` の `[000008]` は、長さの符号 265 (7 ビット) + 追加ビット 1 + 距離の符号 5 (5 ビット) + 追加ビット 1 で、合わせて 14 ビットです。

## 動的ハフマン符号 (BTYPE 2)

データに合わせて作った符号表を、ブロックの先頭に入れます。ある程度の長さのデータは、たいていこれになります。

| ビット | 名前 | 内容 | IO_Zlib のキー |
|---|---|---|---|
| 5 | HLIT | リテラル・長さの符号の数 - 257 (257〜286) | `HLIT` (257 を足した値) |
| 5 | HDIST | 距離の符号の数 - 1 (1〜32) | `HDIST` (1 を足した値) |
| 4 | HCLEN | 符号長の符号の数 - 4 (4〜19) | `HCLEN` (4 を足した値) |
| 3 × HCLEN | | 符号長の符号の長さ。16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15 の順 | |
| | | HLIT + HDIST 個の符号の長さ (符号長の符号で表す) | |
| | | データ (リテラル・長さ・距離の符号) | `Data` |

符号の長さの列は、次の値で短く表します。

| 値 | 意味 |
|---|---|
| 0〜15 | 符号の長さ (0 はその値を使わない) |
| 16 | 直前の長さを 3〜6 回繰り返す (追加 2 ビット) |
| 17 | 0 を 3〜10 回繰り返す (追加 3 ビット) |
| 18 | 0 を 11〜138 回繰り返す (追加 7 ビット) |

符号は「長さ」だけで決まります (正準ハフマン符号)。短い符号から順に、同じ長さの中では値の小さい順に、連番で割り当てます。

280 バイトのテキストを `gzcompress($s, 9)` で圧縮した例です。

```
% php sample/zlibdump.php dyn.zlib
CMF:78(CINFO=7 CM=8) FLG:0xDA(FLEVEL=3 FDICT=0 FCHECK=26)
(BFINAL)=1 BTYPE:2
HLIT:266 HDIST:11 HCLEN:16
[000000] 61(a) (offset:0x1a.07 bitlen:5)
[000001] 68(h) (offset:0x1b.04 bitlen:5)
(以下略)
```

最初のリテラルが 26 (0x1a) バイト目から始まっているのは、その前に符号表が入っているからです。

## ADLER-32

zlib の最後の 4 バイトは、元のデータの ADLER-32 です。2 つの 16 ビットの和 (A: 各バイトの和 + 1、B: A の累計) を 65521 で割った余りにして、B × 65536 + A にします。CRC-32 より計算が速く、検出力は少し劣ります。

# レベル 4: 実務

## よくある落とし穴

- **zlib と生の deflate の取り違え**: `gzuncompress()` は zlib を、`gzinflate()` は生の deflate を受け付けます。先頭 2 バイトのヘッダを付けたり外したりすれば、もう一方で読めます。
- **HTTP の `deflate`**: `Content-Encoding: deflate` は仕様では zlib ですが、生の deflate を送るサーバもありました。読む側は両方に備えることがあります。
- **後ろのデータ**: 最後のブロック (BFINAL = 1) の後のデータは deflate には含まれません。zlib ならその後の 4 バイトが ADLER-32 です。IO_Zlib の `IO_Zlib_Deflate::parse()` は deflate のデータの長さを返すので、その後ろの位置が分かります。
- **プリセット辞書**: FDICT が 1 のデータは、作ったときと同じ辞書が無いと展開できません。辞書の ID は辞書の ADLER-32 です。
- **検査**: ADLER-32、FCHECK、NLEN を確かめないと、壊れたデータに気付けません (IO_Zlib は確かめません)。

## 安全

- **圧縮爆弾**: deflate は最大で 1000 倍ほどに展開されます。展開した量の上限を決め、展開しながら確かめます。zlib を重ねたり、ZIP の中に ZIP を入れたりすると、さらに大きくなります。
- **距離**: 距離がそれまでに出したデータより長い符号は、壊れたデータです。確かめないと、範囲外のメモリを読みます (IO_Zlib は例外にします)。
- **符号表**: 動的ハフマン符号の表が、符号として成り立たない (多すぎる・足りない) ことがあります。表を作るときに確かめます。
- **ライブラリの脆弱性**: zlib のライブラリにも脆弱性が見つかることがあります (2022 年の CVE-2022-37434 は、gzip ヘッダの拡張フィールドの処理の不具合)。

## 道具

| 道具 | 使い方 |
|---|---|
| `php sample/zlibdump.php file.zlib` | IO_Zlib で符号を 1 つずつ表示する |
| `php sample/zlibdump.php -h file.zlib` | 符号と一緒に、ヘッダ・各ブロック・ADLER32 のバイト列を 16 進で表示する |
| `php sample/zlibinflate.php file.zlib` | IO_Zlib で展開する |
| `php -r 'echo gzuncompress(file_get_contents("file.zlib"));'` | PHP の zlib で展開する |
| `python3 -c 'import sys,zlib; sys.stdout.buffer.write(zlib.decompress(sys.stdin.buffer.read()))' < file.zlib` | Python の zlib で展開する |
| `gzip -l file.gz` | gzip の圧縮前後の大きさ |
| `xxd file.zlib` | バイト列をそのまま見る |

## IO_Zlib でどこまで読めるか

- zlib のヘッダと、3 種類のブロックをすべて読み、元のデータに戻せます。
- 圧縮 (`deflate()`) は無圧縮のブロックしか作りません。
- `build()` は parse した符号を書き直すだけで、圧縮し直しません (編集しなければ元と同じバイト列)。
- ADLER-32、FCHECK、NLEN は確かめません。プリセット辞書を使うデータは展開できません。gzip のヘッダは読めません。

詳しくは [README](https://github.com/yoya/IO_Zlib#既知の制限) の「既知の制限」にあります。

## 距離 1 の後方参照で 258 バイト増える理由

`fixed_run.zlib` のテストが期待する符号列は literal `0x61`、`(length=258, distance=1)`、`(3,1)`、end-of-block。最初の後方参照に入った時点で、出力済みの文字は `a` が一つしかない。まず直前の `a` を書き足す。次のコピー元は今書いたばかりの `a`。この重なりを許すので、距離より長いコピーが成立する。

出力長を数えると `1 + 258 + 3 = 262` バイト。コピー元を最初に 1 回だけ切り出す実装では再現できない。RFC 1951 §3.2.3 の例は距離 2 で、出力末尾が `XY` のとき長さ 5 の参照から `XYXYX` が伸びる。[RFC 1951](https://www.rfc-editor.org/rfc/rfc1951.html#section-3.2.3)

```mermaid
flowchart TD
A["直前の出力を読む"] --> B["1 バイト出力"]
B --> C{"指定長に到達？"}
C -->|まだ| A
C -->|到達| D["次の符号へ"]
```

[テストデータ生成コード](https://github.com/yoya/IO_Zlib/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Zlib/blob/master/tests/run.php)

## 仕様

- [RFC 1950 ZLIB Compressed Data Format Specification version 3.3](https://www.rfc-editor.org/rfc/rfc1950) (1996 年)
- [RFC 1951 DEFLATE Compressed Data Format Specification version 1.3](https://www.rfc-editor.org/rfc/rfc1951) (1996 年)
- [RFC 1952 GZIP file format specification version 4.3](https://www.rfc-editor.org/rfc/rfc1952) (1996 年)
