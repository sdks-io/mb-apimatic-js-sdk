
# Get Resource Availabilities Request

## Structure

`GetResourceAvailabilitiesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `string \| undefined` | Optional | Start time |
| `endDate` | `string \| undefined` | Optional | End date. If default, StartDate is used. |
| `resourceIds` | `number[] \| undefined` | Optional | Filter on resourceIds |
| `locationIds` | `number[] \| undefined` | Optional | Filter by location ids (optional) |
| `scheduleTypes` | [`ScheduleType4Enum[] \| undefined`](../../doc/models/schedule-type-4-enum.md) | Optional | Filter by schedule types (optional) |
| `programIds` | `number[] \| undefined` | Optional | Filter by program ids (optional) |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "ResourceIds": [
    52,
    53
  ],
  "LocationIds": [
    210,
    211
  ],
  "ScheduleTypes": [
    "All",
    "Class"
  ]
}
```

