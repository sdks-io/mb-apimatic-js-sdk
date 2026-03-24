
# Contract Item

## Structure

`ContractItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | The ID of the item. |
| `name` | `string \| undefined` | Optional | The name of the item. |
| `description` | `string \| undefined` | Optional | A description of the item. |
| `type` | `string \| undefined` | Optional | The type of the item. |
| `price` | `number \| undefined` | Optional | The price of the item. |
| `quantity` | `number \| undefined` | Optional | The quantity of the item. |
| `oneTimeItem` | `boolean \| undefined` | Optional | When `true`, indicates that the item is charged only once.<br /><br>When `false`, indicates that the item is charged multiple times. |

## Example (as JSON)

```json
{
  "Id": "Id6",
  "Name": "Name0",
  "Description": "Description6",
  "Type": "Type0",
  "Price": 54.6
}
```

