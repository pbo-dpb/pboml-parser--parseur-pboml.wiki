A PBOML document is a YAML file (UTF-8 encoded).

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
  - type: markdown
    readonly: false
    display_label: true
    label:
      en: Only slice of this document
      fr: Seule tranche de ce document
    content:
      en: "This is an **example**."
      fr: "Ceci est un **exemple**."
```

## Root objects

### `pboml`

The `pboml` root object contains data solely used to describe the PBOML used in the document. This object is required and must always be present at the root of the document. Conventionally, it is the first key presented at the beginning of the document.

The `pboml` object contains the following key:

- **version**: The version of the PBOML used in this document. At the moment, the only possible value is `1.0.0`.