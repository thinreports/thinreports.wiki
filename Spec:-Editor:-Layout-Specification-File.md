## Output File Format

| Type | Default | Default Filename    | Extension Name | Encoding |
| ---- | :-----: | ------------------- | -------------- | -------- |
| HTML | Yes     | {filename}.tlf.html | `.html`        | UTF8     |
| CSV  |         | {filename}.tlf.csv  | `.csv`         | UTF8     |

## Output format of each Section in HTML

### Layout Section

| Type | Width | Height | Orientation | Top margin | Bottom margin | Left margin | Right margin |
| ---- | ----: | -----: | ----------- | ---------: | ------------: | ----------: | -----------: |
| A4   | 100.0 | 100.0  | Portrait    | 20.0       | 20.0          | 20.0        | 20.0         |

### Section of each Basic Shape

Basic Shapes are Rectangle, Ellipse, Line, Text, Image.

| ID   | Type      | Display | Description |
| ---- | --------- | :-----: | ----------- |
| id   | Rectangle | Yes     |  |

### Text Block Section

<table>
  <tr>
    <th>ID</th>
    <th>Referencing ID</th>
    <th>Display</th>
    <th>Multiple Line</th>
    <th>Default</th>
    <th colspan="3">Format</th>
    <th>Description</th>
  </tr>
  <tr>
    <td rowspan="2">id</td>
    <td rowspan="2">target-id</td>
    <td rowspan="2" align="center">Yes</td>
    <td rowspan="2" align="center">No</td>
    <td rowspan="2">value</td>
    <td>Base</td>
    <td>Type</td>
    <td>Value</td>
    <td rowspan="2"></td>
  </tr>
  <tr>
    <td>¥{value}</td>
    <td>Number Format</td>
    <td>Delimiter=[,]/Decimal Place=0</td>
  </tr>
</table>

### Page Number Section

| Format          | ID  | Display | Counted Target | Description |
| --------------- | --- | :-----: | -------------- | ----------- |
| {page}/{total}  | id  | Yes     | Report         |  |

### Image Block Section

| ID  | Display | Description |
| --- | :-----: | ----------- |
| id  | Yes     |  |

### List Section

| ID  | Display | Page Break | Header | Page Footer | Footer | Description |
| --- | :-----: | :--------: | :----: | :---------: | :----: | ----------- |
| id  | Yes     | Yes        | Yes    | Yes         | Yes    |  |

## Internal

### Related Codes, Templates

|       | Path  |
| ----- | ----- |
| Codes | [thinreports-editor/src/app/layout/document/*](https://github.com/thinreports/thinreports-editor/tree/master/src/app/layout/document) |
| Soy Template for HTML | [thinreports-editor/src/app/layout/document/templates/html.soy](https://github.com/thinreports/thinreports-editor/tree/master/src/app/layout/document/templates/html.soy) |

### How to compile html.soy to create html.soy.js

    $ cd thinreports-editor/
    $ rake dev:build_template

See [README of thinreports/thinreports-editor](https://github.com/thinreports/thinreports-editor/blob/master/README.md) for further details.

### Schema of Template data

These data are used at [thinreports-editor/src/app/layout/document/base.js](https://github.com/thinreports/thinreports-editor/blob/master/src/app/layout/document/base.js#L78-L373).

#### Meta

```javascript
{
  title: "Title",
  fileName: "test.tlf"
}
```

#### Paper

```javascript
{
  type: "A4",
  orientation: "landscape",
  width: "100",
  height: "100"
}
```

#### Shapes

```javascript
[
  { type: "s-tblock", name: "Text Block", shapes: [{　id: "text", display: "Yes"　},]　},
  { type: "s-iblock", name: "Image Block", shapes: [{}] },
  { type: "s-pageno", name: "Page Number", shapes: [{}] },
  { type: "basic", name: "Basic", shapes: [{}] },
  {
    type: "s-list",
    name: "List",
    shapes: [
      {
        id: "list",
        display: "Yes",
        sections: [
          { name: "Header", shapes: [{ type: "s-tblock",... }] },
        ]
      },
    ]
  },
]
```