
# Get Available Dates Request

## Structure

`GetAvailableDatesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sessionTypeId` | `number` | Required | required requested session type ID. |
| `locationId` | `number \| undefined` | Optional | optional requested location ID. |
| `staffId` | `bigint \| undefined` | Optional | optional requested staff ID. |
| `startDate` | `string \| undefined` | Optional | The start date of the requested date range. If omitted, the default is used.<br><br />Default: **today’s date** |
| `endDate` | `string \| undefined` | Optional | The end date of the requested date range.<br><br />Default: **StartDate** |

## Example (as JSON)

```json
{
  "SessionTypeId": 14,
  "LocationId": 170,
  "StaffId": 120,
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z"
}
```

