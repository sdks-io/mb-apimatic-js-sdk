
# Get Products Request

Represents a request to get products with optional filters.

## Structure

`GetProductsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `productIds` | `string[] \| undefined` | Optional | The barcode number of the product to be filter by. |
| `searchText` | `string \| undefined` | Optional | A search filter, used for searching by term. |
| `categoryIds` | `number[] \| undefined` | Optional | A list of revenue category IDs to filter by. Use this ID when calling the GET Categories endpoint. |
| `subCategoryIds` | `number[] \| undefined` | Optional | A list of subcategory IDs to filter by. Use this ID when calling the GET Categories endpoint. |
| `secondaryCategoryIds` | `number[] \| undefined` | Optional | A list of secondary categories to filter by. Use this ID when calling the GET Categories endpoint. |
| `sellOnline` | `boolean \| undefined` | Optional | When `true`, only products that can be sold online are returned.<br /><br>When `false`, all products are returned.<br /><br>Default: **false** |
| `locationId` | `number \| undefined` | Optional | The location ID to use to determine the tax for the products that this request returns.<br /><br>Default: **online store** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ProductIds": [
    "ProductIds2"
  ],
  "SearchText": "SearchText0",
  "CategoryIds": [
    247,
    248,
    249
  ],
  "SubCategoryIds": [
    178,
    179
  ],
  "SecondaryCategoryIds": [
    52,
    53,
    54
  ]
}
```

