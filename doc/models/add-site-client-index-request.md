
# Add Site Client Index Request

## Structure

`AddSiteClientIndexRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientIndexName` | `string` | Required | The name of the client index. |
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
  "ClientIndexName": "ClientIndexName2",
  "Active": false,
  "ShowOnNewClient": false,
  "ShowOnEnrollmentRoster": false,
  "EditOnEnrollmentRoster": false,
  "SortOrder": 222
}
```

