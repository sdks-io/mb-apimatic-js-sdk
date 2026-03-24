
# Update Appointment Request

## Structure

`UpdateAppointmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `appointmentId` | `bigint` | Required | A unique ID for the appointment. |
| `endDateTime` | `string \| undefined` | Optional | The end date and time of the new appointment.<br><br />Default: **StartDateTime**, offset by the staff member’s default appointment duration. |
| `execute` | `string \| undefined` | Optional | The action taken to add this appointment. Possible values are: confirm, unconfirm, arrive, unarrive, cancel, latecancel, complete. |
| `genderPreference` | `string \| undefined` | Optional | The client’s service provider gender preference. |
| `notes` | `string \| undefined` | Optional | Any general notes about this appointment. |
| `partnerExternalId` | `string \| undefined` | Optional | Optional external key for api partners. |
| `providerId` | `string \| undefined` | Optional | If a user has Complementary and Alternative Medicine features enabled, this parameter assigns a provider ID to the appointment. |
| `resourceIds` | `number[] \| undefined` | Optional | A list of resource IDs to associate with the new appointment. |
| `sendEmail` | `boolean \| undefined` | Optional | Whether to send client an email for cancellations. An email is sent only if the client has an email address and automatic emails have been set up.<br><br />Default: **false** |
| `sessionTypeId` | `number \| undefined` | Optional | The session type associated with the new appointment. |
| `staffId` | `bigint \| undefined` | Optional | The ID of the staff member who is adding the new appointment. |
| `startDateTime` | `string \| undefined` | Optional | The start date and time of the new appointment. |
| `applyPayment` | `boolean \| undefined` | Optional | When `true`, appointment will be updated with a current applicable client service from the clients account.<br><br />Default: **false** |
| `test` | `boolean \| undefined` | Optional | When `true`, indicates that the method is to be validated, but no new appointment data is added.<br><br />Default: **false** |

## Example (as JSON)

```json
{
  "AppointmentId": 232,
  "EndDateTime": "2016-03-13T12:52:32.123Z",
  "Execute": "Execute6",
  "GenderPreference": "GenderPreference8",
  "Notes": "Notes0",
  "PartnerExternalId": "PartnerExternalId8"
}
```

