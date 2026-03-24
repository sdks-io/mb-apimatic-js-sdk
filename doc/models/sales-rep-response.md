
# Sales Rep Response

This is the sales rep DTO

## Structure

`SalesRepResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | The unique Id of the sales rep |
| `firstName` | `string \| undefined` | Optional | The firstname of the sales rep |
| `lastName` | `string \| undefined` | Optional | The lastname of the sales rep |
| `salesRepNumbers` | `number[] \| undefined` | Optional | The sales rep Ids that are assigned to the rep |

## Example (as JSON)

```json
{
  "Id": 160,
  "FirstName": "FirstName8",
  "LastName": "LastName8",
  "SalesRepNumbers": [
    84,
    85
  ]
}
```

