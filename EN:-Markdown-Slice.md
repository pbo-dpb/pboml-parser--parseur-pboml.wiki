# Markdown Slice
The markdown slice contains markdown content. For further information on the markdown synthax, please refer to the [Markdown Guide](https://www.markdownguide.org/basic-syntax/). A complete markdown slice can contain the following fields:

## List of fields

|field name|data type|description|
|:-:|:-:|:-:|
|`type`|string|Must be set to `markdown`|
|`content`|Localized String Object|Contains the content of markdown slice  in `pboml`'s supported languages
|`label`|Localized String Object|Allows to label the content of the markdown slice in `pboml`'s supported languages
|`display_label`|boolean|Decides if the content of the `label` is to be visible
|`sources`|Array of Localized String Object|Contains the sources related to the content of the markdown slice in `pboml`'s supported languages
|`notes`|Array of Localized String Object|Contains notes related to content of the markdown slice  in `pboml`'s supported languages
|`alts`|Array of Localized String Object|Contains the textual descriptions related to the content of the markdown slice  in `pboml`'s supported languages
|`readonly`|boolean|?

## Field descriptions

### `type`

In the case of the markdown slice, this field must always be set to `markdown` to allow the parser to render the content correctly.

#### Example

```yaml
type: markdown
```

### `content`

This field contains the content of the markdown slice. This field is obligatory to have in order to proprely render a markdown slice. TH
The content is represented in a localized text object to describe the text in several languages. The content within the localized text field follows the markdown syntax. The localized text fields are represented by their ISO 639-1 code. As of version 1.0.0, only English and French are supported for reasons related to Canadian legislation and the role of the OPBO. Annotations are supported (for further details, see [Annotations](./EN:-Annotations)).

#### Example
```yaml
content:
      en: >-
        The proposed Canada Dental Benefit (CDB) would provide up-front tax-free payments to cover dental expenses for children under 12-years-old.\_\n\n*   $650 would be provided for each eligible child if the family’s adjusted net income is under $70,000.\_\n*   $390 would be provided for each eligible child if the family’s adjusted net income is between $70,000 and $79,999.\n*   $260 would be provided for each eligible child if the family’s adjusted net income is between $80,000 and $89,999.\n\nThere are two benefit periods of CDB.
      fr: >-
        Le projet de prestation dentaire canadienne (PDC) prévoit des paiements initiaux et non imposables pour couvrir les frais dentaires des enfants de moins de 12 ans.\_\n\n*   Une prestation de 650 $ sera versée pour chaque enfant admissible issu d’une famille dont le revenu net ajusté est inférieur à 70 000 $.\_\n*   Une prestation de 390\_$ sera versée pour chaque enfant admissible issu d’une famille dont le revenu net ajusté se situe entre 70\_000\_$ et 79\_999\_$.\n*   Une prestation de 260\_$ sera versée pour chaque enfant admissible issu d’une famille dont le revenu net ajusté se situe entre 80\_000\_$ et 89\_999\_$.\n\nLa PDC comporte deux périodes de prestations.
```

### `label`

### `display_label`

### `sources`

### `notes`
