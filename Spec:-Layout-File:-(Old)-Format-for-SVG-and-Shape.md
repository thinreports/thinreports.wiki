----

**This is specification of the deprecated old format. One of the latest format is [[here|Spec: Layout File: Format]].**

----

## Introduction

This is description about specification of `svg` attribute in [[Layout File|Spec: Layout file: (Old) Format]].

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
  "line-height-ratio": 2.5,
  "valign": "top",
  "box":{
    "x": 100.0,
    "y": 100.0,
    "width": 100.0,
    "height": 100.0
  },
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
| line-height   | Line height                      | "", Float           | |
| line-height-ratio | Line height ratio            | "", Float           | |
| valign        | Vertical align                   | "" (Same as top), top, center, bottom | |
| box           | Bounds of box                    | Hash `{ "x": Float, "y": Float, "width": Float, "height": Float }` | |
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
  "line-height-ratio": 2.5,
  "valign": "top",
  "overflow": "truncate",
  "word-wrap": "break-word",
  "box":{
    "x": 100,
    "y": 100,
    "width": 100,
    "height": 100
  },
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
| line-height   | Text line height                | "", Float           | |
| line-height-ratio | Text line height ratio      | "", Float           | |
| valign        | Vertical align                  | "" (Same as top), top, center, bottom |  |
| overflow      | Rendering rules for content overflows from its box | "" (Same as truncate), truncate, fit, expand |  |
| word-wrap     | Rendering rules for breaking line by words | "" (Same as [default setting each locale](https://github.com/thinreports/thinreports-editor/blob/master/src/locales/en.js#L20)), none, break-word |  |
| box           | Bounds of box                   | Hash `{ "x": Float, "y": Float, "width": Float, "height": Float }` |  |
| format        | Attributes for simple text formatting |                 |  |
| base          | String for basic format. `{value}` mark will be replaced by the raw value | "" (defalt), String | format |
| type          | Type of custom format           | "" (This is means that the format is disabled), datetime, number, padding | format |
| datetime      | Attributes for datetime format. This section is only required when type is 'datetime' | See [Datetime Format](#datetime-format) | format |
| number        | Attributes for number format. This section is only required when type is 'number' | See [Number Format](#number-format) | format |
| padding       | Attributes for character-padding format. This section is only required when type is 'padding' | See [Character-padding Format](#character-padding-format) | format |

##### Datetime Format

| Attribute | Description      | Available Values  | Parent | 
| --------- | ---------------- | ----------------- | :----: |
| format    | Datetime format  | String. See [Time#strftime of ruby](http://ruby-doc.org//core-2.2.0/Time.html#method-i-strftime) for further available formats | datetime |

##### Number Format

| Attribute | Description          | Available Values    | Parent | 
| --------- | -------------------- | ------------------- | :----: |
| delimiter | Delimiter            | String              | number |
| precision | Precision of decimal | 0 (default), Number | number |

##### Character-padding Format

| Attribute | Description                  | Available Values      | Parent  | 
| --------- | ---------------------------- | --------------------- | :-----: |
| length    | Character length for padding | 0 (default), Number   | padding |
| char      | Character for padding        | "0" (default), String | padding |
| direction | Direction of paddin          | "L" (default), "R"    | padding |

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

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| content-height      | Height of whole list - Height of header | Float |  |
| page-break          | If true, automatic page break is enabled | true (default), false |  |
| header-enabled      | If true, header is visible      | true (default), false |  |
| page-header-enabled | If true, page header is visible | true (default), false |  |
| page-footer-enabled | If true, page footer is visible | true (default), false |  |
| footer-enabled      | If true, footer is visible      | true (default), false |  |
| header              | Header section                  | See [Header](#header) |  |
| page-header         | Page Header section             | See [Page Header](#page-header) |  |
| detail              | Body section of list            | See [Detail](#detail) |  |
| page-footer         | Page Footer section             | See [Page Footer](#page-footer) |  |
| footer              | Footer section                  | See [Footer](#footer) |  |
| sections            | Custom sections (Currentry not plemented) |             |  |

##### Header

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| svg                 | Minimum required SVG attributes |                       | header | 
| tag                 | "g" (This is fixed)             | "g"                   | header |
| content             | Child SVG elements              |                       | header | 
| attrs               | Key-value of each attribute     |                       | header |

##### Page Header

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| svg                 | Minimum required SVG attributes |                       | page-header | 
| tag                 | "g" (This is fixed)             | "g"                   | page-header |
| content             | Child SVG elements              |                       | page-header | 
| attrs               | Key-value of each attribute     |                       | page-header |

##### Detail

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| height              | Row height                      | Float                 | detail |
| translate           | Position of inserting           | Float                 | detail |
| svg                 | Minimum required SVG attributes |                       | detail |
| tag                 | "g" (This is fixed)             | "g"                   | detail |
| content             | Child SVG elements              |                       | detail | 
| attrs               | Key-value of each attribute     |                       | detail |

##### Page Footer

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| height              | Row height                      | Float                 | page-footer |
| translate           | Position of inserting           | Float                 | page-footer |
| svg                 | Minimum required SVG attributes |                       | detail |
| tag                 | "g" (This is fixed)             | "g"                   | detail |
| content             | Child SVG elements              |                       | detail | 
| attrs               | Key-value of each attribute     |                       | detail |

##### Footer

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| height              | Row height                      | Float                 | footer |
| translate           | Position of inserting           | Float                 | footer |
| svg                 | Minimum required SVG attributes |                       | footer |
| tag                 | "g" (This is fixed)             | "g"                   | footer |
| content             | Child SVG elements              |                       | footer | 
| attrs               | Key-value of each attribute     |                       | footer |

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

| Attribute           | Description                     | Available Values      | Parent |
| ------------------- | ------------------------------- | --------------------- | :----: |
| box                 | Bounds of box `{ "x": Float, "y": Float, "width": Float, "height": Float }` |  |
| format              | Format of page number           | String                |  |
| overflow            | Rendering rules for content overflows from its box | "" (Same as truncate), truncate, fit, expand |  |
| target              | Target for counting             | "" (Same as report), "report", ID of list |  |
