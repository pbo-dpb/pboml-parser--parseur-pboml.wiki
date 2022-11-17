Un document PBOML est un fichier YAML (utilisant l'encodage UTF-8).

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

## Objets à la racine

### `pboml`

L'objet `pboml` contient des données utilisées exclusivement pour décrire le PBOML utilisé dans le document. Cet objet est requis et doit toujours être présent à la racine du document. Conventionellement, il s'agit de la première clé présentée au début du document.

L'objet `pboml` contient la clé suivante :

- **version**:  La version du PBOML utilisé dans ce document. À l'heure actuelle, la seule valeur possible est `1.0.0`.