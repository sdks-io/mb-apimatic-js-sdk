
# Add Appointment Add on Request

Creates an add-on for an appointment

## Structure

`AddAppointmentAddOnRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `applyPayment` | `boolean \| undefined` | Optional | When `true`, indicates that a payment should be applied to the appointment. Currently only ApplyPayment=false is implemented.<br>Default: **true** |
| `appointmentId` | `bigint \| undefined` | Optional | The appointment ID the add-on is getting added to. |
| `sessionTypeId` | `number \| undefined` | Optional | The session type associated with the new appointment add-on. |
| `staffId` | `bigint \| undefined` | Optional | The ID of the staff member who is adding the new appointment add-on.<br>Default: staff member performing the appointment. |
| `test` | `boolean \| undefined` | Optional | When `true`, indicates that the method is to be validated, but no new appointment add-on data is added.<br>Default: **false** |

## Example (as JSON)

```json
{
  "ApplyPayment": false,
  "AppointmentId": 8,
  "SessionTypeId": 64,
  "StaffId": 170,
  "Test": false
}
```

