
# Semester

Semesters help you quickly classify enrollments.

## Structure

`Semester`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | This semester’s unique ID. |
| `name` | `string \| undefined` | Optional | Name of the semester. |
| `description` | `string \| undefined` | Optional | The description of the semester. |
| `startDate` | `string \| undefined` | Optional | Start date of the semester. |
| `endDate` | `string \| undefined` | Optional | End date of the semester. |
| `multiRegistrationDiscount` | `number \| undefined` | Optional | Discount for multiple registration in the semester. |
| `multiRegistrationDeadline` | `string \| undefined` | Optional | Registration deadline of the semester. |
| `active` | `boolean \| undefined` | Optional | When `true`, indicates that the semester is active. |

## Example (as JSON)

```json
{
  "Id": 224,
  "Name": "Name0",
  "Description": "Description6",
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z"
}
```

