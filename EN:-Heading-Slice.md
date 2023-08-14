# Heading Slice
The heading slice is used to represent a heading in a `pboml` document. It contains a string object. As of version 1.0.0, unlike most other slices, the content cannot be written with the markdown syntax.

## List of fields
The list of valid field for the heading slice exludes some in the [List of fields common to all types of slice](./EN:-Slice-Objects#list-of-fields-common-to-all-types-of-slice) as mentionned therein. However, the fields that distinguishe the heading slice is the [`content`](./EN:-Heading-Slice#content) and [`level`](./EN:-Heading-Slice#level) field.

While slice objects differ from one another, certain fields are common regardless of the type of slice. 

### List of fields for the heading slice

As of version 1.0.0, here is the list of fields that can be found in the heading slice.

|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`type`|String|obligatory|set to `heading`
|`content`|Localized String Object|obligatory|Contains the content of the heading. Rendered differently depending on the value of the `level` field
|`level`|number|obligatory|Defines the level of the heading

## Field descriptions

### `type`
In the case of the heading slice, this field must always be set to `heading` to allow the parser to render the content correctly.

#### Example

```yaml
  - type: heading
```

### `content`
This field contains the content of the heading slice. This field is obligatory to have in order to proprely render the heading slice on the final document. The content is represented in a localized text object to describe the text in several languages. For detail on the Localized String Object see [Note on Localized String Object](./EN:-Anatomy-of-a-PBOML-document#note-on-localized-string-object). As of version 1.0.0, unlike most other slices, **the content cannot be written with the markdown syntax**.

### `level`
This field is unique to the heading slice. It indicates the level of the heading. As of version 1.0.0 of `pboml`, only the following values are accepted: `0`, `1`, `2` and `3`. If the field is empty, the default is 0. If anything other than the accepted values or the empty value, **no error will be thrown but the renderer won't render anything**.

#### Examples

##### Heading level 0
```yaml
  - type: heading
    content:
      en: Summary
      fr: Résumé
    level: 0
```

##### Heading level 1
```yaml
  - type: heading
    content:
      en: 1.1 Overview of Proposed Spending
      fr: 1.1 Aperçu des dépenses proposées
    level: 1
```