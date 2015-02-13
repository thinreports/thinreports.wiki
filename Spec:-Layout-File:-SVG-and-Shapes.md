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
| svg           | Minimum required SVG attributes  |                     | |
| tag           | SVG tag name                     |                     | svg |
| attrs         | key-value of each attribute      |                     | svg |
| svg_attr_name | SVG attributes                   |                     | attrs |

### Spec of: Static Image

```
<!--SHAPE
{
  "type": "s-image",
  "id": "image",
  "desc": "description ...",
  "display": "true",
  "background": "false",
  "svg": {
    "tag": "rect",
    "attrs": {
      "svg_attr_key": svg_attr_value,
           :
    }
  }
}
SHAPE-->
```

| Attribute     | Description                                   | Available Values      | Parent |
| ------------- | --------------------------------------------- | --------------------- | :----: |
| background    | Set as background image (**Not implemented**) | false (default), true |        |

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
      "svg_attr_key": svg_attr_value,
           :
    },
    "content": "",
  }
}
SHAPE-->
```

| Attribute     | Description                      | Available Values    | Parent |
| ------------- | -------------------------------- | ------------------- | :----: |
| line-height   | Line height                      | "", Number          | |
| valign        | Vertical align                   | "" (Same as top), top, center, bottom | |
| box           | Bounds of box                    | Hash `{ "x": Float, "y": Float, "width": Float, "height": Float }` | |
| inline-format | If true, inline format will be enabled (Available since 0.8) | false (default), true | |
| text          | Text of each line                | Array `["foo", "bar"]` | |
| content       | Child SVG elements               |                     | svg |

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
      "svg_attr_key": svg_attr_value,
           :
    }
  }
}
SHAPE-->
```

| Attribute     | Description          | Available Values    | Parent |
| ------------- | -------------------- | ------------------- | :----: |
| position-x    | Horizontal position  | "" (Same as left), left, center, right | |
| position-y    | Vertical position    | "" (Same as top), top, center, bottom  | |
| box           | Bounds of box        | Hash `{ "x": Float, "y": Float, "width": Float, "height": Float }` |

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
    "base": "Current date: {value}",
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
      "svg_attr_key": svg_attr_value,
           :
    }
  }
}
SHAPE-->
```

| Attribute     | Description                     | Available Values    | Parent |
| ------------- | ------------------------------- | ------------------- | :----: |
| ref-id        | ID of the referenced Text-block | String              |  |
| value         | Default value                   | String              |  |
| multiple      | If true, will be rendered in Multiple-line mode | true, false (default) |  |
| line-height   | Text line height                | "", Float           |  |
| valign        | Vertical align                  | "" (Same as top), top, center, bottom |  |
| overflow      | Rendering rules for content overflows from its box | "" (Same as truncate), truncate, fit, expand |  |
| word-wrap     | Rendering rules for breaking line by words | "" (Same as [default setting each locale](https://github.com/thinreports/thinreports-editor/blob/master/src/locales/en.js#L20)), none, break-word |  |
| box           | Bounds of box                   | Hash `{ "x": Float, "y": Float, "width": Float, "height": Float }` |  |
| inline-format | If true, inline format will be enabled (Available since 0.8) | false (default), true |  |
| format        | Attributes for simple text formatting |                 |  |
| base          | String for basic format. `{value}` mark will be replaced by the raw value | "" (defalt), String | format |
| type          | Type of custom format           | "" (This is means that the format is disabled), datetime, number, padding | format |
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
      "svg_attr_key": svg_attr_value,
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
