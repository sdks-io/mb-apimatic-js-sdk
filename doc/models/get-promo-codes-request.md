
# Get Promo Codes Request

## Structure

`GetPromoCodesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `activeOnly` | `boolean \| undefined` | Optional | If true, filters results to show only promocodes that are active. If **false**, all promocodes are returned.<br>Default: **true** |
| `onlineOnly` | `boolean \| undefined` | Optional | If `true`, filters results to show only promocodes that can be used for online sale.<br>If `false`, all promocodes are returned.<br>Default: **false** |
| `startDate` | `string \| undefined` | Optional | Filters results to promocodes that were activated after this date. |
| `endDate` | `string \| undefined` | Optional | Filters results to promocodes that were activated before this date. |
| `lastModifiedDate` | `string \| undefined` | Optional | Filters results to promocodes that were modified on or after this date. |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ActiveOnly": false,
  "OnlineOnly": false,
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "LastModifiedDate": "2016-03-13T12:52:32.123Z"
}
```

