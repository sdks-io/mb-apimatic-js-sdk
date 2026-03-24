
# Gift Card

## Structure

`GiftCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The gift card's `ProductID`. |
| `locationIds` | `number[] \| undefined` | Optional | The IDs of the locations where the gift card is sold. |
| `description` | `string \| undefined` | Optional | A description of the gift card. |
| `editableByConsumer` | `boolean \| undefined` | Optional | When `true`, indicates that the gift card can be edited by the client. |
| `cardValue` | `number \| undefined` | Optional | The value of the gift card. |
| `salePrice` | `number \| undefined` | Optional | The sale price of the gift card, if applicable. |
| `soldOnline` | `boolean \| undefined` | Optional | When `true`, indicates that the gift card is sold online. |
| `membershipRestrictionIds` | `number[] \| undefined` | Optional | A list of IDs for membership restrictions, if this card is restricted to members with certain types of memberships. |
| `giftCardTerms` | `string \| undefined` | Optional | The terms of the gift card. |
| `contactInfo` | `string \| undefined` | Optional | Contact information for the gift card. |
| `displayLogo` | `boolean \| undefined` | Optional | When `true`, indicates that the logo should be displayed on the gift card. |
| `layouts` | [`GiftCardLayout[] \| undefined`](../../doc/models/gift-card-layout.md) | Optional | A list of layouts available for the gift card. |

## Example (as JSON)

```json
{
  "Id": 166,
  "LocationIds": [
    204,
    205
  ],
  "Description": "Description6",
  "EditableByConsumer": false,
  "CardValue": 106.8
}
```

