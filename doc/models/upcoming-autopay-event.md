
# Upcoming Autopay Event

## Structure

`UpcomingAutopayEvent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientContractId` | `number \| undefined` | Optional | The ID of the contract. |
| `chargeAmount` | `number \| undefined` | Optional | The amount charged. |
| `subtotal` | `number \| undefined` | Optional | Subtotal before tax. |
| `tax` | `number \| undefined` | Optional | Tax amount. |
| `paymentMethod` | [`PaymentMethodEnum \| undefined`](../../doc/models/payment-method-enum.md) | Optional | The payment method. |
| `scheduleDate` | `string \| undefined` | Optional | The date and time of the next payment. |
| `productId` | `number \| undefined` | Optional | The product id. |

## Example (as JSON)

```json
{
  "ClientContractId": 28,
  "ChargeAmount": 36.94,
  "Subtotal": 66.48,
  "Tax": 77.72,
  "PaymentMethod": "DebitAccount"
}
```

