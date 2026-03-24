
# Appointment Add On

## Structure

`AppointmentAddOn`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The ID of this add-on. |
| `name` | `string \| undefined` | Optional | The name of this add-on. |
| `numDeducted` | `number \| undefined` | Optional | The number of sessions that this add-on deducts from the pricing option used to pay for this add-on. |
| `categoryId` | `number \| undefined` | Optional | This ID of this add-on’s category. |
| `category` | `string \| undefined` | Optional | The name of this add-on’s category. |

## Example (as JSON)

```json
{
  "Id": 18,
  "Name": "Name0",
  "NumDeducted": 98,
  "CategoryId": 68,
  "Category": "Category8"
}
```

