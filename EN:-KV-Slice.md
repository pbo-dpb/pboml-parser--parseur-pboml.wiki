# Key-Value (KV) Slice
The KV slice is used to display key-value pairs.

## List of fields
The list of valid field are all included in the [List of fields common to all types of slice](./EN:-Slice-Objects#list-of-fields-common-to-all-types-of-slice).

### List of fields unique to the table slice
|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`type`|String|Obligatory|Set to `kvlist`
|`content`|YAML Array|Obligatory|Contains Key Value Objects with their respective content
|`prototype`|YAML Objects|Obligatory|Contains information about the key and the value (`type` and `label`)


