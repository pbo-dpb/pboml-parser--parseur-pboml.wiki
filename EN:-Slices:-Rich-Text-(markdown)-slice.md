# Slice objects
`slices` is one of the three root objects found in a `pboml` document (see [Anatomy-of-a-PBOML-document](./EN:-Anatomy-of-a-PBOML-document)). 

`slices` contains an array of content objects (referend to as slices) that will be sequentially rendered in stack. The order of each individual slice is therefore important.

## Types of slices
As of version 1.0.0, there exists **seven** different slices. Each type of slice has its own special field, however their are certain fields that are common to all slice type. Here is a list of the different types of slices that can be found in a `pboml` document:
* `markdown`
* `heading`
* `table`
* `svg`
* `chart`
* `kvlist`
* `bitmap`

## Anatomy of a slice object

While slice objects differ from one another, certain fields are common regardless of the type of slice. 

### List of fields common to all types of slice

As of version 1.0.0, here is the list of common fields containing its name and its optionality:

>**The following field are found within all field excluding the `heading` slice. For further explanations see [Slice: heading]()**

|field name|optionality|
|:-:|:-:|
|`type`|obligatory|
|`content`|obligatory|
|`sources`|optional|
|`notes`|optional|
|`alts`|optional|
|`label`|optional|
|`display_label`|optional|
|`readonly: false`|optional|

Within the `slices` root field, each individual slice could be listed as follows:

```yaml
pboml:
  version: 1.0.0
document:
  id: EXAMPLE-123456
  release_date: '2022-11-17T13:00:00.000Z'
  title:
    en: A Short Example Document
    fr: Un court document d'exemple
  type:
    en: PBOML Documentation Series
    fr: Série de documentation PBOML
  copyright:
    en: © Lorem Ipsum, 2022
    fr: © Lorem Ipsum, 2022
slices:
  - type: heading
    content:
      en: Title 1
      fr: Title 1
    level: 0
  - type: markdown
    readonly: false
    display_label: true
    label:
      en: Only slice of this document
      fr: Seule tranche de ce document
    content:
      en: "This is an **example**."
      fr: "Ceci est un **exemple**."
  - type: markdown
    label: {}
    sources:
      - en: ''
        fr: ''
    alts:
      - en: ''
        fr: ''
    content:
      en: >-
        Lorem ipsum dolor sit amet, consectetur adipiscing elit.
      fr: >-
        tempor incididunt ut labore et dolore magna aliqua. Eleifend quam
        adipiscing vitae proin sagittis nisl rhoncus.
```

### `type`
The `type` field is where the type of slice is defined. Each type of slice has its own _supporting_ fields. However, regardless of the value you give to the `type` field, the siblings **can always be any of the fields in the [common fields list](#list-of-fields-common-to-all-types-of-slice)** (see [YAML documentation](https://yaml.org/spec/1.2.2/#61-indentation-spaces) for details on the structure).

#### Supported values for the `type` field
As of version 1.0.0, `pboml` documents currently support the following  values for the `type` field.

|field name|description|
|:-:|:-:|
|`markdown`||
|`heading`||
|`table`||
|`svg`||
|`chart`||
|`kvlist`||
|`bitmap`||

### `content`

### `sources`

### `notes`

### `alts`

### `label`

### `display_label`

### `readonly`