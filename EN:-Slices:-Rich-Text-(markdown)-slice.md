# Slice objects
`slices` is one of the three root objects found in a `pboml` document (see [Anatomy-of-a-PBOML-document](./EN:-Anatomy-of-a-PBOML-document). 

`slices` contains an array of content objects (referend to as slices) that will be sequentially rendered in stack. The order of each individual slice is therefore important.

## Types of slices
As of version 1.0.0, there exists **seven** different slices. Each type of slice has its own special field, however their are certain fields that are common to all slice type.

**List of the different types of slices**
* `markdown`
* `heading`
* `table`
* `svg`
* `chart`
* `kvlist`
* `bitmap`

## Anatomy of a slice object

