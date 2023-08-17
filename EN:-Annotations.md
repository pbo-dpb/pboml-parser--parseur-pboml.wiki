# Annotations

|Version added|1.0.0|
|:-:|:-:|

One of the root field of a `pboml` document is the `annotations` field. That field contains an array of Annotation Objects.

## Anatomy of an Annotation Object

### List of fields of an Annotation Object

As of version 1.0.0, here is the list of fields contained in each annotation:

|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`id`|String|Required|A string used to uniquely identifie an Annotation Object|
|`content_type`|String|Required|Defines the annotation's editing format
|`content`|Localized String Object|Required|Contains the annotation. Rendered differently depending on the value of the `content_type` field

#### Example - `annotations` field

Within the `annotations` root field, each individual annotation could be listed as follows:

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
      en: First slice of this document
      fr: Première tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 1 [^1]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 1 [^1]."
  - type: markdown
    readonly: false
    display_label: true
    label:
      en: Second slice of this document
      fr: Deuxième tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 2 [^2]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 2 [^2]."    
annotations:
  - id: 1
    content_type: markdown
    content:
      en: '[_Old Age Security Act_](https://laws-lois.justice.gc.ca/eng/acts/O-9/).'
      fr: >-
        [_Loi sur la sécurité de la
        vieillesse_](https://laws-lois.justice.gc.ca/fra/lois/o-9/).
  - id: 2
    content_type: markdown
    content:
      en: >-
        Treasury Board of Canada Secretariat. [Supplementary Estimates (A),
        2023-24](https://www.canada.ca/en/treasury-board-secretariat/services/planned-government-spending/supplementary-estimates/supplementary-estimates-a-2023-24.html).
      fr: >-
        Secrétariat du Conseil du Trésor du Canada. [Budget supplémentaire des
        dépenses (A),
        2023-2024](https://www.canada.ca/fr/secretariat-conseil-tresor/services/depenses-prevues/budgets-supplementaires/budget-supplementaire-depenses-a-2023-2024.html).
```

## Detailed field description

### `id`

The `id` field represents a string that will uniquely identify the annotation so that it can be reference elsewhere in the `pboml` document. If two annotation have the same `id`, an error might occur.

#### Examples

Here the annotation with an `id: 1` is reference in the [markdown slice](./EN:-Markdown-Slice) with the string `[^1]`.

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
      en: First slice of this document
      fr: Première tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 1 [^1]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 1 [^1]."
annotations:
  - id: 1
    content_type: markdown
    content:
      en: '[_Old Age Security Act_](https://laws-lois.justice.gc.ca/eng/acts/O-9/).'
      fr: >-
        [_Loi sur la sécurité de la
        vieillesse_](https://laws-lois.justice.gc.ca/fra/lois/o-9/).
```

Here the annotation with an `id: abc` is reference in the [markdown slice](./EN:-Markdown-Slice) with the string `[^abc]`.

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
      en: First slice of this document
      fr: Première tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 1 [^abc]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 1 [^abc]."
annotations:
  - id: abc
    content_type: markdown
    content:
      en: '[_Old Age Security Act_](https://laws-lois.justice.gc.ca/eng/acts/O-9/).'
      fr: >-
        [_Loi sur la sécurité de la
        vieillesse_](https://laws-lois.justice.gc.ca/fra/lois/o-9/).
```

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
      en: First slice of this document
      fr: Première tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 1 [^2]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 1 [^2]."
annotations:
  - id: 2
    content_type: markdown
    content:
      en: '[_Old Age Security Act_](https://laws-lois.justice.gc.ca/eng/acts/O-9/).'
      fr: >-
        [_Loi sur la sécurité de la
        vieillesse_](https://laws-lois.justice.gc.ca/fra/lois/o-9/).
```

### `content_type`

The `content_type` field is used to define the type of rendering engine to use to render what string content of the `content` field. As of version 1.0.0 of `pboml`, there are currently two supported content types: `markdown` and `bibtex`. For more details on both, you can visite these ressources:

* [Markdown Guide](https://www.markdownguide.org/)
* [Bibtext Guide](https://www.overleaf.com/learn/latex/Bibliography_management_with_bibtex)

### `content`

The `content` field of an annotation object contains a localized text object to describe the text in several languages. For detail on the Localized String Object see [Note on Localized String Object](./EN:-Anatomy-of-a-PBOML-document#note-on-localized-string-object). As mentionned before, the content is rendered differently depending on the content type. Below are example for each content type.

#### Examples - `content` field

##### Markdown example

Here is an example with the `markdown` content type:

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
      en: First slice of this document
      fr: Première tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 1 using markdown [^1]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 1 en utilisant markdown [^1]."
annotations:
  - id: 1
    content_type: markdown
    content:
      en: '[_Old Age Security Act_](https://laws-lois.justice.gc.ca/eng/acts/O-9/).'
      fr: >-
        [_Loi sur la sécurité de la
        vieillesse_](https://laws-lois.justice.gc.ca/fra/lois/o-9/).
```

##### Bibtex example

Here is an example with the `bibtext` content type:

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
      en: First slice of this document
      fr: Première tranche de ce document
    content:
      en: "Here I reference the annotation with an id of 1 using bibtex [^abc]."
      fr: "Ici j'ai référencé l'annotation avec l'id de 1 en utilisant bibtex [^abc]."
annotations:
  - id: 1
    content_type: bibtex
    content:
      en: |-
        @book{latex:companion,
          author = {Frank Mittelbach and Michel Gossens
                    and Johannes Braams and David Carlisle
                    and Chris Rowley},
          year = {2004},
          title = {The {\LaTeX} Companion},
          publisher = {Addison-Wesley Professional},
          edition = {2}
        }
      fr: |-
        @book{latex:companion,
          author = {Frank Mittelbach and Michel Gossens
                    and Johannes Braams and David Carlisle
                    and Chris Rowley},
          year = {2004},
          title = {The {\LaTeX} Companion},
          publisher = {Addison-Wesley Professional},
          edition = {2}
        }
```
