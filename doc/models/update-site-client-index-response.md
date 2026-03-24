
# Update Site Client Index Response

## Structure

`UpdateSiteClientIndexResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientIndexID` | `number \| undefined` | Optional | ID of the client index. |
| `clientIndexName` | `string \| undefined` | Optional | The name of the client index. |
| `active` | `boolean \| undefined` | Optional | Indicates if Client Index is Active |
| `showOnNewClient` | `boolean \| undefined` | Optional | Indicates if Client Index is shown on a new client profile |
| `showOnEnrollmentRoster` | `boolean \| undefined` | Optional | Indicates if Client Index is shown on Enrollement Roster |
| `editOnEnrollmentRoster` | `boolean \| undefined` | Optional | Indicates if Client Index can be edited on Enrollement Roster |
| `sortOrder` | `number \| undefined` | Optional | Indicates sort order |
| `showInConsumerMode` | `boolean \| undefined` | Optional | Indicates if Client Index is shown in consumer mode. |
| `requiredConsumerMode` | `boolean \| undefined` | Optional | Indicates if the index is required when creating profiles in consumer mode. |
| `requiredBizMode` | `boolean \| undefined` | Optional | Indicates if the index is required when creating profiles in business mode. |

## Example (as JSON)

```json
{
  "ClientIndexID": 114,
  "ClientIndexName": "ClientIndexName8",
  "Active": false,
  "ShowOnNewClient": false,
  "ShowOnEnrollmentRoster": false
}
```

