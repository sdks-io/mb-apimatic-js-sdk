
# Get Contracts Request

Request query information for GET sale/contracts endpoint

## Structure

`GetContractsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contractIds` | `number[] \| undefined` | Optional | When included, the response only contains details about the specified contract IDs. |
| `soldOnline` | `boolean \| undefined` | Optional | When `true`, the response only contains details about contracts and AutoPay options that can be sold online.<br>When `false`, all contracts are returned.<br>Default: **false** |
| `locationId` | `number` | Required | The ID of the location that has the requested contracts and AutoPay options. |
| `uniqueClientId` | `bigint \| undefined` | Optional | The ID of the client. |
| `promoCode` | `string \| undefined` | Optional | PromoCode to apply |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ContractIds": [
    10
  ],
  "SoldOnline": false,
  "LocationId": 104,
  "UniqueClientId": 20,
  "PromoCode": "PromoCode0",
  "Limit": 154
}
```

