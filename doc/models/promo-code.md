
# Promo Code

## Structure

`PromoCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `promotionID` | `number \| undefined` | Optional | ID of the promo code |
| `name` | `string \| undefined` | Optional | Name of the promo code |
| `code` | `string \| undefined` | Optional | The code of the promocode. |
| `active` | `boolean \| undefined` | Optional | Indicates that promocode is active. |
| `discount` | [`Discount \| undefined`](../../doc/models/discount.md) | Optional | Discount for a promo code |
| `activationDate` | `string \| undefined` | Optional | The promocode activation date. |
| `expirationDate` | `string \| undefined` | Optional | The promocode expiration date. |
| `maxUses` | `number \| undefined` | Optional | The maximun number of uses. |
| `numberOfAutopays` | `number \| undefined` | Optional | Number of Autopays |
| `daysAfterCloseDate` | `number \| undefined` | Optional | The number of days a client has to use a promocode after they are no longer a prospect. |
| `allowOnline` | `boolean \| undefined` | Optional | Indicates if promocode to be redeemed online in consumer mode. |
| `lastModifiedDateTime` | `string \| undefined` | Optional | Promo code last modified date and time |
| `daysValid` | [`DaysValidEnum[] \| undefined`](../../doc/models/days-valid-enum.md) | Optional | What days the promo code can be used |
| `applicableItems` | [`ApplicableItem[] \| undefined`](../../doc/models/applicable-item.md) | Optional | Contains information about a promocode applicable items. |

## Example (as JSON)

```json
{
  "PromotionID": 0,
  "Name": "Name4",
  "Code": "Code4",
  "Active": false,
  "Discount": {
    "Type": "Type6",
    "Amount": 80.68
  }
}
```

