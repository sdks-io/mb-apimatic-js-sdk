
# Substitute Teacher Class

Represents a single class instance. Used in SubstituteClassTeacher endpoint.

## Structure

`SubstituteTeacherClass`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classScheduleId` | `number \| undefined` | Optional | The class schedule ID of the requested class. |
| `location` | [`Location \| undefined`](../../doc/models/location.md) | Optional | - |
| `maxCapacity` | `number \| undefined` | Optional | The total number of bookings allowed in the class. |
| `webCapacity` | `number \| undefined` | Optional | The total number of online bookings allowed in the class. |
| `totalBooked` | `number \| undefined` | Optional | The total number of clients who are booked into the class prior to this call being made. |
| `totalBookedWaitlist` | `number \| undefined` | Optional | The total number of booked clients who are on the waiting list for the class prior to this call being made. |
| `webBooked` | `number \| undefined` | Optional | The total number of bookings in the class made by online users, prior to this call being made. This property is the current number of bookings counted toward the `WebCapacity` limit. |
| `semesterId` | `number \| undefined` | Optional | Identifies the semester assigned to this class. |
| `isCanceled` | `boolean \| undefined` | Optional | When `true`, indicates that the class has been canceled.<br /><br>When `false`, indicates that the class has not been canceled and may still be bookable. |
| `substitute` | `boolean \| undefined` | Optional | When `true`, indicates that the class is being taught by a substitute teacher. |
| `active` | `boolean \| undefined` | Optional | When `true`, indicates that the class is being shown to clients in consumer mode. |
| `isWaitlistAvailable` | `boolean \| undefined` | Optional | When `true`, indicates that the class has a waiting list and there is space available on the waiting list for another client.<br /><br>When `false`, indicates either that the class does not have a waiting list or there is no space available on the class waiting list. |
| `hideCancel` | `boolean \| undefined` | Optional | When `true`, indicates that this class is should not be shown to clients when `IsCancelled` is `true`.<br /><br>When `false`, indicates that this class is should be shown to clients when `IsCancelled` is `true`.<br /><br>This property can be ignored when the `IsCancelled` property is `false`. |
| `id` | `number \| undefined` | Optional | The unique identifier of the class. |
| `isAvailable` | `boolean \| undefined` | Optional | When `true`, indicates that the class can be booked.<br /><br>When `false`, that the class cannot be booked at this time. |
| `startDateTime` | `string \| undefined` | Optional | The date and time that this class is scheduled to start. |
| `endDateTime` | `string \| undefined` | Optional | The date and time when this class is scheduled to end. |
| `lastModifiedDateTime` | `string \| undefined` | Optional | The last time the class was modified. |
| `classDescription` | [`ClassDescription \| undefined`](../../doc/models/class-description.md) | Optional | Represents a class definition. The class meets at the start time, goes until the end time. |
| `staff` | [`Staff \| undefined`](../../doc/models/staff.md) | Optional | The Staff |
| `virtualStreamLink` | `string \| undefined` | Optional | The URL for the pre-recorded live stream for the class if hosted on the mindbody virtual wellness platform |

## Example (as JSON)

```json
{
  "ClassScheduleId": 190,
  "Location": {
    "AdditionalImageURLs": [
      "AdditionalImageURLs4"
    ],
    "Address": "Address2",
    "Address2": "Address24",
    "Amenities": [
      {
        "Id": 214,
        "Name": "Name8"
      },
      {
        "Id": 214,
        "Name": "Name8"
      },
      {
        "Id": 214,
        "Name": "Name8"
      }
    ],
    "BusinessDescription": "BusinessDescription8"
  },
  "MaxCapacity": 108,
  "WebCapacity": 154,
  "TotalBooked": 170
}
```

