
# Get Courses Request

This is the request class for the get courses API

## Structure

`GetCoursesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationIDs` | `number[] \| undefined` | Optional | Return only courses that are available for the specified LocationIds. |
| `courseIDs` | `bigint[] \| undefined` | Optional | Return only courses that are available for the specified CourseIds. |
| `staffIDs` | `bigint[] \| undefined` | Optional | Return only courses that are available for the specified StaffIds. |
| `programIDs` | `number[] \| undefined` | Optional | Return only courses that are available for the specified ProgramIds. |
| `startDate` | `string \| undefined` | Optional | The start date range. Any active courses that are on or after this day.<br><br />(optional) Defaults to today. |
| `endDate` | `string \| undefined` | Optional | The end date range. Any active courses that are on or before this day.<br><br />(optional) Defaults to StartDate. |
| `semesterIDs` | `number[] \| undefined` | Optional | Return only courses that are available for the specified SemesterIds. |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "LocationIDs": [
    129,
    130
  ],
  "CourseIDs": [
    81,
    82
  ],
  "StaffIDs": [
    209,
    210,
    211
  ],
  "ProgramIDs": [
    228
  ],
  "StartDate": "2016-03-13T12:52:32.123Z"
}
```

