
# Sale Payment

## Structure

`SalePayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | A unique identifier for this payment. |
| `amount` | `number \| undefined` | Optional | The total amount of sales that were made on the sale date, including all payment methods that were used and taxes that were collected. |
| `method` | `number \| undefined` | Optional | The method used to make this payment. |
| `type` | `string \| undefined` | Optional | The payment method type used for the client’s purchase. |
| `notes` | `string \| undefined` | Optional | Payment notes that are entered under the selected payment method in the Retail screen before completing the sale. |
| `transactionId` | `number \| undefined` | Optional | The ID of transaction. Use this ID when calling the GET Transactions endpoint. |

## Example (as JSON)

```json
{
  "Id": 138,
  "Amount": 228.76,
  "Method": 144,
  "Type": "Type4",
  "Notes": "Notes4"
}
```

