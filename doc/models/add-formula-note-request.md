
# Add Formula Note Request

## Structure

`AddFormulaNoteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string` | Required | The ID of the client who needs to have a formula note added. |
| `appointmentId` | `bigint \| undefined` | Optional | The appointment ID that the formula note is related to. |
| `note` | `string` | Required | The new formula note text. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "AppointmentId": 120,
  "Note": "Note0"
}
```

