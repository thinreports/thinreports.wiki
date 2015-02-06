## Rules for Notation in this document

| Notation    | Rule                    | Internal Behavior |
| ----------- | ----------------------- | ----------------- |
| attr_name   | Required                | 値を持つ属性が必ず存在し、更新のみ許可される |
| (attr_name) | Conditionally required  | 必要な場合のみ属性を付加し、不要な場合は削除する |

## Rect

|Attribute       |Description           |Value                         |Condition        |
|----------------|----------------------|------------------------------|-----------------|
|x               |X座標（左位置）       |                              |                 |
|y               |Y座標（上位置）       |                              |                 |
|width           |幅                    |                              |                 |
|height          |高さ                  |                              |                 |
|ry              |角を丸める際の半径    | **_0_** , number             |                 |
|rx              |角を丸める際の半径    | **_0_** , number             |                 |
|fill            |塗の色（16進数表記）  |                              |                 |
|fill-opacity    |塗の不透明度          |                              |                 |
|stroke          |枠線の色（16進数表記）|                              |                 |
|stroke-width    |枠線の太さ            |                              |                 |
|(stroke-opacity)|枠線の不透明度        |                              |stroke-width == 0|
|x-stroke-type   |枠線のスタイル        | **_solid_** , dashed, dotted |                 |
|stroke-dasharray|破線のスタイル        | **_none_** , 2,2, 1,1        |                 |
|x-display       |可視設定              | **_true_** , false           |                 |
|x-id            |ShapeのID             | **_BLANK_** , string         |                 |
|x-desc          |Shapeの説明           | **_BLANK_** , string         |                 |
|id              |Shapeの内部識別ID     | "goog_000000000"             |                 |

## Text

### Container : `<g/>`

|Attribute            |Description                   |Value                                   |Condition      |
|---------------------|------------------------------|----------------------------------------|---------------|
|fill                 |テキストの色                  |                                        |               |
|fill-opacity         |塗の不透明度                  |                                        |               |
|stroke-width         |テキストの枠線の太さ          | **_0で固定_**                          |               |
|x-top                |テキスト全体の上位置（Y座標） |                                        |               |
|x-left               |テキスト全体の左位置（X座標） |                                        |               |
|x-width              |テキスト全体で最大の幅        |                                        |               |
|x-height             |テキスト全体の高さ            |                                        |               |
|font-size            |フォントサイズ                |                                        |               |
|font-weight          |フォントの太さ                | **_normal_** , bold                    |               |
|font-family          |フォントの種類                |                                        |               |
|font-style           |フォントの斜体スタイル        | **_normal_** , italic                  |               |
|text-decoration      |フォントの下線と取消線スタイル| **_none_** , underline , line-through  |               |
|text-anchor          |テキスト揃え(横)              | **_start_** , middle, end              |               |
|(x-line-height)      |行間(px)                      | number                                 |auto以外の場合 |
|(x-line-height-ratio)|行間(1行の高さに対する比率)   | **_BLANK (=auto)_** , number           |auto以外の場合 |
|(x-valign)           |テキスト揃え(縦)              | **_BLANK (=top)_**, top, center, middle|top以外の場合  |
|x-multiple           |複数行スタイル                |true,  **_false_**                      |               |
|x-display            |可視設定                      | **_true_** , false                     |               |
|x-id                 |ShapeのID                     | **_BLANK_** , string                   |               |
|x-desc               |Shapeの説明                   | **_BLANK_** , string                   |               |
|kerning              |文字間隔                      |**_auto_** , number                     |               |
|x-inline-format      |インラインスタイルの許可      |true,  **_false_**                      |               |
|id                   |Shapeの内部識別ID             | "goog_000000000"                       |               |

### Text Line: `<text/>`

|Attribute       |Description                   |Value                |Condition      |
|----------------|------------------------------|---------------------|---------------|
|x               |X座標（左位置）               |                     |               |
|y               |Y座標（上位置）               |                     |               |
|stroke          |テキストの枠線の色            | **_noneで固定_**    |               |
|fill            |テキストの塗り色              | **_inheritで固定_** |               |
|fill-opacity    |塗りの透明度                  |固定値               |               |
|text-decoration |フォントの下線と取消線スタイル|                     |               |
|xml:space       |空白を保持するかどうか        | **_preserveで固定_**|               |

