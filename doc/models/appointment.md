
# Appointment

Contains information about an appointment.

## Structure

`Appointment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `genderPreference` | [`GenderPreferenceEnum \| undefined`](../../doc/models/gender-preference-enum.md) | Optional | The prefered gender of the appointment provider.<br>Possible values are:<br><br>* None<br>* Female<br>* Male |
| `duration` | `number \| undefined` | Optional | The duration of the appointment. |
| `providerId` | `string \| undefined` | Optional | If a user has Complementary and Alternative Medicine features enabled, this property indicates the provider assigned to the appointment. |
| `id` | `bigint \| undefined` | Optional | The unique ID of the appointment. |
| `status` | [`StatusEnum \| undefined`](../../doc/models/status-enum.md) | Optional | The status of this appointment.<br>Possible values are:<br><br>* None<br>* Requested<br>* Booked<br>* Completed<br>* Confirmed<br>* Arrived<br>* NoShow<br>* Cancelled<br>* LateCancelled |
| `startDateTime` | `string \| undefined` | Optional | The date and time the appointment is to start. |
| `endDateTime` | `string \| undefined` | Optional | The date and time the appointment is to end. |
| `notes` | `string \| undefined` | Optional | Any notes associated with the appointment. |
| `partnerExternalId` | `string \| undefined` | Optional | Optional external key for api partners. |
| `staffRequested` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member was requested specifically by the client. |
| `programId` | `number \| undefined` | Optional | The ID of the program to which this appointment belongs. |
| `sessionTypeId` | `number \| undefined` | Optional | The ID of the session type of this appointment. |
| `locationId` | `number \| undefined` | Optional | The ID of the location where this appointment is to take place. |
| `staffId` | `bigint \| undefined` | Optional | The ID of the staff member providing the service for this appointment. |
| `staff` | [`AppointmentStaff \| undefined`](../../doc/models/appointment-staff.md) | Optional | - |
| `clientId` | `string \| undefined` | Optional | The RSSID of the client who is booked for this appointment. |
| `firstAppointment` | `boolean \| undefined` | Optional | When `true`, indicates that this is the client’s first appointment at this site. |
| `isWaitlist` | `boolean \| undefined` | Optional | When `true`, indicates that the client should be added to a specific appointment waiting list.<br>When `false`, the client should not be added to the waiting list.<br>Default: *false* |
| `waitlistEntryId` | `bigint \| undefined` | Optional | The unique ID of the appointment waitlist. |
| `clientServiceId` | `bigint \| undefined` | Optional | The ID of the pass on the client’s account that is to pay for this appointment. |
| `resources` | [`ResourceSlim[] \| undefined`](../../doc/models/resource-slim.md) | Optional | The resources this appointment is to use. |
| `addOns` | [`AddOnSmall[] \| undefined`](../../doc/models/add-on-small.md) | Optional | Any AddOns associated with the appointment |
| `onlineDescription` | `string \| undefined` | Optional | Online Description associated with the appointment |

## Example (as JSON)

```json
{
  "GenderPreference": "None",
  "Duration": 182,
  "ProviderId": "ProviderId6",
  "Id": 136,
  "Status": "None"
}
```

