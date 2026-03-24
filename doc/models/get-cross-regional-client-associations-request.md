
# Get Cross Regional Client Associations Request

## Structure

`GetCrossRegionalClientAssociationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uniqueClientId` | `bigint \| undefined` | Optional | Looks up the cross regional associations by the unique client’s ID.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId' OR the 'Email'.<br>'UniqueClientId' takes precedence when provided. If not, but both 'ClientId' and 'Email' are provided, 'ClientId' is used by default. |
| `clientId` | `string \| undefined` | Optional | Looks up the cross regional associations by the client’s ID. |
| `email` | `string \| undefined` | Optional | Looks up the cross regional associations by the client’s email address. |
| `firstName` | `string \| undefined` | Optional | First name (used for email queries) |
| `lastName` | `string \| undefined` | Optional | Last name (used for email queries) |
| `v2` | `boolean \| undefined` | Optional | Use newer method |
| `excludeInactiveSites` | `boolean \| undefined` | Optional | Used to exclude inactive and deleted sites from the results.<br>When this flag is set to `true`, client profiles associated with inactive and deleted sites are not getting returned.<br>When this flag is set to `false`,client profiles associated with inactive and deleted sites are getting returned.<br>Default: **true** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "UniqueClientId": 160,
  "ClientId": "ClientId8",
  "Email": "Email0",
  "FirstName": "FirstName0",
  "LastName": "LastName0"
}
```