## Ellipse

|Attribute       |Description           |Value                        |Condition        |
|----------------|----------------------|-----------------------------|-----------------|
|cx              |中点のX座標           |                             |                 |
|cy              |中点のY座標           |                             |                 |
|rx              |X軸半径の長さ         |                             |                 |
|ry              |Y軸半径の長さ         |                             |                 |
|fill            |塗の色（16進数表記）  |                             |                 |
|fill-opacity    |塗の不透明度          |                             |                 |
|stroke          |枠線の色（16進数表記）|                             |                 |
|stroke-width    |枠線の太さ            |                             |                 |
|(stroke-opacity)|枠線の不透明度        |                             |stroke-width == 0|
|x-stroke-type   |枠線のスタイル        | **_solid_** , dashed, dotted|                 |
|stroke-dasharray|破線のスタイル        | **_none_** , 2,2, 1,1       |                 |
|x-display       |可視設定              | **_true_** , false          |                 |
|x-id            |ShapeのID             | **_BLANK_** , string        |                 |
|x-desc          |Shapeの説明           | **_BLANK_** , string        |                 |
|id              |Shapeの内部識別ID     | "goog_000000000"            |                 |

## Line

|Attribute       |Description           |Value                        |Condition        |
|----------------|----------------------|-----------------------------|-----------------|
|x1              |始点のX座標           |                             |                 |
|y1              |始点のY座標           |                             |                 |
|x2              |終点のX座標           |                             |                 |
|y2              |終点のY座標           |                             |                 |
|fill            |塗の色（16進数表記）  | **_noneで固定_**            |                 |
|stroke          |枠線の色（16進数表記）|                             |                 |
|stroke-width    |枠線の太さ            |                             |                 |
|(stroke-opacity)|枠線の不透明度        |                             |stroke-width == 0|
|x-stroke-type   |枠線のスタイル        | **_solid_** , dashed, dotted|                 |
|stroke-dasharray|破線のスタイル        | **_none_** , 2,2, 1,1       |                 |
|x-display       |可視設定              | **_true_** , false          |                 |
|x-id            |ShapeのID             | **_BLANK_** , string        |                 |
|x-desc          |Shapeの説明           | **_BLANK_** , string        |                 |
|id              |Shapeの内部識別ID     | "goog_000000000"            |                 |

## Text Block

### Container : `<g/>`

