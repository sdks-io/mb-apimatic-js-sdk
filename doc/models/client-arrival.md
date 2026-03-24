
# Client Arrival

## Structure

`ClientArrival`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `arrivalProgramID` | `number \| undefined` | Optional | Arrival program id |
| `arrivalProgramName` | `string \| undefined` | Optional | Arrival program name |
| `canAccess` | `boolean \| undefined` | Optional | Property to check client can access arrival service. |
| `locationsIDs` | `number[] \| undefined` | Optional | List of locations where arrival service can availed |

## Example (as JSON)

```json
{
  "ArrivalProgramID": 208,
  "ArrivalProgramName": "ArrivalProgramName2",
  "CanAccess": false,
  "LocationsIDs": [
    231,
    232,
    233
  ]
}
```

