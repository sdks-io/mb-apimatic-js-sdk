
# Purchase Contract Response Totals

Totals for the purchase

## Structure

`PurchaseContractResponseTotals`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total` | `number \| undefined` | Optional | Total payment amount |
| `subTotal` | `number \| undefined` | Optional | Sub total. For VAT, sum of asking prices (include taxes, excludes discounts). For non vat, excludes taxes and discounts. |
| `discount` | `number \| undefined` | Optional | Discount |
| `tax` | `number \| undefined` | Optional | Tax |

## Example (as JSON)

```json
{
  "Total": 58.52,
  "SubTotal": 16.62,
  "Discount": 230.64,
  "Tax": 195.98
}
```

