## File

| Content Type     | Encoding       | Extension Name |
| ---------------- | -------------- | -------------- |
| application/json | UTF8           | `.tlf`         |

## Structure

```json
{
  "version":           "0.0.0",
  "finger-print":      "number",
  "config": {
    "title":           "商品伝票一覧",
    "page": {
      "paper-type":    "A4",
      "width":         "000",
      "height":        "000",
      "orientation":   "landscape",
      "margin-top":    "20",
      "margin-bottom": "20",
      "margin-left":   "20",
      "margin-right":  "20",
    }
  },
  "svg": "<svg ...><g class=\"canvas\">...</g></svg>",
  "state": {
    "layout-guide": [{"type": "x", "position": 100},,,],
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

| Attribute    | Description | Type of Value | Required | Parent |
| ------------ | ----------- | ------------- | :------: | ------ |
| version      | 直近の編集に使われた Editor のバージョン | Number | Yes ||
| finger-print | レイアウト定義とページ設定値を結合したデータのハッシュ値 | String | Yes ||
| config       | レイアウト設定を格納 | Hash | Yes ||
| title        | ページタイトル   | String | No | config |
| page         | [ページ設定を格納](#config-page-attributes) | Hash | Yes | config |
| svg          | [[レイアウト（SVG）とシェイプ情報|Spec: Layout File: SVG and Shapes]] | String | Yes ||
| state        | 直近の Editor の状態を格納 | Hash | No ||
| layout-guide | [レイアウトガイドの位置情報](#state-each-layout-guide-attributes) | Array | No | state |

### Config: Page Attributes

| Attribute     | Description  | Type of Value | Required |
| ------------- | -------------| ------------- | :------: |
| paper-type    | 用紙サイズ     | "A4","A3","B4","B5","B4_ISO","B5_ISO","user" | Yes |
| width         | 用紙幅 (px)   | ""(default),Float(0.0) | paper-type == "user" |
| height        | 用紙高さ (px) | ""(default),Float(0.0) | paper-type == "user" |
| orientation   | 用紙の向き     | "landscape","portrait" | Yes |
| margin-top    | 用紙の上余白   | Float(0.0) | Yes |
| margin-bottom | 用紙の下余白   | Float(0.0) | Yes |
| margin-left   | 用紙の左余白   | Float(0.0) | Yes |
| margin-right  | 用紙の右余白   | Float(0.0) | Yes |

### State: Each Layout Guide Attributes

| Attribute | Description | Type of Value | Required |
| --------- | ----------- | ------------- | :------: |
| type      | レイアウトガイドの種類 | "x","y" | Yes |
| position  | レイアウトガイドの位置 | Float(0.0) | Yes |
