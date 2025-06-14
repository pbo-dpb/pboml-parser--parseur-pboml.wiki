# Tranche de tableau

La tranche de tableau est utilisée pour afficher des données structurées sous forme de tableau dans un document PBOML. Elle est idéale pour présenter des informations nécessitant des lignes et des colonnes.

|Version ajoutée|1.0.0|
|:-:|:-:|

La tranche de tableau est utilisée pour afficher un tableau de données dans le document `pboml`.

## Liste des champs

Dans un document `pboml`, la tranche de tableau est représentée à l'aide de nombreux champs.
Beaucoup de ces champs sont déjà inclus dans la [Liste des champs communs à tous les types de tranche](./FR:-Slice-Objects#liste-des-champs-communs-à-tous-les-types-de-tranche). Cependant, certains champs sont spécifiques à la tranche de tableau.

### Liste des champs uniques à la tranche de tableau

|nom du champ|type|optionnalité|Description|
|:-:|:-:|:-:|:-:|
|`type`|String|Obligatoire|Doit être défini à `table`|
|`variables`|Objets variables|Obligatoire|Contient toutes les variables du tableau et leurs informations pertinentes (contient l'en-tête du tableau)|
|`content`|Tableau YAML|Obligatoire|Contient les objets variables avec leurs valeurs associées (contient les données du tableau)|

### Exemple - Tableau de données rendu

Pour simplifier l'explication des différents champs, cette section s'appuie sur l'exemple de tableau suivant :

<section class="flex flex-col gap-4 print:mt-4 @container/slice flex   break-inside-avoid-page" id="table-21">
   <h3 class="font-thin break-after-avoid text-2xl"><span class="[&amp;:not(:last-child)]:after:content-[&quot;&quot;] after:mx-1 after:text-gray-500 first:font-normal">Tableau 1 - </span><span class="[&amp;:not(:last-child)]:after:content-[&quot;&quot;] after:mx-1 after:text-gray-500 first:font-normal">Dépenses de salaires par ministère sélectionné</span></h3>
   <div class="overflow-x-auto">
      <!---->
      <table class="min-w-full w-max lg:w-full table-fixed border-collapse  break-inside-avoid lg:table print:table print:text-sm">
         <caption class="sr-only">Tableau 1, Dépenses de salaires par ministère sélectionné</caption>
         <thead>
            <tr>
               <td class=" w-32"></td>
               <th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row">
                  <div class="flex flex-col gap-.5">
                     <!---->
                     <span class="">
                        <p>Ministère</p>
