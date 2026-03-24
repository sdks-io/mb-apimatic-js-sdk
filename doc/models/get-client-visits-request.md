
# Get Client Visits Request

## Structure

`GetClientVisitsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string \| undefined` | Optional | The ID of the requested client. |
| `uniqueClientId` | `bigint \| undefined` | Optional | The unique ID of the requested client.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. |
| `clientAssociatedSitesOffset` | `number \| undefined` | Optional | The number of sites to skip when returning the site associated with a client. |
| `crossRegionalLookup` | `boolean \| undefined` | Optional | When `true`, indicates that past and scheduled client visits across all sites in the region are returned.<br /><br>When `false`, indicates that only visits at the current site are returned. |
| `endDate` | `string \| undefined` | Optional | The date past which class visits are not returned.<br>Default: **today's date** |
| `startDate` | `string \| undefined` | Optional | The date before which class visits are not returned.<br>Default: **the end date** |
| `unpaidsOnly` | `boolean \| undefined` | Optional | When `true`, indicates that only visits that have not been paid for are returned.<br /><br>When `false`, indicates that all visits are returned, regardless of whether they have been paid for.<br /><br>Default: **false** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId0",
  "UniqueClientId": 70,
  "ClientAssociatedSitesOffset": 92,
  "CrossRegionalLookup": false,
  "EndDate": "2016-03-13T12:52:32.123Z"
}
```

