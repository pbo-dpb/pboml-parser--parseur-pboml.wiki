Bienvenue sur le wiki PBOML ! Ce wiki est utilisé pour décrire le langage PBOML, un langage de sérialisation de données lisible par l'homme basé sur YAML et utilisé pour publier des produits d'analyse sur le site web du PBO.

***
🌐  [English](./Home) • Français
***

## Pourquoi le PBOML ?

Le langage PBOML est utilisé pour publier certains types de rapports et analyses produites par le Bureau du directeur parlementaire du budget. Malgré que sa conception ai été fortement orientée par cet usage plutôt spécifique, l'impératif de conserver le langage et les outils connexes agnostiques face au contenu publié est une valeur guidant leur développement.

Le langage PBOML a été conçu pour répondre à des critères simples mais cruciaux dans le contexte d'une organisation produisant une grande quantité de publications spécialisées sous haute contrainte.

### Utilisateurs cibles

Son usage, dans le cadre des opérations de publication, doit pouvoir être possible par un continuum de trois niveaux d'utilisateurs

- _Personnel administratif_ : avec une formation d'une heure, sans expérience préalable en programmation, en vue d'effectuer des changements mineurs (par exemple, la correction d'une erreur typographique) via une interface graphique ou, très occasionnellement, directement dans le code source du fichier.
- _Analystes économiques/financiers_ : formation d'une heure et expérience préalable avec des outils d'analyse statistiques en ligne de commande et/ou programmation de scripts (Stata, MATLAB, R, etc.). Ces utilisateurs doivent pouvoir assister le développeur dans la publication (en modifiant manuellement les chiffres ou le texte contenu dans une structure pré-existante).
- _Développeur web junior_ : formation poussée, capable de manipuler l'entièreté d'un document en se fiant sur la documentation et impliquer les analystes dans le processus de révision/publication.

Le PBOML se démarque d'autres formats alternatifs plus difficiles à opérer sans formation poussées, comme le LaTeX.

