
# Session Type

SessionType contains information about the session types in a business.

## Structure

`SessionType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`TypeEnum \| undefined`](../../doc/models/type-enum.md) | Optional | Contains the class description session type. Possible values are:<br><br>* All<br>* Class<br>* Enrollment<br>* Appointment<br>* Resource<br>* Media<br>* Arrival |
| `defaultTimeLength` | `number \| undefined` | Optional | The default amount of time that a session of this type typically lasts. |
| `staffTimeLength` | `number \| undefined` | Optional | The amount of time that a session of this type will last for a specific Staff (when applicable.) |
| `id` | `number \| undefined` | Optional | This session type’s unique ID. |
| `name` | `string \| undefined` | Optional | The name of this session type. |
| `onlineDescription` | `string \| undefined` | Optional | The online description associated with the appointment. |
| `numDeducted` | `number \| undefined` | Optional | The number of sessions that this session type deducts from the pricing option used to pay for this type of session. |
| `programId` | `number \| undefined` | Optional | This session type’s service category ID. |
| `category` | `string \| undefined` | Optional | This session type’s category. |
| `categoryId` | `number \| undefined` | Optional | This session type’s category ID. |
| `subcategory` | `string \| undefined` | Optional | This session type’s subcategory. |
| `subcategoryId` | `number \| undefined` | Optional | This session type’s subcategory ID. |
| `availableForAddOn` | `boolean \| undefined` | Optional | This session type’s Add On Flag. |

## Example (as JSON)

```json
{
  "Type": "Class",
  "DefaultTimeLength": 30,
  "StaffTimeLength": 52,
  "Id": 52,
  "Name": "Name8"
}
```

