
# Purchase Gift Card Response

## Structure

`PurchaseGiftCardResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `barcodeId` | `string \| undefined` | Optional | The barcode ID assigned to the purchased gift card. |
| `value` | `number \| undefined` | Optional | The monetary value of the gift card. |
| `amountPaid` | `number \| undefined` | Optional | The amount paid for the gift card by the purchaser. |
| `fromName` | `string \| undefined` | Optional | The name of the purchaser. |
| `layoutId` | `number \| undefined` | Optional | The ID of the layout used for this gift card. |
| `emailReceipt` | `boolean \| undefined` | Optional | Whether or not an email receipt was sent to the purchaser. If true, a receipt was sent. |
| `purchaserClientId` | `string \| undefined` | Optional | The client ID of the purchaser. |
| `purchaserEmail` | `string \| undefined` | Optional | The purchaser’s email address. |
| `recipientEmail` | `string \| undefined` | Optional | The recipient’s email address. |
| `saleId` | `bigint \| undefined` | Optional | The sale ID of the gift card. |
| `paymentProcessingFailures` | [`PaymentProcessingFailure[] \| undefined`](../../doc/models/payment-processing-failure.md) | Optional | Any cart processing failures, for example when SCA challenged, the cart is in PaymentAuthenticationRequired state and at least one of the failures listed will provide an authentication Url. |

## Example (as JSON)

```json
{
  "BarcodeId": "BarcodeId0",
  "Value": 107.42,
  "AmountPaid": 228.46,
  "FromName": "FromName0",
  "LayoutId": 246
}
```

