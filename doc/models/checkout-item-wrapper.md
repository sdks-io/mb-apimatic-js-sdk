
# Checkout Item Wrapper

## Structure

`CheckoutItemWrapper`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `item` | [`CheckoutItem \| undefined`](../../doc/models/checkout-item.md) | Optional | - |
| `salesNotes` | `string \| undefined` | Optional | Sales Notes for the product |
| `discountAmount` | `number \| undefined` | Optional | The amount the item is discounted. This parameter is ignored for packages. |
| `appointmentBookingRequests` | [`CheckoutAppointmentBookingRequest[] \| undefined`](../../doc/models/checkout-appointment-booking-request.md) | Optional | A list of appointments to be booked then paid for by this item. This parameter applies only to pricing option items. |
| `enrollmentIds` | `number[] \| undefined` | Optional | A list of enrollment IDs that this item is to pay for. This parameter applies only to pricing option items. |
| `classIds` | `number[] \| undefined` | Optional | A list of class IDs that this item is to pay for. This parameter applies only to pricing option items. |
| `courseIds` | `bigint[] \| undefined` | Optional | A list of course IDs that this item is to pay for. This parameter applies only to pricing option items. |
| `visitIds` | `bigint[] \| undefined` | Optional | A list of visit IDs that this item is to pay for. This parameter applies only to pricing option items. |
| `appointmentIds` | `bigint[] \| undefined` | Optional | A list of appointment IDs that this item is to reconcile. |
| `id` | `number \| undefined` | Optional | The item’s unique ID within the cart. |
| `quantity` | `number \| undefined` | Optional | The number of this item to be purchased. |

## Example (as JSON)

```json
{
  "Item": {
    "Type": "Type2",
    "Metadata": {
      "key0": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  },
  "SalesNotes": "SalesNotes8",
  "DiscountAmount": 177.3,
  "AppointmentBookingRequests": [
    {
      "StaffId": 16,
      "LocationId": 66,
      "SessionTypeId": 166,
      "Resources": [
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        }
      ],
      "StartDateTime": "2016-03-13T12:52:32.123Z"
    },
    {
      "StaffId": 16,
      "LocationId": 66,
      "SessionTypeId": 166,
      "Resources": [
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        }
      ],
      "StartDateTime": "2016-03-13T12:52:32.123Z"
    },
    {
      "StaffId": 16,
      "LocationId": 66,
      "SessionTypeId": 166,
      "Resources": [
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        }
      ],
      "StartDateTime": "2016-03-13T12:52:32.123Z"
    }
  ],
  "EnrollmentIds": [
    19
  ]
}
```

