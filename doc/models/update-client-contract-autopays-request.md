
# Update Client Contract Autopays Request

## Structure

`UpdateClientContractAutopaysRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientContractId` | `number \| undefined` | Optional | Client Contract Id |
| `autopayStartDate` | `string \| undefined` | Optional | Autopay start date |
| `autopayEndDate` | `string \| undefined` | Optional | (optional) - Indefinite if not provided |
| `productId` | `number \| undefined` | Optional | Product Id to update (optional if contract has only one product) |
| `replaceWithProductId` | `number \| undefined` | Optional | (optional) - Replaces the product with this product |
| `amount` | `number \| undefined` | Optional | Overrides autopay amount or amount that would come from ProductId |
| `overwriteAllProductIDs` | `boolean \| undefined` | Optional | (optional) - If true, will update autopays with any productID |

## Example (as JSON)

```json
{
  "ClientContractId": 182,
  "AutopayStartDate": "2016-03-13T12:52:32.123Z",
  "AutopayEndDate": "2016-03-13T12:52:32.123Z",
  "ProductId": 200,
  "ReplaceWithProductId": 120
}
```

