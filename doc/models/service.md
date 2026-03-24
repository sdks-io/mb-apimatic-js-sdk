
# Service

## Structure

`Service`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `price` | `number \| undefined` | Optional | The cost of the pricing option when sold at a physical location. |
| `onlinePrice` | `number \| undefined` | Optional | The cost of the pricing option when sold online. |
| `taxIncluded` | `number \| undefined` | Optional | The amount of tax included in the price, if inclusive pricing is enabled. |
| `programId` | `number \| undefined` | Optional | The ID of the program that this pricing option applies to. |
| `taxRate` | `number \| undefined` | Optional | The tax rate applied to the pricing option. This field is populated only when you include a `LocationID` in the request. |
| `productId` | `number \| undefined` | Optional | The unique ID of this pricing option. This is the `PurchasedItems[].Id` returned from GET Sales. |
| `id` | `string \| undefined` | Optional | The barcode ID of the pricing option. This is the `PurchasedItems[].BarcodeId` returned from GET Sales. |
| `name` | `string \| undefined` | Optional | The name of the pricing option. |
| `count` | `number \| undefined` | Optional | The initial count of usages available for the pricing option. |
| `sellOnline` | `boolean \| undefined` | Optional | When true, filters to the pricing options that can be sold online.<br>Default: *false* |
| `saleInContractOnly` | `boolean \| undefined` | Optional | When `true`, indicates that the pricing option is allowed to be purchased in a contract or package.<br>When `false`, indicates that the pricing option is not allowed to be purchased in a contract or package. |
| `type` | `string \| undefined` | Optional | The type of the pricing option, either Drop-in, Series, or Unlimited. |
| `expirationType` | `string \| undefined` | Optional | The date the pricing option begins its activation, either the date of sale or the date the client first used it for a visit. |
| `expirationUnit` | `string \| undefined` | Optional | The unit, either days or months, of `ExpirationLength`, indicating how long the pricing option is active for. |
| `expirationLength` | `number \| undefined` | Optional | The number of days or months that the pricing option is active for. |
| `revenueCategory` | `string \| undefined` | Optional | The revenue category of the pricing option. |
| `membershipId` | `number \| undefined` | Optional | The ID that this pricing option grants membership to. |
| `sellAtLocationIds` | `number[] \| undefined` | Optional | The location IDs where this pricing option is sold. |
| `useAtLocationIds` | `number[] \| undefined` | Optional | The location IDs where this pricing option may be used. |
| `priority` | `string \| undefined` | Optional | The priority of the pricing option, either High, Medium, or Low. |
| `isIntroOffer` | `boolean \| undefined` | Optional | Indicates if this pricing option is an introductory offer. |
| `introOfferType` | `string \| undefined` | Optional | When `IsIntroOffer` is true, this indicates if this introductory offer may be purchased by new clients or new and existing clients. |
| `isThirdPartyDiscountPricing` | `boolean \| undefined` | Optional | Indicates whether this pricing option is sold at discounted rates by third-party services, such as ClassPass. |
| `program` | `string \| undefined` | Optional | The name of the service category the pricing option belongs to. |
| `discontinued` | `boolean \| undefined` | Optional | If the pricing option has been marked discontinued. |
| `restrictToMembershipIds` | `number[] \| undefined` | Optional | Restricted to members of these membership ids. |
| `applyMemberDiscountsOfMembershipIds` | `number[] \| undefined` | Optional | Discounts applied of these membership ids. |

## Example (as JSON)

```json
{
  "Price": 104.72,
  "OnlinePrice": 139.24,
  "TaxIncluded": 212.26,
  "ProgramId": 22,
  "TaxRate": 72.76
}
```

