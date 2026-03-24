
# Pagination Response

Contains information about the pagination to use.

## Structure

`PaginationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestedLimit` | `number \| undefined` | Optional | Limit from pagination request |
| `requestedOffset` | `number \| undefined` | Optional | Offset from pagination request |
| `pageSize` | `number \| undefined` | Optional | Number of results returned in this response |
| `totalResults` | `number \| undefined` | Optional | Total number of results in dataset |

## Example (as JSON)

```json
{
  "RequestedLimit": 22,
  "RequestedOffset": 0,
  "PageSize": 172,
  "TotalResults": 112
}
```

