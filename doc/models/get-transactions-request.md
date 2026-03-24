
# Get Transactions Request

Transactions Request

## Structure

`GetTransactionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `saleId` | `bigint \| undefined` | Optional | Filters the transaction results with the ID number associated with the sale. |
| `transactionId` | `number \| undefined` | Optional | Filters the transaction results with the ID number generated when the sale is processed. |
| `clientId` | `bigint \| undefined` | Optional | Filters results to the requested client ID. |
| `locationId` | `number \| undefined` | Optional | Filters the transaction results with the ID number associated with the location of the sale. |
| `status` | `string \| undefined` | Optional | Filters the transaction results by the estimated transaction status. |
| `transactionStartDateTime` | `string \| undefined` | Optional | Filters the transaction results that happpened after this date and time.<br>Default: **today’s date** |
| `transactionEndDateTime` | `string \| undefined` | Optional | Filters the transaction results that happpened before this date and time.<br>Default: **today’s date** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "SaleId": 2,
  "TransactionId": 192,
  "ClientId": 6,
  "LocationId": 146,
  "Status": "Status0"
}
```

