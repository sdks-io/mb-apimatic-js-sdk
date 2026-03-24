
# Prospect Stage

## Structure

`ProspectStage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `active` | `boolean \| undefined` | Optional | When `true`, indicates that the client is a prospect at the business and has not yet purchased any of the business pricing options.<br>When `false`, indicates that the client has already purchased at least one pricing option from the business. |
| `description` | `string \| undefined` | Optional | A description of the prospect stage. |
| `id` | `number \| undefined` | Optional | The ID of the prospect stage assigned to the client. |

## Example (as JSON)

```json
{
  "Active": false,
  "Description": "Description0",
  "Id": 164
}
```

