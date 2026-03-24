
# Get Schedule Items Request

## Structure

`GetScheduleItemsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationIds` | `number[] \| undefined` | Optional | A list of requested location IDs. |
| `staffIds` | `bigint[] \| undefined` | Optional | A list of requested staff IDs. |
| `startDate` | `string \| undefined` | Optional | The start date of the requested date range.<br><br />Default: **today’s date** |
| `endDate` | `string \| undefined` | Optional | The end date of the requested date range.<br><br />Default: **today’s date** |
| `ignorePrepFinishTimes` | `boolean \| undefined` | Optional | When `true`, appointment preparation and finish unavailabilities are not returned.<br><br />Default: **false** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "LocationIds": [
    132,
    133
  ],
  "StaffIds": [
    47
  ],
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "IgnorePrepFinishTimes": false
}
```

