
# Get Staff Appointments Request

## Structure

`GetStaffAppointmentsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `appointmentIds` | `number[] \| undefined` | Optional | A list of the requested appointment IDs. |
| `locationIds` | `number[] \| undefined` | Optional | A list of the requested location IDs. |
| `startDate` | `string \| undefined` | Optional | The start date of the requested date range. If omitted, the default is used.<br><br />Default: **today's date** |
| `endDate` | `string \| undefined` | Optional | The end date of the requested date range.<br><br />Default: **StartDate** |
| `staffIds` | `bigint[] \| undefined` | Optional | List of staff IDs to be returned. Omit parameter to return staff appointments for all staff. |
| `clientId` | `string \| undefined` | Optional | The client ID to be returned. |
| `useSiteSettingsStaffName` | `boolean \| undefined` | Optional | When `true`, the staff DisplayName will be populated based on site-level settings.<br>When `false` or omitted, the staff DisplayName will contain only the FirstName. |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "AppointmentIds": [
    222,
    223,
    224
  ],
  "LocationIds": [
    86
  ],
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "StaffIds": [
    113,
    114
  ]
}
```

