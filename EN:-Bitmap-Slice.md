# Bitmap Slice

|Version added|1.0.0|
|:-:|:-:|

The Bitmap Slice is used to display a bitmap image in a `pboml` document.

## List of fields

In a `pboml` document, the bitmap slice is represented using many fields.
Many of those fields are included already in the [List of fields common to all types of slice](./EN:-Slice-Objects#list-of-fields-common-to-all-types-of-slice). However, there are fields that are specific to the table slice.

### List of fields unique to the Bitmap slice

|field name|type|optionality|Description|
|:-:|:-:|:-:|:-:|
|`type`|String|Required|Must be set to `bitmap`
|`content`|Localized String Object|Required|Contains the images in all related langugaes (See [Localized String Object])
|`thumbnails`|Localized Thumbnail Object|Required|Contains all the different thumbnail images in all the supported file type, size and resolution

### Example - bitmap slice

```yaml
  - type: bitmap
    presentation: figure
    label: {}
    content:
      en: >-
        https://arandomwebsite/images/faaa1d6b8e0ee2ff5b92acf0945b3515c22562bb6f2cc0fc8de58578f1127b0d
      fr: >-
        https://arandomwebsite/images/61974ab97d70243584ccf36027f7f45558eed613b6b6e299b763ef80d8f6cdbb
    thumbnails:
      en:
        sm_1x_webp: >-
          https://arandomwebsite/images/328cf40c8401a6b33d52dbb27163c87b032350805e46585c7450e84d7a908118
        sm_1x_png: >-
          https://arandomwebsite/images/feb45d0ef8c68a4e74a86e0e9dae1f321dd65395a462b53893aac437bc42851a
        sm_2x_webp: >-
          https://arandomwebsite/images/bb21c39fd13d75cff3833c36f0ae7157522c505cd9b84a884e69f621dd57dd47
        sm_2x_png: >-
          https://arandomwebsite/images/314cba24b3ded7d8dcc89afb7bb0252e21ec5d5efa667eb1991c44db6be0d29f
        md_1x_webp: >-
          https://arandomwebsite/images/8e393c36d4587665ceeb556fe725b117e8f2d6ef7815701818b78ad9f7a661c7
        md_1x_png: >-
          https://arandomwebsite/images/4ec2cd3fad457b62181b7cc90639b3d4cf9537233a782c111f113a8c11252f41
        md_2x_webp: >-
          https://arandomwebsite/images/c4bd605f2d8fe552a75678726f6d2e862f6adcf75809945e69fb930c4697c488
        md_2x_png: >-
          https://arandomwebsite/images/40f8fb0549b1b3db0495594cdc407984ce6bbb5228fda19a873269891eb48866
        lg_1x_webp: >-
          https://arandomwebsite/images/46f26c4d9b972de27988bf1a5b5f08fdc3ed48ac7468e3b389b37e8bd52587b6
        lg_1x_png: >-
          https://arandomwebsite/images/d5d8772f81c42fdcc3ee9c3efcdd915aa5490444caf9c6d344f4ee96cd1ff566
        lg_2x_webp: >-
          https://arandomwebsite/images/84206dc22dff82ca5e0b108146648f2e8fb5bd539f6ba5ba8e2cdba8b495dc23
        lg_2x_png: >-
          https://arandomwebsite/images/8bc34fb0e4da3c8eafd5a5f867f3542d5ddfa3bf0053b3596592fb0bf3d1b0cc
      fr:
        sm_1x_webp: >-
          https://arandomwebsite/images/0ef518bed4a895b1f21c2b0b2bb1a3d6ff47a9d539993d55d4140fc080defbae
        sm_1x_png: >-
          https://arandomwebsite/images/e3a386275bcf0e1b58913c35a75b167737da9a5e750abc822c51588b2556c000
        sm_2x_webp: >-
          https://arandomwebsite/images/9a0f3a25d0bff538225ef9ec388c445bc24059aa9c37295b21b0e3eeaac4ee32
        sm_2x_png: >-
          https://arandomwebsite/images/aa6bf5aa9ffd46bfb7fc65105a1fb5accfd8c3d2cc79f911686fca30afd2ddc9
        md_1x_webp: >-
          https://arandomwebsite/images/8e22b79ecdf9742cc3eb4690517f5f2d73500d0351b3102549ccd28d7b5ccd5e
        md_1x_png: >-
          https://arandomwebsite/images/ac85f062b13174411e3ddd48b742000f1450d308b8e0dd6694575ef74b4d2dc2
        md_2x_webp: >-
          https://arandomwebsite/images/c994d70fa86b99231602b47c452dd5d41415171595630fbed2d25751e79def71
        md_2x_png: >-
          https://arandomwebsite/images/57e11d2636f3d0eafc45c99b82faf30c2a183018fe41d065b0c2f3e5b7402201
        lg_1x_webp: >-
          https://arandomwebsite/images/18744ed6087fdb7d8da769267c077b9f98801e67b0a48b16cc7f2ef6e68cd914
        lg_1x_png: >-
          https://arandomwebsite/images/c64872e912024b26939ba262e447bf2ca7843b9d0a6302f5b07b23f52c0fc294
        lg_2x_webp: >-
          https://arandomwebsite/images/610b1f98b3e2927fb882c59a86ba40fd57df79cfdbaab25817df24aabc3fedf4
        lg_2x_png: >-
          https://arandomwebsite/images/73ff986aa3fb311855e2b1f436324d3a5edad9390cee64f3f5de7f8cb8bdf835
```

## Detailed field description

### `content`

The `content` field stores the main image that will be stored in the bitmap slice. To render this slice correctly the content must be an accessible link to the image that you want to pass in. Like most `content` fields, it stores the images links in a Localized String Object (see [defefe](.)).

### `thumbnails`

The `thumbnail` field like the `content` field contains a Localized Object for each supported language. Each supported language has the same set of fields used to represent the different types of images. Here is the followed naming convension:

|Images size aliases|Pixel resolution aliases|File format aliases|
|:-:|:-:|:-:|
|sm small|1x: 1 point = 1 pixel|`webp`
|md: medium| 2x: 2 points = 4 pixels|`png`
|lg: large|3x: 3 points = 9 pixels

So the format for the field names is:

`{Images size aliases}_{Pixel resolution aliases}_{File format aliases}`

Not all fields necessarily need to be filed out, however since the purpose of those fields is to increase accessibility for that image, it is recommended to fill as much of them out.
