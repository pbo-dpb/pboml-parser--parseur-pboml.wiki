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

While slice objects differ from one another, certain fields are common regardless of the type of slice. As of version 1.0.0, here is the list of common fields containing its name and its optionality:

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

### `type`

### `content`

### `sources`

### `notes`

### `alts`

### `label`

### `display_label`

### `readonly`