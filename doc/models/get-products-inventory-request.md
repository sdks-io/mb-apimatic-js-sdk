
# Get Products Inventory Request

## Structure

`GetProductsInventoryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `productIds` | `string[] \| undefined` | Optional | When included, the response only contains details about the specified product Ids. |
| `locationIds` | `number[] \| undefined` | Optional | When included, the response only contains details about the specified location Ids. |
| `barcodeIds` | `string[] \| undefined` | Optional | When included, the response only contains details about the specified Barcode Ids. |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ProductIds": [
    "ProductIds2"
  ],
  "LocationIds": [
    100
  ],
  "BarcodeIds": [
    "BarcodeIds4"
  ],
  "Limit": 172,
  "Offset": 106
}
```

