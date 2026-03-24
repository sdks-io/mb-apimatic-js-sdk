
# Transaction

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionId` | `number \| undefined` | Optional | The transaction ID. |
| `saleId` | `bigint \| undefined` | Optional | The sale ID. |
| `clientId` | `bigint \| undefined` | Optional | The ID of the client who made the purchase. |
| `amount` | `number \| undefined` | Optional | The amount charged on the card |
| `settled` | `boolean \| undefined` | Optional | Whether it is settled or not |
| `status` | `string \| undefined` | Optional | Status of the transaction |
| `transactionTime` | `string \| undefined` | Optional | Time of card swiped |
| `authTime` | `string \| undefined` | Optional | Time of card authorized |
| `locationId` | `number \| undefined` | Optional | The ID of the location where the sale takes place. |
| `merchantId` | `string \| undefined` | Optional | Merchant ID of the studio |
| `terminalId` | `string \| undefined` | Optional | Terminal ID used for payment. Not applicable for CNP/Bank |
| `cardExpirationMonth` | `string \| undefined` | Optional | Expiry month of the card |
| `cardExpirationYear` | `string \| undefined` | Optional | Expiry year of the card |
| `cCLastFour` | `string \| undefined` | Optional | Last 4 digits of CC |
| `cardType` | `string \| undefined` | Optional | Type of the card |
| `cCSwiped` | `boolean \| undefined` | Optional | Whether card is swiped or not |
| `aCHLastFour` | `string \| undefined` | Optional | Customer’s ACH last 4 digits |

## Example (as JSON)

```json
{
  "TransactionId": 78,
  "SaleId": 116,
  "ClientId": 136,
  "Amount": 19.46,
  "Settled": false
}
```

