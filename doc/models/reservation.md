
# Reservation

Contains information about the reservation.

## Structure

`Reservation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reservationId` | `string \| undefined` | Optional | The unique reservation ID. |
| `reservationExternalId` | `string \| undefined` | Optional | The unique reservation external ID. |
| `classId` | `string \| undefined` | Optional | The unique class ID. |
| `classExternalId` | `string \| undefined` | Optional | The unique class external ID. |
| `memberExternalId` | `string \| undefined` | Optional | The unique member external ID. |
| `reservationType` | `string \| undefined` | Optional | Contains information about the reservation type. |
| `spots` | [`Spot \| undefined`](../../doc/models/spot.md) | Optional | Contains information about the spot details. |
| `isConfirmed` | `boolean \| undefined` | Optional | Boolean value whether it is confirmed. |
| `confirmationDate` | `string \| undefined` | Optional | Contains information about the confirmation date. |

## Example (as JSON)

```json
{
  "ReservationId": "ReservationId2",
  "ReservationExternalId": "ReservationExternalId4",
  "ClassId": "ClassId4",
  "ClassExternalId": "ClassExternalId6",
  "MemberExternalId": "MemberExternalId4"
}
```

