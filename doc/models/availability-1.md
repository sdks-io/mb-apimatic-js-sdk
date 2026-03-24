
# Availability 1

The availability of a specific staff

## Structure

`Availability1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | Id of the availability |
| `staff` | [`Staff1 \| undefined`](../../doc/models/staff-1.md) | Optional | - |
| `sessionType` | [`SessionType1 \| undefined`](../../doc/models/session-type-1.md) | Optional | - |
| `programs` | [`Program1[] \| undefined`](../../doc/models/program-1.md) | Optional | Availabilities program list. |
| `startDateTime` | `string \| undefined` | Optional | Availabilities start date and time. |
| `endDateTime` | `string \| undefined` | Optional | Availabilities end date and time. |
| `bookableEndDateTime` | `string \| undefined` | Optional | Availabilities bookable end date and time. |
| `location` | [`Location1 \| undefined`](../../doc/models/location-1.md) | Optional | - |
| `prepTime` | `number \| undefined` | Optional | Appointment prep time |
| `finishTime` | `number \| undefined` | Optional | Appointment finish time |
| `isMasked` | `boolean \| undefined` | Optional | - |
| `showPublic` | `boolean \| undefined` | Optional | - |
| `resourceAvailabilities` | [`ResourceAvailability1[] \| undefined`](../../doc/models/resource-availability-1.md) | Optional | List of resource availabilities that can be booked with this session type. |

## Example (as JSON)

```json
{
  "Id": 176,
  "Staff": {
    "Id": 176,
    "FirstName": "FirstName6",
    "LastName": "LastName6",
    "DisplayName": "DisplayName4",
    "Email": "Email6"
  },
  "SessionType": {
    "Type": "DropIn",
    "DefaultTimeLength": 30,
    "StaffTimeLength": 52,
    "ProgramId": 60,
    "NumDeducted": 64
  },
  "Programs": [
    {
      "CancelOffset": 182,
      "Id": 192,
      "Name": "Name8",
      "ScheduleType": "Appointment",
      "ContentFormat": "Mindbody"
    }
  ],
  "StartDateTime": "2016-03-13T12:52:32.123Z"
}
```

