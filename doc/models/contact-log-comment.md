
# Contact Log Comment

A contact log comment.

## Structure

`ContactLogComment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The comment’s ID. |
| `text` | `string \| undefined` | Optional | The comment’s body text. |
| `createdDateTime` | `string \| undefined` | Optional | The local time when the comment was created. |
| `createdBy` | [`Staff \| undefined`](../../doc/models/staff.md) | Optional | The Staff |

## Example (as JSON)

```json
{
  "Id": 50,
  "Text": "Text4",
  "CreatedDateTime": "2016-03-13T12:52:32.123Z",
  "CreatedBy": {
    "Address": "Address0",
    "AppointmentInstructor": false,
    "AlwaysAllowDoubleBooking": false,
    "Bio": "Bio4",
    "City": "City0"
  }
}
```

