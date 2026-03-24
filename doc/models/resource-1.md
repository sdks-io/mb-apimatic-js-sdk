
# Resource 1

## Structure

`Resource1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | - |
| `name` | `string \| undefined` | Optional | - |
| `locationId` | `number \| undefined` | Optional | - |
| `isActive` | `boolean \| undefined` | Optional | - |
| `scheduleTypes` | [`ScheduleType4Enum[] \| undefined`](../../doc/models/schedule-type-4-enum.md) | Optional | - |
| `programIds` | `number[] \| undefined` | Optional | - |
| `sessionTypeIds` | `number[] \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "Id": 168,
  "Name": "Name8",
  "LocationId": 28,
  "IsActive": false,
  "ScheduleTypes": [
    "Media",
    "Resource",
    "Appointment"
  ]
}
```

