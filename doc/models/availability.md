
# Availability

A staff availability entry

## Structure

`Availability`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The ID of the availability. |
| `staff` | [`Staff \| undefined`](../../doc/models/staff.md) | Optional | The Staff |
| `sessionType` | [`SessionType \| undefined`](../../doc/models/session-type.md) | Optional | SessionType contains information about the session types in a business. |
| `programs` | [`Program[] \| undefined`](../../doc/models/program.md) | Optional | Contains information about the programs. |
| `startDateTime` | `string \| undefined` | Optional | The date and time the availability starts. |
| `endDateTime` | `string \| undefined` | Optional | The date and time the availability ends. |
| `bookableEndDateTime` | `string \| undefined` | Optional | The time of day that the last appointment can start. |
| `location` | [`Location \| undefined`](../../doc/models/location.md) | Optional | - |
| `prepTime` | `number \| undefined` | Optional | Prep time in minutes |
| `finishTime` | `number \| undefined` | Optional | Finish time in minutes |
| `isMasked` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member's name for availabilty is masked.<br>When `false`, indicates that the staff member's name for availabilty is not masked. |
| `showPublic` | `boolean \| undefined` | Optional | When `true`, indicates that the schedule is shown to the clients.<br>When `false`, indicates that the schedule is hidden from the clients. |
| `resourceAvailabilities` | [`ResourceAvailability[] \| undefined`](../../doc/models/resource-availability.md) | Optional | Contains information about resources availability for the specified session type. |

## Example (as JSON)

```json
{
  "Id": 158,
  "Staff": {
    "Address": "Address8",
    "AppointmentInstructor": false,
    "AlwaysAllowDoubleBooking": false,
    "Bio": "Bio2",
    "City": "City8"
  },
  "SessionType": {
    "Type": "Class",
    "DefaultTimeLength": 30,
    "StaffTimeLength": 52,
    "Id": 52,
    "Name": "Name8"
  },
  "Programs": [
    {
      "Id": 192,
      "Name": "Name8",
      "ScheduleType": "Appointment",
      "CancelOffset": 182,
      "ContentFormats": [
        "ContentFormats9"
      ]
    },
    {
      "Id": 192,
      "Name": "Name8",
      "ScheduleType": "Appointment",
      "CancelOffset": 182,
      "ContentFormats": [
        "ContentFormats9"
      ]
    },
    {
      "Id": 192,
      "Name": "Name8",
      "ScheduleType": "Appointment",
      "CancelOffset": 182,
      "ContentFormats": [
        "ContentFormats9"
      ]
    }
  ],
  "StartDateTime": "2016-03-13T12:52:32.123Z"
}
```

