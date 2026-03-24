
# Sale

Contains the Sale details.

## Structure

`Sale`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | The sale ID. |
| `saleDate` | `string \| undefined` | Optional | The date the item was sold. |
| `saleTime` | `string \| undefined` | Optional | The time the item was sold. |
| `saleDateTime` | `string \| undefined` | Optional | The date and time the item was sold. |
| `originalSaleDateTime` | `string \| undefined` | Optional | The date and time the item was sold originally. |
| `salesRepId` | `bigint \| undefined` | Optional | The sales representative ID |
| `clientId` | `string \| undefined` | Optional | The ID of the client who made the purchase. |
| `recipientClientId` | `bigint \| undefined` | Optional | Recipient Client Id |
| `purchasedItems` | [`PurchasedItem[] \| undefined`](../../doc/models/purchased-item.md) | Optional | Contains the `PurchasedItem` objects that describe the purchased items. |
| `locationId` | `number \| undefined` | Optional | The ID of the location where the sale takes place. |
| `payments` | [`SalePayment[] \| undefined`](../../doc/models/sale-payment.md) | Optional | Contains the `SalePayment` objects that describe the payments that contributed to this sale. |

## Example (as JSON)

```json
{
  "Id": 174,
  "SaleDate": "2016-03-13T12:52:32.123Z",
  "SaleTime": "SaleTime0",
  "SaleDateTime": "2016-03-13T12:52:32.123Z",
  "OriginalSaleDateTime": "2016-03-13T12:52:32.123Z"
}
```