|Attribute                   |Description                   |Value                                   |Condition          |Exsample                       |
|----------------------------|------------------------------|----------------------------------------|-------------------|-------------------------------|
|font-size                   |フォントサイズ                |                                        |                   |                               |
|font-weight                 |フォントの太さ                | **_normal_** , bold                    |x-multiple == false|                               |
|font-family                 |フォントの種類                |                                        |                   |                               |
|font-style                  |フォントの斜体スタイル        | **_normal_** , italic                  |x-multiple == false|                               |
|text-decoration             |フォントの下線と取消線スタイル| **_none_** or underline or line-through|x-multiple == false|                               |
|text-anchor                 |テキスト揃え(横)              | **_start_** , middle, end              |x-multiple == false|                               |
|(x-line-height)             |行間(px)                      | number                                 |x-multiple == true |                               |
|(x-line-height-ratio)       |行間(1行の高さに対する比率)   | **_BLANK (=auto)_** , number           |x-multiple == true |                               |
|(x-valign)                  |テキスト揃え(縦)              | **_BLANK (=top)_**, top, center, middle|x-multiple == true |                               |
|x-left                      |左位置                        |                                        |                   |                               |
|x-top                       |上位置                        |                                        |                   |                               |
|x-width                     |幅                            |                                        |                   |                               |
|x-height                    |高さ                          |                                        |                   |                               |
|fill                        |塗の色                        |固定値                                  |                   |                               |
|fill-opacity                |塗の不透明度                  |固定値                                  |                   |                               |
|x-multiple                  |複数行スタイル                |true,  **_false_**                      |                   |                               |
|x-format-type               |書式種別                      | **_none_**  , datetime, number, padding|x-multiple == false|                               |
|x-format-base               |基本書式                      | **_BLANK_** , string                   |x-multiple == false|"$ {value}" => 1000 -> "$ 1000"|
|(x-format-datetime-format)  |日付時刻の書式設定            |String format                           |x-multiple == false|"%Y/%m/%d"                     |
|(x-format-number-delimiter) |数値のカンマ区切り設定        |Boolean String separator                |x-multiple == false|"." => 1000 -> "1.000"         |
|(x-format-number-precision) |小数点以下の設定              |Number precision                        |x-multiple == false|"2" => 12.3456 -> 12.34        |
|(x-format-padding-length)   |字詰め長                      |Number length                           |x-multiple == false|"5" => "123" -> "00123"        |
|(x-format-padding-char)     |字詰め文字設定                |                                        |x-multiple == false|"0" => "123" -> "00123"        |
|(x-format-padding-direction)|字詰め方向                    | **_L_** , R                            |x-multiple == false|"L" => "123" -> "00123"        |
|x-value                     |デフォルト値                  | **_BLANK_** , string                   |                   |                               |
|x-display                   |可視設定                      | **_true_** , false                     |                   |                               |
|x-ref-id                    |参照するTblockのID            | **_BLANK_** , string                   |                   |                               |
|x-id                        |ShapeのID                     |                                        |                   |                               |
|x-desc                      |Shapeの説明                   | **_BLANK_** , string                   |                   |                               |
|kerning                     |文字間隔                      |**_auto_** , number                     |                   |                               |
|x-overflow                  |溢れたテキストの処理方法      |**_truncate_** , fit, expand            |                   |                               |
|x-inline-format             |インラインスタイルの許可      |true,  **_false_**                      |                   |                               |
|id                          |Shapeの内部識別ID             | "goog_000000000"                       |                   |                               |

### Body: `<rect/>`

|Attribute       |Description           |Value                        |Condition      |
|----------------|----------------------|-----------------------------|---------------|
|x               |X座標（左位置）       |                             |               |
|y               |Y座標（上位置）       |                             |               |
|width           |幅                    |                             |               |
|height          |高さ                  |                             |               |
|fill            |塗の色                |固定値                       |               |
|fill-opacity    |塗りの透明度          |固定値                       |               |
|stroke          |枠線の色              |固定値                       |               |
|stroke-width    |枠線の太さ            |固定値                       |               |

### ID: `<text/>`

|Attribute       |Description                   |Value                |Condition      |
|----------------|------------------------------|---------------------|---------------|
|x               |X座標（左位置）               |                     |               |
|y               |Y座標（上位置）               |                     |               |
|fill            |テキストの色                  |固定値               |               |
|fill-opacity    |塗の不透明度                  |固定値               |               |
|stroke          |テキストの枠線の色            |固定値               |               |
|font-size       |フォントサイズ                |固定値               |               |
|font-family     |フォントの種類                |固定値               |               |
|font-weigth     |フォントの種類                |固定値               |               |
|font-style      |フォントの斜体スタイル        |固定値               |               |
|text-anchor     |テキスト揃え                  |固定値               |               |
|text-decoration |フォントの下線と取消線スタイル|固定値               |               |

## List

### Container: `<g/>`

|Attribute            |Description      |Value                |Condition          |
|---------------------|-----------------|---------------------|-------------------|
|x                    |X座標（左位置）  |                     |                   |
|y                    |Y座標 （上位置） |                     |                   |
|width                |全体の幅         |                     |                   |
|height               |全体の高さ       |                     |                   |
|x-display            |可視設定         | **_true_** , false  |                   |
|x-header-enabled     |使用状態         | **_true_** , false  |                   |
|x-page-footer-enabled|使用状態         | **_true_** , false  |                   |
|x-footer-enabled     |使用状態         | **_true_** , false  |                   |
|x-id                 |ShapeのID        |                     |                   |
|x-desc               |Shapeの説明      | **_BLANK_** , string|                   |
|id                   |Shapeの内部識別ID| "goog_000000000"    |                   |
|x-changing-page      |改頁対象         | **_true_** , false  |Layout全体で一つ   |

