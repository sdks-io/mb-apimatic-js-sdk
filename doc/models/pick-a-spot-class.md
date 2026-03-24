
# Pick a Spot Class

Contains information about the PickASpot classes.

## Structure

`PickASpotClass`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `siteId` | `number \| undefined` | Optional | The unique ID of the Site. |
| `locationId` | `number \| undefined` | Optional | The unique ID of the Location. |
| `classId` | `string \| undefined` | Optional | The unique ID of the Class. |
| `classExternalId` | `string \| undefined` | Optional | The unique Class external ID. |
| `className` | `string \| undefined` | Optional | Contains the class name. |
| `classStartTime` | `string \| undefined` | Optional | Class start time. |
| `classEndTime` | `string \| undefined` | Optional | Class end time. |
| `classMaximumCapacity` | `number \| undefined` | Optional | Contains information about the Class maximum capacity. |
| `roomId` | `string \| undefined` | Optional | The unique Room ID. |
| `spots` | [`Spot \| undefined`](../../doc/models/spot.md) | Optional | Contains information about the spot details. |
| `reservations` | [`Reservation[] \| undefined`](../../doc/models/reservation.md) | Optional | Contains information about the reservation collection. |

## Example (as JSON)

```json
{
  "SiteId": 2,
  "LocationId": 144,
  "ClassId": "ClassId0",
  "ClassExternalId": "ClassExternalId0",
  "ClassName": "ClassName6"
}
```

