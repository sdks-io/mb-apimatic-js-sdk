
# Class Description

Represents a class definition. The class meets at the start time, goes until the end time.

## Structure

`ClassDescription`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `active` | `boolean \| undefined` | Optional | When `true`, indicates that the business can assign this class description to new class schedules.<br /><br>When `false`, indicates that the business cannot assign this class description to new class schedules. |
| `description` | `string \| undefined` | Optional | The long version of the class description. |
| `id` | `number \| undefined` | Optional | The class description's ID. |
| `imageURL` | `string \| undefined` | Optional | The class description's image URL, if any. If it does not exist, nothing is returned. |
| `lastUpdated` | `string \| undefined` | Optional | The date this class description was last modified. |
| `level` | [`Level \| undefined`](../../doc/models/level.md) | Optional | A session level. |
| `name` | `string \| undefined` | Optional | The name of this class description. |
| `notes` | `string \| undefined` | Optional | Any notes about the class description. |
| `prereq` | `string \| undefined` | Optional | Any prerequisites for the class. |
| `program` | [`Program \| undefined`](../../doc/models/program.md) | Optional | - |
| `sessionType` | [`SessionType \| undefined`](../../doc/models/session-type.md) | Optional | SessionType contains information about the session types in a business. |
| `category` | `string \| undefined` | Optional | The category of this class description. |
| `categoryId` | `number \| undefined` | Optional | The category ID of this class description. |
| `subcategory` | `string \| undefined` | Optional | The subcategory of this class description. |
| `subcategoryId` | `number \| undefined` | Optional | The subcategory ID of this class description. |

## Example (as JSON)

```json
{
  "Active": false,
  "Description": "Description6",
  "Id": 110,
  "ImageURL": "ImageURL2",
  "LastUpdated": "2016-03-13T12:52:32.123Z"
}
```

