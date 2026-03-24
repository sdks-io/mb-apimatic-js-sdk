
# Add Promo Code Request

## Structure

`AddPromoCodeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Required | The code of the promocode. |
| `name` | `string` | Required | The name of the promocode. |
| `active` | `boolean \| undefined` | Optional | Indicates that promocode is active. Default: **true** |
| `discount` | [`Discount \| undefined`](../../doc/models/discount.md) | Optional | Discount for a promo code |
| `activationDate` | `string \| undefined` | Optional | The date of the promocode activation. Default: **today’s date** |
| `expirationDate` | `string \| undefined` | Optional | The date of the promocode expiration. Default: **a months from today’s date** |
| `maxUses` | `number \| undefined` | Optional | The maximun number of uses. A use is considered a single sale. |
| `daysAfterCloseDate` | `number \| undefined` | Optional | The number of days a client has to use a promocode after they are no longer a prospect. |
| `allowOnline` | `boolean \| undefined` | Optional | Indicates if promocode can be redeemed online in consumer mode. Default: **false** |
| `daysValid` | `string[] \| undefined` | Optional | Indicates what days of the week promocode is valid. Defaults to 7 days of the week. Possible values are:<br><br>* Monday<br>* Tuesday<br>* Wednesday<br>* Thursday<br>* Friday<br>* Saturday<br>* Sunday |
| `applicableItems` | [`ApplicableItem[] \| undefined`](../../doc/models/applicable-item.md) | Optional | Contains information about a promocode applicable items.<br>See ApplicableItems for a details of the `ApplicableItems` object. |

## Example (as JSON)

```json
{
  "Code": "Code8",
  "Name": "Name8",
  "Active": false,
  "Discount": {
    "Type": "Type6",
    "Amount": 80.68
  },
  "ActivationDate": "2016-03-13T12:52:32.123Z",
  "ExpirationDate": "2016-03-13T12:52:32.123Z",
  "MaxUses": 92
}
```

