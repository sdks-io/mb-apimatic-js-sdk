
# Get Staff Session Types Request

## Structure

`GetStaffSessionTypesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `staffId` | `bigint` | Required | The ID of the staff member whose session types you want to return. |
| `programIds` | `number[] \| undefined` | Optional | Filters results to session types that belong to one of the given program IDs. If omitted, all program IDs return. |
| `onlineOnly` | `boolean \| undefined` | Optional | When `true`, indicates that only the session types that can be booked online should be returned.<br>Default: **false** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "StaffId": 168,
  "ProgramIds": [
    218
  ],
  "OnlineOnly": false,
  "Limit": 12,
  "Offset": 202
}
```

