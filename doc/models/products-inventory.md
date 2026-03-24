
# Products Inventory

## Structure

`ProductsInventory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `productId` | `number \| undefined` | Optional | A ProductId of the product. |
| `barcodeId` | `string \| undefined` | Optional | The Id is barcode Id of the product. |
| `locationId` | `number \| undefined` | Optional | The LocationId of the product. |
| `unitsLogged` | `number \| undefined` | Optional | UnitsLogged of the product. |
| `unitsSold` | `number \| undefined` | Optional | UnitsSold of the product. |
| `unitsInStock` | `number \| undefined` | Optional | The units in stock of the product |
| `reorderLevel` | `number \| undefined` | Optional | ReorderLevel of the product. |
| `maxLevel` | `number \| undefined` | Optional | MaxLevel of the product. |
| `createdDateTimeUTC` | `string \| undefined` | Optional | CreatedDateTimeUTC of the product. |
| `modifiedDateTimeUTC` | `string \| undefined` | Optional | ModifiedDateTimeUTC of the product. |

## Example (as JSON)

```json
{
  "ProductId": 114,
  "BarcodeId": "BarcodeId0",
  "LocationId": 216,
  "UnitsLogged": 10,
  "UnitsSold": 24
}
```

