
# Add Appointment Add on Response

## Structure

`AddAppointmentAddOnResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `appointmentId` | `bigint \| undefined` | Optional | This is the id of the main appointment we added on to |
| `addOnAppointmentId` | `bigint \| undefined` | Optional | This is the id for the newly created add-on appointment |

## Example (as JSON)

```json
{
  "AppointmentId": 26,
  "AddOnAppointmentId": 112
}
```

