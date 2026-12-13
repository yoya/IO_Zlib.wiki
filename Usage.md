[[Home]] > [[利用方|Usage]]

# 利用方

メソッドの一覧は [[機能|API]]、`compressed_data` の形は [[設計|Design]]、ビットの並びは [[zlib 形式|Format]] にあります。

## 構造を表示する

`tests/data/fixed.zlib` (固定ハフマンのブロック。テストで使う合成データ) の例です。

```
% php sample/zlibdump.php tests/data/fixed.zlib
CMF:78(CINFO=7 CM=8) FLG:0x9C(FLEVEL=2 FDICT=0 FCHECK=28)
(BFINAL)=1 BTYPE:1
[000000] 68(h) (offset:0x02.03 bitlen:8)
[000001] 65(e) (offset:0x03.03 bitlen:8)
(略)
[000006] 20( ) (offset:0x08.03 bitlen:8)
[000007] Length:11 LengthExtend:1 Distance:7 DistanceExtend:0 (offset:0x09.03 bitlen:14)
[000013] 21(!) (offset:0x0b.01 bitlen:8)
(略)
(Terminate) (offset:0x0e.03 bitlen:7)
ADLER32:1529415813
```

- `[ ]` は伸長したデータでの位置 (16 進)、`offset:0x09.03` はその符号が zlib データの 0x09 バイト目のビット 3 (最下位ビットを 0 として数える) から始まること、`bitlen` は符号の長さ (拡張ビットを含む) です。
- 長さと距離は、`Length + LengthExtend` バイトを `Distance + DistanceExtend` バイト前からコピーするという意味です (上の例は 12 バイトを 7 バイト前から)。
- ファイル名に `-` を渡すと標準入力から読みます。無圧縮のブロックは `LEN`, `NLEN` と中身の文字列を 1 行で出します。

`-h` を付けると、ヘッダ、各ブロック、ADLER32 の後に、そのバイト列の 16 進ダンプを出します。ブロックはビットの途中で始まり終わるので、そのビットがかかるバイトすべてを出します (隣のブロックと 1 バイト重なることがあります)。

```
% php sample/zlibdump.php -h tests/data/fixed.zlib
CMF:78(CINFO=7 CM=8) FLG:0x9C(FLEVEL=2 FDICT=0 FCHECK=28)
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  78 9c                                             x 
(BFINAL)=1 BTYPE:1
[000000] 68(h) (offset:0x02.03 bitlen:8)
(略)
(Terminate) (offset:0x0e.03 bitlen:7)
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000        cb 48 cd c9 c9 d7  51 40 a6 14 27 fc 07 00     H    Q@  '   
ADLER32:1529415813
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000010  5b 29 08 85                                       [)
```

`-f tests/data/fixed.zlib -h` の形でも同じです。

## 伸長する

```php
require_once 'IO/Zlib.php';

$zdata = gzcompress(str_repeat('hello, ', 20).'world');
$zlib = new IO_Zlib();
$data = $zlib->inflate($zdata);
echo strlen($zdata), " -> ", strlen($data), " bytes\n";
```

```
23 -> 145 bytes
```

`inflate()` は中で `parse()` するので、そのあと `cmf`, `flg`, `adler32`, `deflate` のプロパティも見られます。

## ADLER32 を確かめる

IO_Zlib は ADLER32 を読むだけで検査しません。伸長したデータから計算し直して比べます。プロパティ `adler32` (読んだ値) とメソッド `adler32()` (計算) は名前が同じですが別物です。

```php
echo ($zlib->adler32 === $zlib->adler32($data)) ? "adler32 ok\n" : "adler32 NG\n";
```

```
adler32 ok
```

末尾に 4 バイト無いデータでは `adler32` プロパティは `null` です。

## 符号の数を数える

`deflate` プロパティ (`IO_Zlib_Deflate`) の `compressed_data` に、ブロックと符号の配列が入っています。どこが一致 (長さ・距離) で縮んだかを調べられます。

