
# Client Suspension Info

A Client DTO with Suspension Informatoin

## Structure

`ClientSuspensionInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bookingSuspended` | `boolean \| undefined` | Optional | When 'true', indicates that the client is suspended from booking |
| `suspensionStartDate` | `string \| undefined` | Optional | Indicates the Date that BookingSuspension starts 'YYYY-MM-DD' |
| `suspensionEndDate` | `string \| undefined` | Optional | Indicates the Date that BookingSuspension ends 'YYYY-MM-DD' |

## Example (as JSON)

```json
{
  "BookingSuspended": false,
  "SuspensionStartDate": "SuspensionStartDate6",
  "SuspensionEndDate": "SuspensionEndDate0"
}
```