### Face: `<rect/>`

|Attribute            |Description      |Value                |Condition          |
|---------------------|-----------------|---------------------|-------------------|
|x                    |X座標（左位置）  |                     |                   |
|y                    |Y座標 （上位置） |                     |                   |
|width                |幅               |                     |                   |
|height               |高さ             |                     |                   |
|fill                 |塗りの色         |固定値               |                   |
|fill-opacity         |塗りの透明度     |固定値               |                   |
|stroke               |枠線の色         |固定値               |                   |
|stroke-width         |枠線の太さ       |固定値               |                   |
|stroke-dasharray     |破線のスタイル   |固定値               |                   |
|(display)            |表示             | **_inline_** , none |                   |

### Id: `<text/>`

|Attribute       |Description                   |Value                |Condition      |
|----------------|------------------------------|---------------------|---------------|
|x               |X座標（左位置）               |                     |               |
|y               |Y座標 （上位置）              |                     |               |
|stroke          |テキストの枠線の色            | **_noneで固定_**    |               |
|fill            |テキストの色                  | **_inheritで固定_** |               |
|fill-opacity    |塗の不透明度                  |固定値               |               |
|(display)       |表示                          | **_inline_** ,none  |               |
|xml:space       |空白を保持するかどうか        | **_preserveで固定_**|               |

### Footer Section Container: `<g/>`

|Attribute       |Description                                                |Value                |Condition      |
|----------------|-----------------------------------------------------------|---------------------|---------------|
|x-top           |Y座標 （上位置）                                           |                     |               |
|x-height        |高さ （左位置）                                            |                     |               |
|transform       |translate(X座標, Y座標) rotate(角度, 中心X座標,  中心Y座標)|                     |               |
|(display)       |表示                                                       | **_inline_** ,none  |               |

### Page Footer Section Container: `<g/>`

|Attribute       |Description                                                |Value                |Condition      |
|----------------|-----------------------------------------------------------|---------------------|---------------|
|x-top           |Y座標 （上位置）                                           |                     |               |
|x-height        |高さ （左位置）                                            |                     |               |
|transform       |translate(X座標, Y座標) rotate(角度, 中心X座標,  中心Y座標)|                     |               |
|(display)       |表示                                                       | **_inline_** ,none  |               |

### Header Section Container: `<g/>`

|Attribute       |Description                                                |Value                |Condition      |
|----------------|-----------------------------------------------------------|---------------------|---------------|
|x-top           |Y座標 （上位置）                                           |                     |               |
|x-height        |高さ                                                       |                     |               |
|transform       |translate(X座標, Y座標) rotate(角度, 中心X座標,  中心Y座標)|                     |               |
|(display)       |表示                                                       | **_inline_** ,none  |               |

### Page Header Section Container: `<g/>`

|Attribute       |Description                                                |Value                |Condition      |
|----------------|-----------------------------------------------------------|---------------------|---------------|
|x-top           |Y座標（上位置）                                            |                     |               |
|x-height        |高さ                                                       |                     |               |
|transform       |translate(X座標, Y座標) rotate(角度, 中心X座標,  中心Y座標)|                     |               |
|(display)       |表示                                                       | **_inline_** ,none  |               |

### Detail Section Container: `<g/>`

|Attribute       |Description                                                |Value                |Condition      |
|----------------|-----------------------------------------------------------|---------------------|---------------|
|x-top           |Y座標（上位置）                                            |                     |               |
|x-height        |高さ                                                       |                     |               |
|transform       |translate(X座標, Y座標) rotate(角度, 中心X座標,  中心Y座標)|                     |               |
|(display)       |表示                                                       | **_inline_** ,none  |               |

## Image

