
# Get Class Schedules Request

## Structure

`GetClassSchedulesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classScheduleIds` | `number[] \| undefined` | Optional | The class schedule IDs.<br><br />Default: **all** |
| `endDate` | `string \| undefined` | Optional | The end date of the range. Return any active enrollments that occur on or before this day.<br><br />Default: **StartDate** |
| `locationIds` | `number[] \| undefined` | Optional | The location IDs.<br><br />Default: **all** |
| `programIds` | `number[] \| undefined` | Optional | The program IDs.<br><br />Default: **all** |
| `sessionTypeIds` | `number[] \| undefined` | Optional | The session type IDs.<br><br />Default: **all** |
| `staffIds` | `bigint[] \| undefined` | Optional | The staff IDs.<br><br />Default: **all** |
| `startDate` | `string \| undefined` | Optional | The start date of the range. Return any active enrollments that occur on or after this day.<br><br />Default: **today’s date** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClassScheduleIds": [
    140
  ],
  "EndDate": "2016-03-13T12:52:32.123Z",
  "LocationIds": [
    104
  ],
  "ProgramIds": [
    126,
    127,
    128
  ],
  "SessionTypeIds": [
    4,
    3
  ]
}
```

