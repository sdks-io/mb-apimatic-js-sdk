
# Get Resources Request

## Structure

`GetResourcesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceIds` | `number[] \| undefined` | Optional | Filter on resourceIds |
| `locationIds` | `number[] \| undefined` | Optional | Filter by location ids (optional) |
| `scheduleTypes` | [`ScheduleType4Enum[] \| undefined`](../../doc/models/schedule-type-4-enum.md) | Optional | Filter by schedule types (optional) |
| `programIds` | `number[] \| undefined` | Optional | Filter by program ids (optional) |
| `includeInactive` | `boolean \| undefined` | Optional | Enable to include inactive |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ResourceIds": [
    220
  ],
  "LocationIds": [
    226,
    227,
    228
  ],
  "ScheduleTypes": [
    "Enrollment",
    "Appointment",
    "Resource"
  ],
  "ProgramIds": [
    248,
    249
  ],
  "IncludeInactive": false
}
```