|Attribute            |Description                                                |Value                        |Condition          |
|---------------------|-----------------------------------------------------------|-----------------------------|-------------------|
|x                    |X座標（左位置）                                            |                             |                   |
|y                    |Y座標（上位置）                                            |                             |                   |
|width                |幅                                                         |                             |                   |
|height               |高さ                                                       |                             |                   |
|xlink:href           |Data URI scheme:data:[<MIME-type>][;base64],<base64 encode>|jpeg, pngのみ対応            |                   |
|x-natural-width      |画像本来の幅                                               |                             |                   |
|x-natural-height     |画像本来の高さ                                             |                             |                   |
|x-display            |可視設定                                                   | **_true_** , false          |                   |
|x-id                 |ShapeのID                                                  | **_BLANK_** , string        |                   |
|x-desc               |Shapeの説明                                                | **_BLANK_** , string        |                   |
|id                   |Shapeの内部識別ID                                          | "goog_000000000"            |                   |
|x-bg                 |背景にする                                                 |未実装                       |                   |
|image-rendering      |画像描画方法(品質を重視)                                   | **_optimizeQualityで固定_** |                   |
|preserveAspectRatio  |縦横比を維持する(均等な拡縮を強制しない)                   | **_noneで固定_**            |                   |

## Page Number

### Container : `<g/>`

|Attribute       |Description                   |Value                                   |Condition          |Exsample                       |
|----------------|------------------------------|----------------------------------------|-------------------|-------------------------------|
|font-size       |フォントサイズ                |                                        |                   |                               |
|font-weight     |フォントの太さ                | **_normal_** , bold                    |                   |                               |
|font-family     |フォントの種類                |                                        |                   |                               |
|font-style      |フォントの斜体スタイル        | **_normal_** , italic                  |                   |                               |
|text-decoration |フォントの下線と取消線スタイル| **_none_** or underline or line-through|                   |                               |
|text-anchor     |テキスト揃え(横)              | **_start_** , middle, end              |                   |                               |
|x-left          |左位置                        |                                        |                   |                               |
|x-top           |上位置                        |                                        |                   |                               |
|x-width         |幅                            |                                        |                   |                               |
|x-height        |高さ                          |                                        |                   |                               |
|fill            |塗の色                        |固定値                                  |                   |                               |
|fill-opacity    |塗の不透明度                  |固定値                                  |                   |                               |
|x-format        |書式                          |String format                           |                   |"{page} / {total}" => "1 / 5"  |
|x-target        |カウント対象                  | **_BLANK_** , string (List ID)         |                   |                               |
|kerning         |文字間隔                      |**_auto_** , number                     |                   |                               |
|x-overflow      |溢れたテキストの処理方法      |**_truncate_** , fit, expand            |                   |                               |
|x-display       |可視設定                      | **_true_** , false                     |                   |                               |
|x-id            |ShapeのID                     | **_BLANK_** , string                   |                   |                               |
|x-desc          |Shapeの説明                   | **_BLANK_** , string                   |                   |                               |
|id              |Shapeの内部識別ID             | "goog_000000000"                       |                   |                               |

### Body: `<rect/>`

|Attribute       |Description           |Value                        |Condition      |
|----------------|----------------------|-----------------------------|---------------|
|x               |X座標（左位置）       |                             |               |
|y               |Y座標（上位置）       |                             |               |
|width           |幅                    |                             |               |
|height          |高さ                  |                             |               |
|fill            |塗の色                |固定値                       |               |
|fill-opacity    |塗りの透明度          |固定値                       |               |
|stroke          |枠線の色              |固定値                       |               |
|stroke-width    |枠線の太さ            |固定値                       |               |

### Label: `<text/>`

