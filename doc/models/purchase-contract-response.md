
# Purchase Contract Response

Response model for POST PurchaseContract endpoint

## Structure

`PurchaseContractResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string \| undefined` | Optional | The ID of the client who is purchasing the contract. |
| `uniqueClientId` | `bigint \| undefined` | Optional | The Unique ID of the client who is purchasing the contract. |
| `locationId` | `number \| undefined` | Optional | The ID of the location where the contract is being purchased. |
| `contractId` | `number \| undefined` | Optional | The ID of the general contract being purchased. |
| `clientContractId` | `number \| undefined` | Optional | The ID of the specific contract being purchased by this specific client, not to be confused with the `ContractId`, which refers to a general contract that the business offers. |
| `totals` | [`PurchaseContractResponseTotals \| undefined`](../../doc/models/purchase-contract-response-totals.md) | Optional | Totals for the purchase |
| `paymentProcessingFailures` | [`PaymentProcessingFailure[] \| undefined`](../../doc/models/payment-processing-failure.md) | Optional | Contains information only if SCA challenge is indicated. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId6",
  "UniqueClientId": 252,
  "LocationId": 80,
  "ContractId": 10,
  "ClientContractId": 216
}
```

