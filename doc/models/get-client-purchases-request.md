
# Get Client Purchases Request

## Structure

`GetClientPurchasesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string` | Required | The ID of the client you are querying for purchases. |
| `uniqueClientId` | `bigint \| undefined` | Optional | The unique ID of the requested client. |
| `startDate` | `string \| undefined` | Optional | Filters results to purchases made on or after this timestamp.<br /><br>Default: **now** |
| `endDate` | `string \| undefined` | Optional | Filters results to purchases made before this timestamp.<br /><br>Default: **end of today** |
| `saleId` | `number \| undefined` | Optional | Filters results to the single record associated with this ID. |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId6",
  "UniqueClientId": 212,
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "SaleId": 152,
  "Limit": 90
}
```

