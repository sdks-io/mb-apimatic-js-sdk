
# Appointment 1

An appointment

## Structure

`Appointment1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `genderPreference` | `string \| undefined` | Optional | Prefered gender of appointment. |
| `duration` | `number \| undefined` | Optional | Duration of appointment. |
| `providerId` | `string \| undefined` | Optional | If a user has Complementary and Alternative Medicine features enabled,<br>this will allow a Provider ID to be assigned to an appointment. |
| `id` | `bigint \| undefined` | Optional | The unique ID of the appointment. |
| `status` | [`Status1Enum \| undefined`](../../doc/models/status-1-enum.md) | Optional | The status of this appointment. |
| `startDateTime` | `string \| undefined` | Optional | The date and time the appointment will start. |
| `endDateTime` | `string \| undefined` | Optional | The date and time the appointment will end. |
| `notes` | `string \| undefined` | Optional | The appointment notes. |
| `partnerExternalId` | `string \| undefined` | Optional | Optional external key for api partners. |
| `staffRequested` | `boolean \| undefined` | Optional | Whether the staff member was requested specifically by the client. |
| `programId` | `number \| undefined` | Optional | The ID of the program this appointment belongs to. |
| `waitlistEntryId` | `bigint \| undefined` | Optional | The ID of the appointment waitlist. |
| `sessionTypeId` | `number \| undefined` | Optional | The ID of the session type of this appointment. |
| `locationId` | `number \| undefined` | Optional | The ID of the location where this appointment will take place. |
| `staffId` | `bigint \| undefined` | Optional | The ID of the staff member instructing this appointment. |
| `clientId` | `string \| undefined` | Optional | The RSSID of the client booked for this appointment. |
| `firstAppointment` | `boolean \| undefined` | Optional | Whether this is the client's first appointment at the site. |
| `clientServiceId` | `bigint \| undefined` | Optional | The ID of the pass on the client's account that is paying for this appointment. |
| `resources` | [`Resource[] \| undefined`](../../doc/models/resource.md) | Optional | The resources this appointment is using. |
| `addOns` | [`AddOnSmall1[] \| undefined`](../../doc/models/add-on-small-1.md) | Optional | The Add-Ons Associated with this appointment |
| `isWaitlist` | `boolean \| undefined` | Optional | Whether to add appointment to waitlist. |
| `onlineDescription` | `string \| undefined` | Optional | Online Description associated with the appointment |

## Example (as JSON)

```json
{
  "GenderPreference": "GenderPreference8",
  "Duration": 102,
  "ProviderId": "ProviderId0",
  "Id": 56,
  "Status": "Confirmed"
}
```