```php
$literals = 0; $matches = 0; $bits = 0;
foreach ($zlib->deflate->compressed_data as $block) {
    echo "BTYPE:", $block['BTYPE'], "\n";
    if ($block['BTYPE'] === 0) {
        continue;   // 無圧縮のブロックは Data が文字列
    }
    foreach ($block['Data'] as $code) {
        if (isset($code['Value'])) {
            $literals++;
        } else if (isset($code['Length'])) {
            $matches++;
            printf("  match length:%d distance:%d\n",
                   $code['Length'] + $code['LengthExtend'],
                   $code['Distance'] + $code['DistanceExtend']);
        }
        $bits += $code['_bit_length'];
    }
}
echo "literals:$literals matches:$matches bits:$bits\n";
```

```
BTYPE:1
  match length:132 distance:7
literals:13 matches:1 bits:130
```

距離 (7) より長い一致 (132) は、コピーしながら書いたバイトをまたコピーする、繰り返しの表し方です。

## 書き換えて書き出す

`build()` は parse した構造を書き出します。何も変えなければ入力と同じバイト列です。符号の値を 1 つ書き換えて書き出してみます。

```php
$zdata = file_get_contents('tests/data/fixed.zlib');
$zlib = new IO_Zlib();
$zlib->parse($zdata);
var_dump($zlib->build() === $zdata);

$zlib->deflate->compressed_data[0]['Data'][0]['Value'] = ord('j');  // 'h' (104) を 'j' に
$data = $zlib->deflate->inflate($zdata);  // parse したのと同じデータなので、書き換えた符号で伸長する
$zlib->adler32 = $zlib->adler32($data);  // ADLER32 は計算し直さないので自分で入れる
file_put_contents('out.zlib', $zlib->build());
echo substr(gzuncompress(file_get_contents('out.zlib')), 0, 20), "\n";
```

```
bool(true)
jello, jello, jello!
```

後ろの `jello` は、書き換えた `j` を長さと距離の符号がコピーしたものです。圧縮し直すのではなく、parse した符号を同じハフマン表で書き直すので、BTYPE 2 のブロックで表に無いリテラルに変えると `Exception` になります。

無圧縮のブロックは `Data` を変えると LEN と NLEN が計算し直されます。

```php
$z2 = new IO_Zlib();
$z2->parse(file_get_contents('tests/data/stored.zlib'));
$z2->deflate->compressed_data[0]['Data'] = 'hello, world';
$z2->adler32 = $z2->adler32('hello, world');
echo bin2hex($z2->build()), "\n";
```

```
7801010c00f3ff68656c6c6f2c20776f726c641d540489
```

ファイルをそのまま書き出し直すだけなら `php sample/zlibrebuild.php -f in.zlib > out.zlib` です。

## 無圧縮の zlib データを作る

`deflate()` は、65535 バイトずつの無圧縮ブロックに zlib ヘッダ (`78 01`) と ADLER32 を付けます。出力は入力より大きくなります。

```php
$stored = $zlib->deflate('hello');
echo bin2hex($stored), "\n";
var_dump(gzuncompress($stored));
```

```
7801010500faff68656c6c6f062c0215
string(5) "hello"
```

## 別のデータの途中にある zlib データを読む

`parse()` の 2 つ目の引数で、zlib データの始まる位置を指定できます。`inflate()` は先頭から parse し直すので、位置を指定したときは `IO_Zlib_Deflate` の `inflate()` に、`parse()` に渡したのと同じデータを渡します (同じデータなら parse し直さず、指定した位置で読んだ結果を使います)。

```php
$z2 = new IO_Zlib();
$data = "HEAD".gzcompress('abc');
$z2->parse($data, 4);
var_dump($z2->deflate->inflate($data));
```

```
string(3) "abc"
```

## zlib ヘッダの無い deflate データ

`gzdeflate()` の出力や、ZIP の圧縮方式 8 の中身は、zlib ヘッダと ADLER32 の無い deflate データです。`IO_Zlib_Deflate` を直接使います。

```php
$deflate = new IO_Zlib_Deflate();
var_dump($deflate->inflate(gzdeflate('hello')));
```

```
string(5) "hello"
```

同じオブジェクトの `inflate()` に別のデータを渡すと、そのデータを parse し直して伸長します。
