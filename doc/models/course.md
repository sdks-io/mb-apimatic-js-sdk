
# Course

A course.

## Structure

`Course`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | The course ID. |
| `name` | `string \| undefined` | Optional | The course name. |
| `description` | `string \| undefined` | Optional | A description of the course. |
| `notes` | `string \| undefined` | Optional | Any notes that have been written about the course. |
| `startDate` | `string \| undefined` | Optional | Date and time that the course starts. |
| `endDate` | `string \| undefined` | Optional | Date and time that the course ends. |
| `location` | [`Location \| undefined`](../../doc/models/location.md) | Optional | - |
| `organizer` | [`Staff \| undefined`](../../doc/models/staff.md) | Optional | The Staff |
| `program` | [`Program \| undefined`](../../doc/models/program.md) | Optional | - |
| `imageUrl` | `string \| undefined` | Optional | The URL of the image associated with this course, if one exists. |

## Example (as JSON)

```json
{
  "Id": 0,
  "Name": "Name6",
  "Description": "Description0",
  "Notes": "Notes2",
  "StartDate": "2016-03-13T12:52:32.123Z"
}
```

