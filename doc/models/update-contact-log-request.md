
# Update Contact Log Request

## Structure

`UpdateContactLogRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The ID of the contact log being updated. |
| `test` | `boolean \| undefined` | Optional | When `true`, indicates that this is a test request and no data is inserted into the subscriber’s database.<br /><br>When `false`, the database is updated. |
| `assignedToStaffId` | `bigint \| undefined` | Optional | The ID of the staff member to whom the contact log is now being assigned. |
| `text` | `string \| undefined` | Optional | The contact log’s new text. |
| `contactName` | `string \| undefined` | Optional | The name of the new person to be contacted by the assigned staff member. |
| `followupByDate` | `string \| undefined` | Optional | The new date by which the assigned staff member should complete this contact log. |
| `contactMethod` | `string \| undefined` | Optional | The new method by which the client wants to be contacted. |
| `isComplete` | `boolean \| undefined` | Optional | When `true`, indicates that the contact log is complete.<br>When `false`, indicates the contact log isn’t complete. |
| `comments` | [`UpdateContactLogComment[] \| undefined`](../../doc/models/update-contact-log-comment.md) | Optional | Contains information about the comments being updated or added to the contact log. Comments that have an ID of `0` are added to the contact log. |
| `types` | [`UpdateContactLogType[] \| undefined`](../../doc/models/update-contact-log-type.md) | Optional | Contains information about the contact logs types being assigned to the contact log, in addition to the contact log types that are already assigned. |

## Example (as JSON)

```json
{
  "Id": 86,
  "Test": false,
  "AssignedToStaffId": 110,
  "Text": "Text8",
  "ContactName": "ContactName6"
}
```

