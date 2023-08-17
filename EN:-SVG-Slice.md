# SVG Slice

|Version added|1.0.0|
|:-:|:-:|

The SVG slice is used to display svg object in the `pboml` document.

## List of fields

The list of valid field are all included in the [List of fields common to all types of slice](./EN:-Slice-Objects#list-of-fields-common-to-all-types-of-slice).

### List of fields for the heading slice

As of version 1.0.0, here is the list of fields that can be found in an SVG slice.

|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`type`|String|obligatory|set to `heading`
|`content`|Localized String Object|obligatory|Contains the content of the heading. Rendered differently depending on the value of the `level` field

### Example - SVG Slice

```yaml
  - type: svg
    label:
      en: Rectangle
      fr: Rectangle
    content:
      en: |-
        <svg width="400" height="110">
          <rect width="300" height="100" style="fill:rgb(0,0,255);stroke-width:3;stroke:rgb(0,0,0)" />
        </svg>
      fr: |-
        <svg width="400" height="110">
          <rect width="300" height="100" style="fill:rgb(0,0,255);stroke-width:3;stroke:rgb(0,0,0)" />
        </svg>
```

## Detailed field description

### `type`

In the case of the SCG slice, this field must always be set to `svg` to allow the parser to render the content correctly.

#### Example - `type` field

```yaml
  - type: svg
```

### `content`

This field contains the actual svg element. This field is obligatory to have in order to proprely render the svg slice on the final document. An invalide svg will might create errors on the final document. The content is represented as an svg element. For more detail on what an svg is, see [this article](https://www.adobe.com/ca/creativecloud/file-types/image/vector/svg-file.html#:~:text=Scalable%20Vector%20Graphics%20(SVG)%20is,and%20lines%20on%20a%20grid.) by Adobe.

#### Example - `content` field

```yaml
  - type: svg
    presentation: figure
    referenced_as:
      en: Summary Figure 1
      fr: Figure 1 du résumé
    content:
      en: >-
        <svg .... </svg>
      fr: >-
        <svg .... </svg>
```
