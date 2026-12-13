[[Home]] > [[zlib 形式|Format]]

# zlib 形式 (と deflate)

zlib のデータと、その中身の deflate の圧縮データがどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_Zlib で読みたい人は「レベル 3」から読んでください。
IO_Zlib の使い方は [README](https://github.com/yoya/IO_Zlib#readme) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 圧縮を使ったことがある人 | zlib と deflate とは何か、gzip・ZIP との関係 |
| 2. 基礎 | バイナリを読んでみたい人 | zlib のヘッダ、ブロック、ビットの読み方、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | zlib と gzip のヘッダの全部の値、3 種類のブロック、値の空間 (リテラル・長さ・距離・符号長) の全一覧、固定・動的ハフマン符号、特別な値 |
| 4. 実務 | 実際のデータを扱う人 | 落とし穴、仕様と実装の癖、安全 (CVE)、道具、うんちく |

例に使う `test.zlib` は、PHP の `gzcompress('hello, hello, hello!')` で作った 18 バイトのデータです。

# レベル 1: 入門

## zlib と deflate とは

deflate は、データを劣化なしに圧縮する方式です。PKZIP の作者 Phil Katz が考え、1996 年に RFC 1951 として仕様が公開されました。
zlib は、deflate のデータに 2 バイトのヘッダと 4 バイトのチェックサムを付けた形式 (RFC 1950) です。同じ名前の C のライブラリ (Jean-loup Gailly と Mark Adler が作ったもの) が広く使われています。

deflate は、2 つの方法を組み合わせて圧縮します。

1. LZ77: 前に出てきた文字列の繰り返しを、「何バイト前から何バイト写す」(距離と長さ) に置き換えます。
2. ハフマン符号: よく出る値に短いビット列、あまり出ない値に長いビット列を割り当てます。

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

- ビットは、各バイトの下位ビットから順に読みます。
- 数 (ブロックのヘッダ、長さの追加ビットなど) は、最初に読んだビットを最下位にして組み立てます。
- ハフマン符号だけは、最初に読んだビットを最上位にして組み立てます。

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

## zlib のヘッダの値

| 欄 | 値 | 意味 |
|---|---|---|
| CM (CMF の下位 4 ビット) | 8 | deflate (窓は 32K まで) |
| | 15 | 予約。圧縮データの前に拡張欄を置く印として将来使うかもしれない、と RFC 1950 にある |
| | ほか | 定義なし |
| CINFO (CMF の上位 4 ビット) | 0〜7 | 窓の大きさの log2 から 8 を引いた値 (0 で 256 バイト、7 で 32K)。8 以上はこの版では使えない |
| FCHECK (FLG の下位 5 ビット) | 0〜31 | CMF × 256 + FLG が 31 の倍数になるように選ぶ |
| FDICT (FLG のビット 5) | 0、1 | 1 ならプリセット辞書の ID (辞書の ADLER-32、ビッグエンディアン 4 バイト) が続く |
| FLEVEL (FLG の上位 2 ビット) | 0〜3 | 0 最速、1 速い、2 標準、3 最大圧縮。展開には使わず、圧縮し直す価値があるかの目安 |

CMF が `78` (32K の窓) のとき、正しい 2 バイト目は次の 9 通りです (FCHECK を計算した結果)。

| FLG | FLEVEL | FDICT |
|---|---|---|
| `01` | 0 | 0 |
| `20`、`3f` | 0 | 1 |
| `5e` | 1 | 0 |
| `7d` | 1 | 1 |
| `9c` | 2 | 0 |
| `bb` | 2 | 1 |
| `da` | 3 | 0 |
| `f9` | 3 | 1 |

`78 20` と `78 3f` は、FCHECK が 0 でも 31 でも 31 の倍数になるので 2 通りあります。IO_Zlib は CM が 8 でなければ例外にし、CINFO と FCHECK は確かめません。tests/data の `cm15.zlib` (`7f 01`) は CM が 15 の例で、IO_Zlib は例外にします。`fdict.zlib` は `78 20` の後に辞書の ID `12 34 56 78` が続きます。

## gzip のヘッダの値

![gzip のメンバー](https://raw.githubusercontent.com/wiki/yoya/IO_Zlib/images/gzip-member.svg)

IO_Zlib は gzip を読みませんが、同じ deflate を包むので値を並べておきます (RFC 1952)。

| 欄 | 値 | 意味 |
|---|---|---|
| ID1 ID2 | `1f 8b` | gzip の印 |
| CM | 0〜7 | 予約 |
| | 8 | deflate |
| FLG ビット 0 | FTEXT | たぶんテキスト。判定の方法はわざと決めていない |
| FLG ビット 1 | FHCRC | ヘッダの CRC16 (ヘッダの CRC-32 の下位 2 バイト) がある |
| FLG ビット 2 | FEXTRA | 拡張欄 (XLEN と、SI1 SI2 LEN の TLV) がある |
| FLG ビット 3 | FNAME | 元のファイル名 (ISO 8859-1、0 終端) がある |
| FLG ビット 4 | FCOMMENT | コメント (ISO 8859-1、0 終端) がある |
| FLG ビット 5〜7 | 予約 | 0 にする |
| MTIME | 0 | 時刻なし (ほかは UNIX 時刻) |
| XFL | 2、4 | 2 最大圧縮、4 最速 |
| OS | 0〜13 | 0 FAT、1 Amiga、2 VMS、3 Unix、4 VM/CMS、5 Atari TOS、6 HPFS、7 Macintosh、8 Z-System、9 CP/M、10 TOPS-20、11 NTFS、12 QDOS、13 Acorn RISCOS |
| | 255 | 不明 |
| 末尾 | CRC32、ISIZE | 元のデータの CRC-32 と、元の大きさを 2^32 で割った余り。どちらもリトルエンディアン |

拡張欄の ID は 2 文字で、SI2 が 0 のものは予約です。RFC 1952 が定義している ID は `A` `P` (Apollo のファイル型) だけです。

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

![deflate の 3 つの値の空間](https://raw.githubusercontent.com/wiki/yoya/IO_Zlib/images/deflate-alphabet.svg)

長さの符号と追加ビット (全部):

| 符号 | 追加ビット | 長さ | 符号 | 追加ビット | 長さ | 符号 | 追加ビット | 長さ |
|---|---|---|---|---|---|---|---|---|
| 257 | 0 | 3 | 267 | 1 | 15、16 | 277 | 4 | 67〜82 |
| 258 | 0 | 4 | 268 | 1 | 17、18 | 278 | 4 | 83〜98 |
| 259 | 0 | 5 | 269 | 2 | 19〜22 | 279 | 4 | 99〜114 |
| 260 | 0 | 6 | 270 | 2 | 23〜26 | 280 | 4 | 115〜130 |
| 261 | 0 | 7 | 271 | 2 | 27〜30 | 281 | 5 | 131〜162 |
| 262 | 0 | 8 | 272 | 2 | 31〜34 | 282 | 5 | 163〜194 |
| 263 | 0 | 9 | 273 | 3 | 35〜42 | 283 | 5 | 195〜226 |
| 264 | 0 | 10 | 274 | 3 | 43〜50 | 284 | 5 | 227〜257 |
| 265 | 1 | 11、12 | 275 | 3 | 51〜58 | 285 | 0 | 258 |
| 266 | 1 | 13、14 | 276 | 3 | 59〜66 | 286、287 | | 現れない |

284 は 5 ビットで 227〜258 まで表せる幅がありますが、258 は 285 で表すので 257 までです。

距離の符号と追加ビット (全部):

| 符号 | 追加ビット | 距離 | 符号 | 追加ビット | 距離 | 符号 | 追加ビット | 距離 |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 10 | 4 | 33〜48 | 20 | 9 | 1025〜1536 |
| 1 | 0 | 2 | 11 | 4 | 49〜64 | 21 | 9 | 1537〜2048 |
| 2 | 0 | 3 | 12 | 5 | 65〜96 | 22 | 10 | 2049〜3072 |
| 3 | 0 | 4 | 13 | 5 | 97〜128 | 23 | 10 | 3073〜4096 |
| 4 | 1 | 5、6 | 14 | 6 | 129〜192 | 24 | 11 | 4097〜6144 |
| 5 | 1 | 7、8 | 15 | 6 | 193〜256 | 25 | 11 | 6145〜8192 |
| 6 | 2 | 9〜12 | 16 | 7 | 257〜384 | 26 | 12 | 8193〜12288 |
| 7 | 2 | 13〜16 | 17 | 7 | 385〜512 | 27 | 12 | 12289〜16384 |
| 8 | 3 | 17〜24 | 18 | 8 | 513〜768 | 28 | 13 | 16385〜24576 |
| 9 | 3 | 25〜32 | 19 | 8 | 769〜1024 | 29 | 13 | 24577〜32768 |

距離の上限 32768 が「窓」の大きさです。固定ハフマン符号の表は 286、287 と距離の 30、31 にも符号を割り当てますが、これらがデータに現れることはありません (RFC 1951 の 3.2.6)。IO_Zlib は、これらの値を読むと例外にします。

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

## 特別な値

| 値 | 場所 | 意味 |
|---|---|---|
| `78` | zlib の 1 バイト目 | deflate で窓 32K。ほとんどの zlib データはこれで始まる |
| 31 の倍数 | CMF × 256 + FLG | FCHECK の検査 |
| `1f 8b` | gzip の先頭 | gzip の印 |
| BTYPE 3 | ブロックのヘッダ | 予約 (エラー)。IO_Zlib は例外にする (tests/data の `btype3.zlib`) |
| NLEN | 無圧縮ブロック | LEN の 1 の補数 |
| LEN 0 | 無圧縮ブロック | 空のブロック。zlib の同期フラッシュはこれを出し、データの末尾が `00 00 ff ff` になる |
| 256 | リテラル・長さ | ブロックの終わり |
| 285 | リテラル・長さ | 長さ 258 (追加ビットなし)。284 と範囲が続かない |
| 286、287 / 30、31 | リテラル・長さ / 距離 | 固定符号の表にはあるが、データには現れない |
| 符号長 0 | 動的ハフマン符号の表 | その値はこのブロックで使わない |
| 距離の符号が 1 つ | 動的ハフマン符号の表 | 0 ビットではなく 1 ビットの符号にし、もう一方の符号は使わない |
| 距離の符号長がすべて 0 (1 個) | 動的ハフマン符号の表 | 距離を使わない (リテラルだけのブロック) |
| 1 | ADLER-32 の初期値 | s1 は 1、s2 は 0 から始める。空のデータの ADLER-32 は 0x00000001 |
| 65521 | ADLER-32 | 65536 より小さい最大の素数。和はこれで割った余り |
| 2^32 | gzip の ISIZE | 4 GiB 以上のデータは大きさを割った余りで持つ |

![無圧縮ブロック 3 つ (1 つは空)](https://raw.githubusercontent.com/wiki/yoya/IO_Zlib/images/deflate-stored-blocks.svg)

tests/data の `stored3.zlib` は、無圧縮ブロック 3 つのうち 2 つ目が空です。

```
00000000: 7801 0003 00fc ff61 6263 0000 00ff ff01  x......abc......
00000010: 0200 fdff 6465 05c8 01f0                 ....de....
```

```
% php sample/zlibdump.php tests/data/stored3.zlib
CMF:78(CINFO=7 CM=8) FLG:0x01(FLEVEL=0 FDICT=0 FCHECK=1)
(BFINAL)=0 BTYPE:0
[000000] LEN:3 NLEN:65532 Data:abc
(BFINAL)=0 BTYPE:0
[000003] LEN:0 NLEN:65535 Data:
(BFINAL)=1 BTYPE:0
[000003] LEN:2 NLEN:65533 Data:de
ADLER32:96993776
```

## ADLER-32

zlib の最後の 4 バイトは、元のデータの ADLER-32 です。2 つの 16 ビットの和 (A: 各バイトの和 + 1、B: A の累計) を 65521 で割った余りにして、B × 65536 + A にします。CRC-32 より計算が速く、検出力は少し劣ります。

# レベル 4: 実務

## よくある落とし穴

- zlib と生の deflate の取り違え: `gzuncompress()` は zlib を、`gzinflate()` は生の deflate を受け付けます。先頭 2 バイトのヘッダを付けたり外したりすれば、もう一方で読めます。
- HTTP の `deflate`: `Content-Encoding: deflate` は仕様では zlib ですが、生の deflate を送るサーバもありました。読む側は両方に備えることがあります。
- 後ろのデータ: 最後のブロック (BFINAL = 1) の後のデータは deflate には含まれません。zlib ならその後の 4 バイトが ADLER-32 です。IO_Zlib の `IO_Zlib_Deflate::parse()` は deflate のデータの長さを返すので、その後ろの位置が分かります。
- プリセット辞書: FDICT が 1 のデータは、作ったときと同じ辞書が無いと展開できません。辞書の ID は辞書の ADLER-32 です。
- 検査: ADLER-32、FCHECK、NLEN を確かめないと、壊れたデータに気付けません (IO_Zlib は確かめません)。

## 仕様と実装の癖

- 追加ビットの向き: RFC 1951 の 3.2.5 には「追加ビットは最上位ビットを先にした整数として読む (1110 は 14)」という文があります。一方 3.1.1 は、ハフマン符号以外の値は最下位ビットから詰めると定めていて、IO_Zlib もそう読みます。この文を「最下位ビットが先」に直すべきだという正誤表 (Errata ID 7764) が 2024 年に出ていて、状態は Reported (未確認) です。
- 「0 ビットの距離符号」: 3.2.7 の「One distance code of zero bits」は、正しくは符号長 0 の距離符号が 1 つ、という意味だとする正誤表 (Errata ID 8429、2025 年、Reported) もあります。
- 最悪の膨らみ: RFC 1951 は「32K バイトのブロックごとに 5 バイト (0.015%)」と書き、zlib の技術解説は zlib の実装について「16 KB ごとに 5 バイト (約 0.03%)」と書いています。
- 窓 256 バイト: zlib の deflate() は windowBits 8 (256 バイト) に対応しておらず、9 (512 バイト) として扱います。そのため、8 で圧縮したつもりのデータを inflateInit2() に 8 を渡して展開すると、ヘッダの 9 と合わずにエラーになります (zlib.h)。
- windowBits の符号: zlib のライブラリは、windowBits を -8〜-15 にすると生の deflate、16 を足すと gzip、展開では 32 を足すと zlib と gzip の自動判別になります。生の deflate と gzip には窓の大きさを伝える欄が無いので、256 バイトの窓は拒否されます。
- FHCRC: RFC 1952 によると、gzip 1.2.4 までは FHCRC を一度も立てず、しかも 1.2.4 の文書では別の意味で説明されていました。
- プリセット辞書: zlib 形式の版 3.3 で入った機能です (RFC 1950 の 1.6)。

## 安全

- 圧縮爆弾: deflate の展開後の大きさは、zlib の技術解説によると理論上最大で 1032 倍です。展開した量の上限を決め、展開しながら確かめます。zlib を重ねたり、ZIP の中に ZIP を入れたりすると、さらに大きくなります。
- 距離: 距離がそれまでに出したデータより長い符号は、壊れたデータです。確かめないと、範囲外のメモリを読みます (IO_Zlib は例外にします)。
- 符号表: 動的ハフマン符号の表が、符号として成り立たない (多すぎる・足りない) ことがあります。表を作るときに確かめます。
- ライブラリの脆弱性: zlib のライブラリにも脆弱性が見つかっています。

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2002-0059 | zlib 1.1.3 以前 | 壊れた圧縮データで inflateEnd がメモリを二重に解放する |
| CVE-2016-9841 | zlib 1.2.8 の inffast.c | 不適切なポインタ演算 |
| CVE-2018-25032 | zlib 1.2.12 より前 | 遠い一致が多い入力を圧縮するとメモリが壊れる (展開ではなく圧縮の側) |
| CVE-2022-37434 | zlib 1.2.12 以前 | gzip ヘッダの大きな拡張欄で inflate がバッファの外を読み書きする。inflateGetHeader を呼ぶアプリケーションだけが影響を受ける |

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

tests/data の `fixed_run.zlib` でテストが期待する符号列は、リテラル `0x61`、(長さ 258、距離 1)、(長さ 3、距離 1)、ブロックの終わりです。最初の後方参照に入った時点で、出力済みの文字は `a` 1 つだけです。まず直前の `a` を書き足し、次のコピー元は今書いたばかりの `a` になります。この重なりを許すので、距離より長いコピーができます。

出力の長さは `1 + 258 + 3 = 262` バイトです。コピー元を最初に 1 回だけ切り出す実装では再現できません。RFC 1951 の 3.2.3 の例は距離 2 で、出力の末尾が `XY` のとき、長さ 5 の参照から `XYXYX` が伸びます ([RFC 1951](https://www.rfc-editor.org/rfc/rfc1951.html#section-3.2.3))。

```mermaid
flowchart TD
A["直前の出力を読む"] --> B["1 バイト出力"]
B --> C{"指定長に到達？"}
C -->|まだ| A
C -->|到達| D["次の符号へ"]
```

[テストデータ生成コード](https://github.com/yoya/IO_Zlib/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Zlib/blob/master/tests/run.php)

## うんちく

- deflate の設計者: RFC 1951 の謝辞は、deflate の形式を設計したのは Phil Katz で、関連するソフトウェアを書いたのは Jean-loup Gailly と Mark Adler だと書いています。RFC の著者は L. Peter Deutsch です。
- ADLER-32 の血筋: ADLER-32 は、ITU-T X.224 / ISO 8073 で使われる Fletcher のチェックサムを 32 ビットに広げて改良したものです (RFC 1950)。
- 1032 倍: zlib の技術解説によると、deflate の理論上の最大の圧縮率は 1032:1 です。長さの符号に 1 ビット、距離に 1 ビットあれば 258 バイトを出せるので、8 ビットで 1032 バイトになる、という計算です。
- WebSocket の 4 バイト: permessage-deflate (RFC 7692) は、同期フラッシュで付く `00 00 ff ff` をメッセージごとに削って送り、受け手が付け直してから展開します。RFC 7692 の例では `Hello` が `f2 48 cd c9 c9 07 00` になります。
- CM = 15 の夢: RFC 1950 は、CM の 15 を圧縮データの前の拡張欄の印として将来使うかもしれない、と予約しています。

## 仕様

- [RFC 1950 ZLIB Compressed Data Format Specification version 3.3](https://www.rfc-editor.org/rfc/rfc1950) (1996 年)
- [RFC 1951 DEFLATE Compressed Data Format Specification version 1.3](https://www.rfc-editor.org/rfc/rfc1951) (1996 年)
- [RFC 1952 GZIP file format specification version 4.3](https://www.rfc-editor.org/rfc/rfc1952) (1996 年)
- [RFC 7692 Compression Extensions for WebSocket](https://www.rfc-editor.org/rfc/rfc7692) (2015 年。permessage-deflate)
- [RFC 1951 の正誤表](https://www.rfc-editor.org/errata/rfc1951) (Errata ID 7764、8429)
- [zlib.h](https://github.com/madler/zlib/blob/develop/zlib.h) (windowBits と Z_SYNC_FLUSH の説明)、[zlib Technical Details](https://zlib.net/zlib_tech.html) (最大の圧縮率と最悪の膨らみ)
- CVE: [CVE-2002-0059](https://nvd.nist.gov/vuln/detail/CVE-2002-0059)、[CVE-2016-9841](https://nvd.nist.gov/vuln/detail/CVE-2016-9841)、[CVE-2018-25032](https://nvd.nist.gov/vuln/detail/CVE-2018-25032)、[CVE-2022-37434](https://nvd.nist.gov/vuln/detail/CVE-2022-37434) (NVD)
