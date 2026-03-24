
# Contact Log

A contact log.

## Structure

`ContactLog`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | The contact log’s ID. |
| `text` | `string \| undefined` | Optional | The contact log’s body text. |
| `createdDateTime` | `string \| undefined` | Optional | The local date and time when the contact log was created. |
| `followupByDate` | `string \| undefined` | Optional | The date by which the assigned staff member should close or follow up on this contact log. |
| `contactMethod` | `string \| undefined` | Optional | The method by which the client wants to be contacted. |
| `contactName` | `string \| undefined` | Optional | The name of the client to contact. |
| `client` | [`MClient \| undefined`](../../doc/models/m-client.md) | Optional | The Client. |
| `createdBy` | [`Staff \| undefined`](../../doc/models/staff.md) | Optional | The Staff |
| `assignedTo` | [`Staff \| undefined`](../../doc/models/staff.md) | Optional | The Staff |
| `comments` | [`ContactLogComment[] \| undefined`](../../doc/models/contact-log-comment.md) | Optional | Information about the comment. |
| `types` | [`ContactLogType[] \| undefined`](../../doc/models/contact-log-type.md) | Optional | Information about the type of contact log. |

## Example (as JSON)

```json
{
  "Id": 128,
  "Text": "Text2",
  "CreatedDateTime": "2016-03-13T12:52:32.123Z",
  "FollowupByDate": "2016-03-13T12:52:32.123Z",
  "ContactMethod": "ContactMethod6"
}
```

