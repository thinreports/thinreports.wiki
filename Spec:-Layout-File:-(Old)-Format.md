----

**This is specification of the deprecated old format. One of the latest format is [[here|Spec: Layout File: Format]].**

----

## File

| Content Type     | Encoding       | Extension Name |
| ---------------- | -------------- | -------------- |
| application/json | UTF8           | `.tlf`         |

## Structure

```json
{
  "version":           "0.0.0",
  "finger-print":      000,
  "config": {
    "title":           "Report Title",
    "page": {
      "paper-type":    "A4",
      "width":         0.0,
      "height":        0.0,
      "orientation":   "landscape",
      "margin-top":    0.0,
      "margin-bottom": 0.0,
      "margin-left":   0.0,
      "margin-right":  0.0,
    }
  },
  "svg": "<svg><g class=\"canvas\">...</g></svg>",
  "state": {
    "layout-guide": [{ "type": "x", "position": 0.0 },,,],
  }
}
```

### Deprecated Attributes

Since `0.8.0`:
  * `config: option`

Since `0.7.0`:
  * `config: option: pxd`

Since `0.6.0.pre3`:
  * `updated-at`
  * `built-at`
  * `encoding`

## Attributes

| Attribute    | Description | Type of Value | Allow Blank | Parent |
| ------------ | ----------- | ------------- | :---------: | ------ |
| version      | Version of Editor which was used on last editing | Number | No ||
| finger-print | Hashed value of the data containing Layout definition and Layout settings | String | No ||
| config       | Attributes for Layout settings | Hash | No ||
| title        | Report title   | String | Yes | config |
| page         | [Attributes for Page settings ](#config-page-attributes) | Hash | No | config |
| svg          | [[Layout (SVG) and Shapes|Spec: Layout File: (Old) Format for SVG and Shape]] | String | No ||
| state        | Last states of Editor | Hash | No ||
| layout-guide | [Attributes for position of Layout Guide](#state-attributes-for-each-layout-guide) | Array | No | state |

### Config: Page Attributes

| Attribute     | Description       | Type of Value                                      | Allow Blank |
| ------------- | ----------------- | -------------------------------------------------- | :---------: |
| paper-type    | Paper size        | "A4", "A3", "B4", "B5", "B4_ISO", "B5_ISO", "user" | No |
| width         | Paper width (px)  | "", Float(0.0)                                     | If paper-type is "user" then No else Yes |
| height        | Paper height (px) | "", Float(0.0)                                     | If paper-type is "user" then No else Yes |
| orientation   | Paper orientation | "landscape", "portrait"                            | No |
| margin-top    | Top margin        | Float(0.0)                                         | No |
| margin-bottom | Bottom margin     | Float(0.0)                                         | No |
| margin-left   | Left margin       | Float(0.0)                                         | No |
| margin-right  | Right margin      | Float(0.0)                                         | No |

### State: Attributes for each Layout Guide

| Attribute | Description        | Type of Value | Allow Blank |
| --------- | ------------------ | ------------- | :---------: |
| type      | Direction of Guide | "x", "y"      | No |
| position  | Position of Guide  | Float(0.0)    | No |