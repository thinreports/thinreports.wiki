## Introduction

This is description about specification of `svg` attribute in [[Layout File|Spec: Layout File]].

## Summary

* Contents of `<svg>` is set
* Attributes of each Shape that was formatted in JSON, like `<!--SHAPE{...}SHAPE-->`, has been inserted over the source tag
* Each Shape tag (Source tag) has been commented out like `<!--LAYOUT<rect></rect>LAYOUT-->`

Example:

```
<svg xmlns="http://www.w3.org/2000/svg">
  <g class="canvas">
    <!--SHAPE{"type":"s-tblock","id":"single_line_right","display":"true", ... }SHAPE-->
    <!--LAYOUT<g class="s-tblock" x-id="single_line_right"><rect class="s-tblock-box">...</g>LAYOUT-->
  </g>
</svg>
```

## Shape Layout for Editor

### Summary

  * This is for restoring the Layout of Shape when edit in the Editor
  * To SVG tag of all shapes with ID attribute

Example:

```
<!--LAYOUT<g x-id="foo">...</g>LAYOUT-->
```

## Shape Attributes for Generator

### Summary

  * This is for parsing attributes of Shape by [Generator](https://github.com/thinreports/thinreports-generator)
  * Attributes for each Shape with ID attribute that was formatted in JSON

Example:

```
<!--SHAPE{"id":"foo",...}SHAPE-->
```

### Level

| Syntax         | Level |
| -------------- | :---: |
| `<!--SHAPE{`   |   1   |
| `<!---SHAPE{`  |   2   |
| `<!----SHAPE{` |   3   |

Example:

```
<!--SHAPE{        # Lv.1
  <!---SHAPE{     # Lv.2
    <!----SHAPE{  # Lv.3
      :
    }SHAPE---->
  }SHAPE--->
}SHAPE-->
```

**NOTE:** Must not contain a line break.

### Spec of: Basic Shapes

```
<!--SHAPE
{
  "type": "s-rect",
  "id": "rect_1",
  "desc": "description ...",
  "display": "true",
  "svg": {
    "tag": "rect",
    "attrs": {
      "svg_attr_name": svg_attr_value,
           :
    }
  }
}
SHAPE-->
```

| Attribute     | Description                      | Available Values    | Parent |
| ------------- | -------------------------------- | ------------------- | :----: |
| type          | Type of Shape                    | s-tblock, s-rect, s-ellipse, s-line, s-text, s-image, s-ibock, s-pageno, s-list | |
| id            | ID                               |                     | |
| desc          | Description                      |                     | |
| display       | Visibility                       | true (default), false | |
| svg           | SVG Attributes                   |                     | |
| tag           | SVG tag name                     |                     | svg |
| attrs         | key-value of each attribute      |                     | svg |
| svg_attr_name | Minimum necessary SVG attributes |                     | attrs |

### Spec of: Static Image

```
<!--SHAPE
{
  "type": "s-image",
  "id": "image",
  "desc": "説明",
  "display": "true",
  "background": "false",
  "svg": {
    "tag": "rect",
    "attrs": {
      "svgAttrKey": [svgAttrValue],
           :
    }
  }
}
SHAPE-->
```

|Structure          |Description     |Value            |Depth|
|-------------------|----------------|-----------------|-----|
|background         |背景へ（未実装）|**_false_**, true|0    |

### Spec of: Static Text

```
<!--SHAPE
{
  "type": "s-text",
  "id": "text_1",
  "desc": "description ...",
  "display": "true",
  "line-height": 20.0,
  "valign": "top",
  "box":{
    "x": 100.0,
    "y": 100.0,
    "width": 100.0,
    "height": 100.0
  },
  "inline-format": "false",
  "text":["hoge","foo"],
  "svg": {
    "tag": "g",
    "attrs": {
      "svgAttrKey": [svgAttrValue],
           :
    },
    "content": "",
  }
}
SHAPE-->
```

|Structure          |Description                                                 |Value                                                                         |Depth|
|-------------------|------------------------------------------------------------|------------------------------------------------------------------------------|-----|
|content            |子要素                                                      |**_BLANK_**, ANY                                                              |1    |
|line-height        |行間(一行の高さ)                                            |**_BLANK_**, NUMBER                                                           |0    |
|valign             |box内の縦方向の配置                                         |**_BLANK (=top)_**, top, center, bottom                                       |0    |
|box                |描画時の領域を表す情報                                      |{<br>"x": number,<br>"y": number,<br>"width": number,<br>"height": number<br>}|0    |
|inline-format      |インラインスタイルの許可                                    |**_false_**, true                                                             |0    |
|text               |テキスト内容が保持されている配列であり、要素数 == 行数となる|Array                                                                         |0    |

### Spec of: Image Block

```
<!--SHAPE
{
  "type": "s-iblock",
  "id": "block_1",
  "desc": "description ...",
  "display": "true",
  "position-x": "left",
  "position-y": "top",
  "box":{
    "x": 100,
    "y": 100,
    "width": 100,
    "height": 100
  },
  "svg": {
    "tag": "image",
    "attrs": {
      "svgAttrKey": [svgAttrValue],
           :
    }
  }
}
SHAPE-->
```

|Structure          |Description           |Value                                                                         |Condition|Depth|
|-------------------|----------------------|------------------------------------------------------------------------------|---------|-----|
|position-x         |box内の横方向の配置   |**_BLANK (=left)_**, left, center, right                                      |         |0    |
|position-y         |box内の縦方向の配置   |**_BLANK (=top)_**, top, center, bottom                                       |         |0    |
|box                |描画時の領域を表す情報|{<br>"x": number,<br>"y": number,<br>"width": number,<br>"height": number<br>}|         |0    |

#### Spec of: Text Block

```
<!--SHAPE
{
  "type": "s-tblock",
  "id": "block_1",
  "desc": "description ...",
  "ref-id": "block_2",
  "value": "0",
  "display": "true",
  "multiple": "false",
  "line-height": 20.0,
  "valign": "top",
  "overflow": "truncate",
  "word-wrap": "break-word",
  "box":{
    "x": 100,
    "y": 100,
    "width": 100,
    "height": 100
  },
  "inline-format": "false",
  "format": {
    "base": "\ {value}",
    "type": "datetime",
    "datetime": {
      "format": "%Y/%m/%d"
    },
          or
    "number": {
      "delimiter": ",",
      "precision ": 3
    },
          or
    "padding": {
      "length": 5,
      "char": 0,
      "direction": "L"
    },
  },
  "svg": {
    "tag": "textArea",
    "content": "",
    "attrs": {
      "svgAttrKey": [svgAttrValue],
           :
    }
  }
}
SHAPE-->
```

|Structure          |Description                              |Value                                                                         |Condition                  |Depth|
|-------------------|-----------------------------------------|------------------------------------------------------------------------------|---------------------------|-----|
|ref-id             |参照するTblockShapeID。                  |**_BLANK_**, ANY                                                              |                           |0    |
|value              |デフォルト値                             |**_BLANK_**, ANY                                                              |                           |0    |
|multiple           |複数行                                   |true, **_false_**                                                             |                           |0    |
|line-height        |行間(一行の高さ)                         |**_BLANK_**, NUMBER                                                           |                           |0    |
|valign             |box内の縦方向の配置                      |**_BLANK (=top)_**, top, center, bottom                                       |                           |0    |
|overflow           |溢れたときの処理方法                     |**_BLANK (=truncate)_**, truncate, fit, expand                                |                           |0    |
|word-wrap          |単語途中の改行設定                       |**_BLANK (=ja: none, en: break-word)_**, none, break-word                     |                           |0    |
|box                |描画時の領域を表す情報                   |{<br>"x": number,<br>"y": number,<br>"width": number,<br>"height": number<br>}|                           |0    |
|inline-format      |インラインスタイルの許可                 |**_false_**, true                                                             |                           |0    |
|format             |簡易書式設定                             |                                                                              |                           |0    |
|base               |基本書式 ※ `{value}` に値が埋め込まれる |**_BLANK_**, ANY                                                              |                           |1    |
|type               |書式種別                                 |**_BLANK_**, datetime, number, padding                                        |                           |2    |
|datetime           |[日付時刻関連の書式設定を参照](#datetime)|                                                                              |type == 'datetime' のみ存在|2    |
|number             |[数値関連の書式設定を参照](#number)      |                                                                              |type == 'number' のみ存在  |2    |
|padding            |[文字詰め関連の書式設定を参照](#padding) |                                                                              |type == 'padding' のみ存在 |2    |

##### Datetime

|Structure          |Description|Value            |Condition                  |Depth|
|-------------------|-----------|-----------------|---------------------------|-----|
|format             |書式       |**_BLANK_**, ANY |type == 'datetime' のみ存在|3    |

##### Number

|Structure          |Description     |Value            |Condition                  |Depth|
|-------------------|----------------|-----------------|---------------------------|-----|
|delimiter          |カンマ区切り設定|**_BLANK_**, ANY |type == 'number' のみ存在  |3    |
|precision          |小数点書式設定  |**_0_**, NUMBER  |type == 'number' のみ存在  |3    |

##### Padding

|Structure          |Description |Value            |Condition                  |Depth|
|-------------------|------------|-----------------|---------------------------|-----|
|length             |字詰めの長さ|**_0_**, NUMBER  |type == 'padding' のみ存在 |3    |
|char               |字詰め文字  |**_0_**, NUMBER  |type == 'padding' のみ存在 |3    |
|direction          |字詰め方向  |**_L_**, R       |type == 'padding' のみ存在 |3    |

### Spec of: List

```
<!--SHAPE
{
  "type": "s-list",
  "id": "list_1",
  "desc": "description ...",
  "display": "true",
  "content-height": 100,
  "page-break":"true",
  "header-enabled": "true",
  "page-header-enabled": "true",
  "page-footer-enabled": "true",
  "footer-enabled": "true",
  "header": {
    "height": 10,
    "translate":{ "x": 100, "y": 100 },
    "svg ": {
      "tag": "g",
      "content": "…"
    }
  },
  "page-header": {
    "height": 10,
    "translate":{ "x": 100, "y": 100 },
    "svg ": {
      "tag": "g",
      "content": "…"
    }
  },
  "detail": {
    "height": 10,
    "translate":{ "x": 100, "y": 100 },
    "svg": {
      "tag": "g",
      "content": "…"
    }
  },
  "page-footer": {
    "height": 10,
    "translate":{ "x": 100, "y": 100 },
    "svg ": {
      "tag": "g",
      "content": "…"
    }
  },
  "footer": {
    "height": 10,
    "translate":{ "x": 100, "y": 100 },
    "svg ": {
      "tag": "g",
      "content": "…"
    }
  },
  // Feature in next major version
  "sections": {
    "section_id": {
      "height": 10,
      "translate":{ "x": 100, "y": 100 },
      "svg ": {
        "tag": "g",
        "content": "…"
      }
    },
    "section_id": {"…"},
    "section_id": {"…"}
    }
  },
  "svg": {
    "tag": "g",
    "attrs": {}
  }
}
SAHPE-->
```


|Structure          |Description                                               |Value            |Depth|
|-------------------|----------------------------------------------------------|-----------------|-----|
|content-height     |有効な高さ（全体の高さ－ヘッダーの高さ）                  |NUMBER           |0    |
|page-break         |改ページ対象                                              |**_true_**, false|0    |
|header-enabled     |ヘッダーの有無                                            |**_true_**, false|0    |
|page-header-enabled|ページヘッダーの有無                                      |**_true_**, false|0    |
|page-footer-enabled|ページフッターの有無                                      |**_true_**, false|0    |
|footer-enabled     |フッターの有無                                            |**_true_**, false|0    |
|header             |[ヘッダー情報を参照](#header)                             |                 |0    |
|page-header        |[ページヘッダー情報を参照](#page-header)                    |                 |0    |
|detail             |[詳細部を参照](#detail)                                   |                 |0    |
|page-footer        |[ページフッター（各ページの末尾に表示）を参照](#page-footer)|                 |0    |
|footer             |[リストフッター（最終行の末尾に表示）を参照](#footer)      |                 |0    |
|sections           |未実装                                                    |                 |0    |
|svg                |帳票Parse時に作成される実際のSVG定義                      |                 |0    |
|tag                |SVGタグ名g固定                                            |                 |1    |
|attrs              |SVGタグの属性(空)                                         |                 |1    |

##### Header

|Structure          |Description                           |Value            |Depth|
|-------------------|--------------------------------------|-----------------|-----|
|svg                |SVG                                   |                 |1    |
|tag                |SVGコンテナタグg固定                  |                 |2    |
|content            |SVGレイアウト( Shape Structure 要変換)|**_BLANK_**, ANY |2    |
|attrs              |SVGタグの属性                         |                 |2    |

##### Page Header

|Structure          |Description                           |Value            |Depth|
|-------------------|--------------------------------------|-----------------|-----|
|svg                |SVG                                   |                 |1    |
|tag                |SVGコンテナタグg固定                  |                 |2    |
|content            |SVGレイアウト( Shape Structure 要変換)|**_BLANK_**, ANY |2    |
|attrs              |SVGタグの属性                         |                 |2    |

##### Detail

|Structure          |Description                           |Value            |Depth|
|-------------------|--------------------------------------|-----------------|-----|
|height             |一行の高さ                            |NUMBER           |1    |
|translate          |現在のTranslate情報                   |NUMBER           |1    |
|svg                |SVG                                   |                 |1    |
|tag                |SVGコンテナタグg固定                  |                 |2    |
|content            |SVGレイアウト( Shape Structure 要変換)|**_BLANK_**, ANY |2    |

##### Page Footer

|Structure          |Description                            |Value            |Depth|
|-------------------|---------------------------------------|-----------------|-----|
|height             |高さ(Pixel)                            |NUMBER           |1    |
|translate          |一行目の底辺に位置するようなtranslate値|NUMBER           |1    |
|svg                |SVG                                    |                 |1    |
|tag                |SVGコンテナタグg固定                   |                 |2    |
|content            |SVGレイアウト( Shape Structure 要変換) |**_BLANK_**, ANY |2    |

##### Footer

|Structure          |Description                            |Value            |Depth|
|-------------------|---------------------------------------|-----------------|-----|
|height             |高さ(Pixel)                            |NUMBER           |1    |
|translate          |一行目の底辺に位置するようなtranslate値|NUMBER           |1    |
|svg                |SVG                                    |                 |1    |
|tag                |SVGコンテナタグg固定                   |                 |2    |
|content            |SVGレイアウト( Shape Structure 要変換) |**_BLANK_**, ANY |2    |

#### Spec of: Page Number

```
<!--SHAPE
{
  "type": "s-pageno",
  "id": "",
  "display": "true",
  "desc": "description ...",
  "box":{
    "x": 100,
    "y": 100,
    "width": 100,
    "height": 100
  },
  "format": "{page} / {total}",
  "overflow": "truncate",
  "target": "",
  "svg": {
    "attrs": {
      "svgAttrKey": [svgAttrValue],
           :
    }
  }
}
SHAPE-->
```

|Structure          |Description           |Value                                                                         |Depth|
|-------------------|----------------------|------------------------------------------------------------------------------|-----|
|box                |描画時の領域を表す情報|{<br>"x": number,<br>"y": number,<br>"width": number,<br>"height": number<br>}|0    |
|format             |書式                  |**_BLANK_**, ANY                                                              |0    |
|overflow           |溢れたときの処理方法  |**_BLANK (=truncate)_**, truncate, fit, expand                                |0    |
|target             |カウント対象          |**_BLANK (=report)_**, List ID                                                |0    |
