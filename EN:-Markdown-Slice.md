# Markdown Slice
The markdown slice is used to represent paragraphs in a `pboml` document. It contains markdown content. For further information on the markdown synthax, please refer to the [Markdown Guide](https://www.markdownguide.org/basic-syntax/).

## List of fields
The list of valid field for the markdown slice are the same as in the [List of fields common to all types of slice](./EN:-Slice-Objects#list-of-fields-common-to-all-types-of-slice). However, the field that distinguishes the markdown slice is the [`content`]() field.

## Field descriptions

### `type`

In the case of the markdown slice, this field must always be set to `markdown` to allow the parser to render the content correctly.

#### Example

```yaml
  - type: markdown
```

### `content`

This field contains the content of the markdown slice. This field is obligatory to have in order to proprely render a markdown slice. The content is represented in a localized text object to describe the text in several languages. For detail on the Localized String Object see [Note on Localized String Object](./EN:-Anatomy-of-a-PBOML-document#note-on-localized-string-object). Annotations are also supported (for further details, see [Annotations](./EN:-Annotations)).

> Note on the `yaml` syntax: the `>-` characters that are in front of the String fields (see example below) indicates to the `yaml` parser that the content within that field is multiligned.

#### Example

```yaml
content:
      en: >-
        The proposed Canada Dental Benefit (CDB) would provide up-front tax-free payments to cover dental expenses for children under 12-years-old.\_\n\n*   $650 would be provided for each eligible child if the family’s adjusted net income is under $70,000.\_\n*   $390 would be provided for each eligible child if the family’s adjusted net income is between $70,000 and $79,999.\n*   $260 would be provided for each eligible child if the family’s adjusted net income is between $80,000 and $89,999.\n\nThere are two benefit periods of CDB.
      fr: >-
        Le projet de prestation dentaire canadienne (PDC) prévoit des paiements initiaux et non imposables pour couvrir les frais dentaires des enfants de moins de 12 ans.\_\n\n*   Une prestation de 650 $ sera versée pour chaque enfant admissible issu d’une famille dont le revenu net ajusté est inférieur à 70 000 $.\_\n*   Une prestation de 390\_$ sera versée pour chaque enfant admissible issu d’une famille dont le revenu net ajusté se situe entre 70\_000\_$ et 79\_999\_$.\n*   Une prestation de 260\_$ sera versée pour chaque enfant admissible issu d’une famille dont le revenu net ajusté se situe entre 80\_000\_$ et 89\_999\_$.\n\nLa PDC comporte deux périodes de prestations.
```

