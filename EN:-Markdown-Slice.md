# Markdown Slice
The markdown slice contains markdown content. For further information on the markdown synthax, please refer to the [Markdown Guide](https://www.markdownguide.org/basic-syntax/). A complete markdown slice can contain the following fields:

## List of fields

|field name|data type|description|
|:-:|:-:|:-:|
|`type`|string|Must be set to `markdown`|
|`content`|Localized String Object|Contains the content of markdown slice  in `pboml`'s supported languages
|`sources`|Array of Localized String Object|Contains the sources related to the content of the markdown slice in `pboml`'s supported languages
|`notes`|Array of Localized String Object|Contains notes related to content of the markdown slice  in `pboml`'s supported languages
|`alts`|Array of Localized String Object|Contains the textual descriptions related to the content of the markdown slice  in `pboml`'s supported languages
|`label`|Localized String Object|Allows to label the content of the markdown slice in `pboml`'s supported languages
|`display_label`|boolean|Decides if the content of the `label` is to be visible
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

### `sources`
The `souces` field is optional. It can be used to define the different sources related to the content of the markdown slice. The `sources` field contains an array of Localized String Objects. Each String Objects is represented in the supported languages (see [Supported Languages](./EN:-Supported-Languages).

#### Example
```yaml
  - type: markdown
    content:
        en: >-
            Lorem ipsum dolor sit amet, ad saperet consectetuer vel. Qui nemore integre te. Quo ex nostro inciderint liberavisse, et quas congue possim nec. At accumsan lobortis quaerendum ius, in nisl urbanitas reformidans qui. Mel pertinacia assueverit an, est an bonorum nominati, numquam epicuri quo ex. Te congue omnium usu. In est dolorem mentitum, ne eos lorem vocibus, per intellegam instructior ei.
        fr: >-
            Eu sed sumo detraxit. Blandit suavitate id vis, accumsan mediocrem neglegentur per et. Nam te legere vivendo forensibus, sed ut modus assentior sententiae. Facilisis intellegebat sit ei, idque repudiare persequeris qui et. Pro no periculis hendrerit incorrupte, ad iuvaret commune mea, id tempor concludaturque usu. Nam ea delicata pericula, aperiri sententiae pro id.
    sources:
      - en: >-
          Treasury Board of Canada Secretariat, Supplementary Estimates (A),
          2023-24.
        fr: >-
          Secrétariat du Conseil du Trésor du Canada, Budget supplémentaire des
          dépenses (A), 2023-2024.
      - en: >-
          Public Health Agency of Canada, Opioid- and Stimulant-related Harms in
          Canada.
        fr: >-
          Agence de la santé publique du Canada, Méfaits associés aux opioïdes
          et aux stimulants au Canada.
```

### `notes`
The `notes` field is optional. It can be used to add relevant notes related to the content of the markdown slice. The `notes` field contains an array of Localized String Objects. Each String Objects is represented in the supported languages (see [Supported Languages](./EN:-Supported-Languages).

#### Example
```yaml
  - type: markdown
    content:
        en: >-
            Lorem ipsum dolor sit amet, ad saperet consectetuer vel. Qui nemore integre te. Quo ex nostro inciderint liberavisse, et quas congue possim nec. At accumsan lobortis quaerendum ius, in nisl urbanitas reformidans qui. Mel pertinacia assueverit an, est an bonorum nominati, numquam epicuri quo ex. Te congue omnium usu. In est dolorem mentitum, ne eos lorem vocibus, per intellegam instructior ei.
        fr: >-
            Eu sed sumo detraxit. Blandit suavitate id vis, accumsan mediocrem neglegentur per et. Nam te legere vivendo forensibus, sed ut modus assentior sententiae. Facilisis intellegebat sit ei, idque repudiare persequeris qui et. Pro no periculis hendrerit incorrupte, ad iuvaret commune mea, id tempor concludaturque usu. Nam ea delicata pericula, aperiri sententiae pro id.
    notes:
      - en: '*Data for 2022 is only available from January to September.'
        fr: >-
          *Pour 2022, seules les données de janvier à septembre sont
          disponibles. 
      - en: >-
          Some data at the provincial or territorial level have been suppressed
          to address concerns around releasing small numbers.
        fr: >-
          Certaines données provinciales et territoriales ont été supprimées
          pour tenir compte des préoccupations relatives à la publication de
          chiffres peu élevés.
```

### `alts`
The `alts` field is optional. It can be used to add textual descriptions related to the content of the markdown slice. The `alts` field contains an array of Localized String Objects. Each String Objects is represented in the supported languages (see [Supported Languages](./EN:-Supported-Languages).

#### Example
```yaml
  - type: markdown
    content:
        en: >-
            Lorem ipsum dolor sit amet, ad saperet consectetuer vel. Qui nemore integre te. Quo ex nostro inciderint liberavisse, et quas congue possim nec. At accumsan lobortis quaerendum ius, in nisl urbanitas reformidans qui. Mel pertinacia assueverit an, est an bonorum nominati, numquam epicuri quo ex. Te congue omnium usu. In est dolorem mentitum, ne eos lorem vocibus, per intellegam instructior ei.
        fr: >-
            Eu sed sumo detraxit. Blandit suavitate id vis, accumsan mediocrem neglegentur per et. Nam te legere vivendo forensibus, sed ut modus assentior sententiae. Facilisis intellegebat sit ei, idque repudiare persequeris qui et. Pro no periculis hendrerit incorrupte, ad iuvaret commune mea, id tempor concludaturque usu. Nam ea delicata pericula, aperiri sententiae pro id.
    alts:
      - en: >
          More than half of the proposed spending in these Supplementary
          Estimates (roughly $13 billion) relates to the negotiation and
          resolution of Indigenous claims.
        fr: >-
          Le DPB est disposé à offrir des séances d’information ou à répondre à
          des questions sur tout poste figurant dans le budget des dépenses du
          gouvernement.
      - en: >
          More than half of the proposed spending in these Supplementary
          Estimates (roughly $13 billion) relates to the negotiation and
          resolution of Indigenous claims.
        fr: >-
          Le DPB est disposé à offrir des séances d’information ou à répondre à
          des questions sur tout poste figurant dans le budget des dépenses du
          gouvernement.
```

### `label`

### `display_label`

### `readonly`