# Table Slice
The table slice is used to display a data table in the `pboml` document. 

## List of fields
The list of valid field are all included in the [List of fields common to all types of slice](./EN:-Slice-Objects#list-of-fields-common-to-all-types-of-slice).

### List of fields unique to the table slice

|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`type`|String|Obligatory|Set to `table`
|`variables`|Variables objects|Obligatory|Contains all the variables of the table with there associated information
|`content`|YAML array|Obligatory|Contains variable objects with there associated values

## Field descriptions

To simplify the explanation of the different fields, this section will rely on the following table example.

### Reference: Table Example

<section class="flex flex-col gap-4 print:mt-4 @container/slice flex   break-inside-avoid-page" id="table-21"><h2 class="font-thin break-after-avoid text-2xl"><span class="[&amp;:not(:last-child)]:after:content-[&quot;–&quot;] after:mx-1 after:text-gray-500 first:font-normal">Table 1 - </span><span class="[&amp;:not(:last-child)]:after:content-[&quot;–&quot;] after:mx-1 after:text-gray-500 first:font-normal">Spending on salaries by selected departments</span></h2><div class="overflow-x-auto"><!----><table class="min-w-full w-max lg:w-full table-fixed border-collapse  break-inside-avoid lg:table print:table print:text-sm"><caption class="sr-only">Table 1, Spending on salaries by selected departments</caption><thead><tr><td class=" w-32"></td><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Department</p>
</span><!----></div></th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Total government</p>
</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Department of National Defense</p>
</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Royal Canadian Mounted Police</p>
</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Canadian Revenue Agency</p>
</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Employment Social Development Canada</p>
</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Public Health Agency of Canada</p>
</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24" scope="col"><p>Canada Border and Services Agency</p>
</th></tr></thead><tbody><tr><th scope="rowgroup" rowspan="2" class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-32">2016-2017</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Total</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$ millions</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">27,484</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">6,719</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,362</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,668</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,463</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">174</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">972</td></tr><tr><!----><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Per FTE</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">79,473</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">75,860</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">80,978</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">68,881</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">67,025</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">82,062</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">71,806</td></tr></tbody><tbody><tr><th scope="rowgroup" rowspan="2" class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-32">2017-2018</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Total</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$ millions</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">29,189</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">7,075</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,476</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,941</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,563</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">179</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">985</td></tr><tr><!----><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Per FTE</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">82,354</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">78,788</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">83,766</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">73,968</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">68,579</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">86,223</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">72,797</td></tr></tbody><tbody><tr><th scope="rowgroup" rowspan="2" class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-32">2018-2019</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Total</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$ millions</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">30,912</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">7,358</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,559</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,973</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,632</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">184</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,293</td></tr><tr><!----><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Per FTE</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">83,956</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">80,005</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">85,678</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">71,493</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">68,579</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">86,223</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">92,703</td></tr></tbody><tbody><tr><th scope="rowgroup" rowspan="2" class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-32">2019-2020</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Total</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$ millions</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">32,571</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">7,580</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,617</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">3,078</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,751</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">203</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,163</td></tr><tr><!----><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Per FTE</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">85,240</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">81,284</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">84,112</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">73,737</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">70,870</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">88,348</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">80,353</td></tr></tbody><tbody><tr><th scope="rowgroup" rowspan="2" class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-32">2020-2021</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Total</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$ millions</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">34,585</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">7,760</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,658</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">3,658</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,009</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">261</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,247</td></tr><tr><!----><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Per FTE</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">88,498</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">85,108</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">85,679</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">84,442</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">70,984</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">91,165</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">86,644</td></tr></tbody><tbody><tr><th scope="rowgroup" rowspan="2" class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-32">2021-2022</th><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Total</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$ millions</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">37,439</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">8,018</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,909</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">3,840</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">2,372</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">384</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">1,418</td></tr><tr><!----><th class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto sticky left-0 bg-gray-100 lg:bg-transparent dark:bg-gray-950 w-32" scope="row"><div class="flex flex-col gap-.5"><!----><span class=""><p>Per FTE</p>
</span><span class="text-gray-800 dark:text-gray-200 font-normal"><p>$</p>
</span></div></th><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">90,578</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">88,017</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">93,358</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">76,874</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">73,167</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">88,011</td><td class="border border-gray-300 dark:border-gray-700 p-.5 text-center leading-snug hyphens-auto w-24">94,146</td></tr></tbody></table></div><div class="flex flex-col gap-2"><dl class="flex flex-col grid-cols-3 gap-1 border-l-2 border-gray-200 dark:border-gray-700 pl-2 "><dt class="text-sm font-semibold">Sources</dt><div class="prose-sm prose-p:my-0 prose-td:border prose-td:border-gray-300 dark:prose-td:border-gray-700 prose-td:p-2 prose-th:border prose-th:border-gray-300 dark:prose-th:border-gray-700 prose-th:font-semibold prose-th:p-2 prose-th:text-left prose-table:table-fixed prose-table:w-full"><p>Receiver General for Canada</p>
<p>Office of the Parliamentary Budget Officer</p>
</div></dl></div></section>

### `variables`
The `variables` field is where the each variable object is defined. A variable object is simply a an element of the stub of the table (the box head).

#### List of valid field for a variable object

|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`label`|Localised String Object|Obligatory|Descrubes the variable
|`group`|Localised String Object|Optional|Allows to label a variable to a certain field
|`units`|Localised String Object|Optional|Allows to add custom units to the values that are represented by the variable
|`type`|String|Optional|Describe the type of value the variable represents (number or markdown)
|`emphasize`|Boolean|Optional|Allows add a color emphasis on the values of the variable
|`is_descriptive`|Boolean|Optional|Allors to add a color emphasis to the values of the variable to indicate if it is descriptive

A variable is structured as such:
```yaml
      {variable_name}:
        label:
          en: {label_in_english}
          fr: {label_in_french}
        group:
          en: {group_name}
          fr: {group_name}
        unit:
          en: {units_used}
          fr: {units_used}
        type: {number or markdown}
        emphasize: {true or false}
        is_descriptive: {true or false}
```

#### Example
In the [table example](), the variables are *"Deparment"* and all the totals all the *"Totals"* and *"Per FTE"* that are grouped by year.

In the `pboml` document this is how it looks:
```yaml
  - type:table
    content:
      ...
    variables:
      department:
        label:
          en: Department
          fr: Ministère
        is_descriptive: true
      total20162017:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2016-2017
          fr: 2016-2017
        unit:
          en: $ millions
          fr: Millions de $
      perfte20162017:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2016-2017
          fr: 2016-2017
        unit:
          en: $
          fr: $
      total20172019:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2017-2018
          fr: 2017-2018
        unit:
          en: $ millions
          fr: Millions de $
      perfte20172018:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2017-2018
          fr: 2017-2018
        unit:
          en: $
          fr: $
      total20182019:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2018-2019
          fr: 2018-2019
        unit:
          en: $ millions
          fr: Millions de $
      perfte20182019:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2018-2019
          fr: 2018-2019
        unit:
          en: $
          fr: $
      total20192020:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2019-2020
          fr: 2019-2020
        unit:
          en: $ millions
          fr: Millions de $
      perfte20192020:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2019-2020
          fr: 2019-2020
        unit:
          en: $
          fr: $
      total20202021:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2020-2021
          fr: 2020-2021
        unit:
          en: $ millions
          fr: Millions de $
      perfte20202021:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2020-2021
          fr: 2020-2021
        unit:
          en: $
          fr: $
      total20212022:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2021-2022
          fr: 2021-2022
        unit:
          en: $ millions
          fr: Millions de $
      perfte20212022:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2021-2022
          fr: 2021-2022
        unit:
          en: $
          fr: $
```


#### `label`
The `label` field is obligatory in order to properly render the table. It is represented by a [localized string object](). 

#### `group`
The `groupe` field is optional. It In order to allows the renderer to groups the rows into a defined groupes, it is necessary to groupe that you wish to group have the exact same `group` field. It is represented by a [localized string object](). 

In the [table example](), the variables `total20162017` and `perfte20162017` are grouped together because they have the same `group` field.

In the `pboml` document this is how it looks:

```yaml
...
    variables:
      department:
        label:
          en: Department
          fr: Ministère
        is_descriptive: true
      total20162017:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2016-2017
          fr: 2016-2017
        unit:
          en: $ millions
          fr: Millions de $
      perfte20162017:
        label:
          en: Per FTE
          fr: Par ETP
        type: number
        group:
          en: 2016-2017
          fr: 2016-2017
        unit:
          en: $
          fr: $
...         
```

#### `unit`
The `unit` field is optional. It describes the type of unit that is used to represented the values of their respected variable. The units are represented by a [localized string object](). 

In the [table example](), the unit of the variables are `department` has not units and for the variable `total20162017` the unit is $ millions`.

In the `pboml` document this is how it looks:
```yaml
...
    variables:
      department:
        label:
          en: Department
          fr: Ministère
        is_descriptive: true
      total20162017:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2016-2017
          fr: 2016-2017
        unit:
          en: $ millions
          fr: Millions de $
...
```

#### `type`
The `type` field is obligatory. It describes the type of value that is used to represented the values of their respected variable. As of version 1.0.0 of `pboml`, there are currently only two different types of values: `number` and `markdown`. The units are represented by a [localized string object](). 

In the [table example](), the type of the variables are `department` is set to `markdown` and for the variable `total20162017` it is set to `number`.

In the `pboml` document this is how it looks:
```yaml
...
    variables:
      department:
        label:
          en: Department
          fr: Ministère
        is_descriptive: true
        type: markdown
      total20162017:
        label:
          en: Total
          fr: Total
        type: number
        group:
          en: 2016-2017
          fr: 2016-2017
        unit:
          en: $ millions
          fr: Millions de $
...
```

#### `emphasize`
The `emphasize` field is optional. It is describe by a boolean. If set to `true`, the renderer will emphasize the variable and all its respective values (in a different way than the `is_descriptive`). If this field is absent, it would be the same as if it where set to `false`.

#### `is_descriptive`
The `is_descriptive` field is optional. It is describe by a boolean. If set to `true`, the renderer will emphasize the variable and all its respective values (in a different way than the `emphasize`). If this field is absent, it would be the same as if it where set to `false`. 

### `content`
Once the variables have been defined in the [`variables` field](). The content can be added to the `content` field as an element of a [YAML array](https://yaml.org/spec/1.2.2/#21-collections).

The structure of a content object relies entirely on the variable that were defined in the `variables` field. Each field contained in a content object must have have a name that was defines in the `variables` field. Each content object is rendered sequentially from left to right of the table. 

To illustrate, see the [table example](): the values inside the first two colomns (*"Total du gouvernement"* and *"Ministère de la Défense nationale"*) are defined in the table slice as follows:

```yaml
...
    content:
      - department:
          fr: Total du gouvernement
          en: Total government
        total20162017: 27484
        perfte20162017: 79473
        total20172019: 29189
        perfte20172018: 82354
        total20182019: 30912
        perfte20182019: 83956
        total20192020: 32571
        perfte20192020: 85240
        total20202021: 34585
        perfte20202021: 88498
        total20212022: 37439
        perfte20212022: 90578
        tensions: 0
      - department:
          fr: Ministère de la Défense nationale
          en: Department of National Defense
        total20162017: 6719
        perfte20162017: 75860
        total20172019: 7075
        perfte20172018: 78788
        total20182019: 7358
        perfte20182019: 80005
        total20192020: 7580
        perfte20192020: 81284
        total20202021: 7760
        perfte20202021: 85108
        total20212022: 8018
        perfte20212022: 88017
        tensions: 0
...
```