|Attribute       |Description                   |Value                |Condition      |
|----------------|------------------------------|---------------------|---------------|
|x               |X座標（左位置）               |                     |               |
|y               |Y座標（上位置）               |                     |               |
|fill            |テキストの色                  |固定値               |               |
|fill-opacity    |塗の不透明度                  |                     |               |
|stroke          |テキストの枠線の色            | **_noneで固定_**    |               |
|font-size       |フォントサイズ                |固定値               |               |
|font-family     |フォントの種類                |固定値               |               |
|font-weight     |フォントの太さ                |固定値               |               |
|font-style      |フォントの斜体スタイル        |固定値               |               |
|text-anchor     |テキスト揃え(横)              |固定値               |               |
|text-decoration |フォントの下線と取消線スタイル| **_noneで固定_**    |               |

## Image Block

### Container : `<g/>`

|Attribute                   |Description                   |Value                                   |Condition          |Exsample                       |
|----------------------------|------------------------------|----------------------------------------|-------------------|-------------------------------|
|x-left                      |左位置                        |                                        |                   |                               |
|x-top                       |上位置                        |                                        |                   |                               |
|x-width                     |幅                            |                                        |                   |                               |
|x-height                    |高さ                          |                                        |                   |                               |
|x-multiple                  |複数行スタイル                |true,  **_false_**                      |                   |                               |
|x-format-type               |書式種別                      | **_none_**  , datetime, number, padding|x-multiple == false|                               |
|x-format-base               |基本書式                      | **_BLANK_** , string                   |x-multiple == false|"$ {value}" => 1000 -> "$ 1000"|
|x-display                   |可視設定                      | **_true_** , false                     |                   |                               |
|x-id                        |ShapeのID                     |                                        |                   |                               |
|x-desc                      |Shapeの説明                   | **_BLANK_** , string                   |                   |                               |
|id                          |Shapeの内部識別ID             | "goog_000000000"                       |                   |                               |

### Body: `<rect />`

|Attribute       |Description           |Value                        |Condition      |
|----------------|----------------------|-----------------------------|---------------|
|x               |X座標（左位置）       |                             |               |
|y               |Y座標（上位置）       |                             |               |
|width           |幅                    |                             |               |
|height          |高さ                  |                             |               |
|fill            |塗の色                |固定値                       |               |
|fill-opacity    |塗りの透明度          |固定値                       |               |
|stroke          |枠線の色              |固定値                       |               |
|stroke-width    |枠線の太さ            |固定値                       |               |

### Mark: `<image/>`

|Attribute            |Description                                                |Value                        |Condition          |
|---------------------|-----------------------------------------------------------|-----------------------------|-------------------|
|x                    |X座標（左位置）                                            |                             |                   |
|y                    |Y座標（上位置）                                           |                             |                   |
|width                |幅                                                         |                             |                   |
|height               |高さ                                                       |                             |                   |
|xlink:href           |Data URI scheme:data:[<MIME-type>][;base64],<base64 encode>|固定値                       |                   |
|x-natural-width      |画像本来の幅                                               |                             |                   |
|x-natural-height     |画像本来の高さ                                             |                             |                   |
|display              |可視設定                                                   | **_true_** , false          |                   |
|opacity              |透明度                                                     |固定値                       |                   |
|image-rendering      |画像描画方法(品質を重視)                                   | **_optimizeQualityで固定_** |                   |
|preserveAspectRatio  |縦横比を維持する(均等な拡縮を強制しない)                   | **_noneで固定_**            |                   |

### ID: `<text/>`

|Attribute       |Description                   |Value                |Condition      |
|----------------|------------------------------|---------------------|---------------|
|x               |X座標（左位置）               |                     |               |
|y               |Y座標（上位置）               |                     |               |
|fill            |テキストの色                  |固定値               |               |
|fill-opacity    |塗の不透明度                  |固定値               |               |
|stroke          |テキストの枠線の色            |固定値               |               |
|font-size       |フォントサイズ                |固定値               |               |
|font-family     |フォントの種類                |固定値               |               |
|font-weigth     |フォントの種類                |固定値               |               |
|font-style      |フォントの斜体スタイル        |固定値               |               |
|text-anchor     |テキスト揃え                  |固定値               |               |
|text-decoration |フォントの下線と取消線スタイル|固定値               |               |
|(display)       |表示                          | **_inlineで固定_** |               |
