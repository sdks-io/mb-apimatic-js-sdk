
# Get Client Rewards Request

## Structure

`GetClientRewardsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string` | Required | The ID of the client. |
| `startDate` | `string \| undefined` | Optional | The start date of transaction.<br>Default: **today** |
| `endDate` | `string \| undefined` | Optional | The end date of transaction.<br>Default: **StartDate** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "Limit": 218,
  "Offset": 152
}
```

