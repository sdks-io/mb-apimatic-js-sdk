
# Cart Item

## Structure

`CartItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `item` | `unknown \| undefined` | Optional | - |
| `salesNotes` | `string \| undefined` | Optional | Sales Notes for the Product Purcahsed |
| `discountAmount` | `number \| undefined` | Optional | The amount of the discount applied to the item. |
| `visitIds` | `bigint[] \| undefined` | Optional | The IDs of the booked classes, enrollments, or courses that were reconciled by this cart item. This list is only returned if a valid visit ID was passed in the request’s `VisitIds` list. |
| `appointmentIds` | `bigint[] \| undefined` | Optional | Gets or sets the item. |
| `appointments` | [`Appointment[] \| undefined`](../../doc/models/appointment.md) | Optional | The IDs of the appointments that were reconciled by this cart item. This list is only returned if a valid appointment ID was passed in the request’s `AppointmentIds` list. |
| `id` | `number \| undefined` | Optional | The item’s ID in the current cart. |
| `quantity` | `number \| undefined` | Optional | The quantity of the item being purchased. |

## Example (as JSON)

```json
{
  "Item": {
    "key1": "val1",
    "key2": "val2"
  },
  "SalesNotes": "SalesNotes0",
  "DiscountAmount": 228.72,
  "VisitIds": [
    128
  ],
  "AppointmentIds": [
    170,
    169,
    168
  ]
}
```

