
# Formula Note Response

An individual Client Formula Note.

## Structure

`FormulaNoteResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | The formula note ID. |
| `clientId` | `string \| undefined` | Optional | The unique Id of the client for the formula note. This is the unique ID for the client in the site where the formula note originated. This is different than the ClientId specified in the request, which is the id for the client assigned by the business. |
| `appointmentId` | `bigint \| undefined` | Optional | The appointment ID that the formula note is related to. |
| `entryDate` | `string \| undefined` | Optional | The date formula note was created. |
| `note` | `string \| undefined` | Optional | The new formula note text. |
| `siteId` | `number \| undefined` | Optional | The site Id. |
| `siteName` | `string \| undefined` | Optional | The site name. |
| `staffFirstName` | `string \| undefined` | Optional | The first name of the staff for the optional associated appointment. If no appointment ID is provided, this will be null. |
| `staffLastName` | `string \| undefined` | Optional | The last name of the staff for the optional associated appointment. If no appointment ID is provided, this will be null. |
| `staffDisplayName` | `string \| undefined` | Optional | The display name of the staff for the optional associated appointment. If no appointment ID is provided, or no display name is specified for the staff member, this will be null. |

## Example (as JSON)

```json
{
  "Id": 160,
  "ClientId": "ClientId2",
  "AppointmentId": 8,
  "EntryDate": "2016-03-13T12:52:32.123Z",
  "Note": "Note4"
}
```

