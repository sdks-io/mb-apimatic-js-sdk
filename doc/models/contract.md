
# Contract

## Structure

`Contract`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The contract’s ID at the subscriber’s business. |
| `name` | `string \| undefined` | Optional | The name of the contract. |
| `description` | `string \| undefined` | Optional | A description of the contract. |
| `assignsMembershipId` | `number \| undefined` | Optional | The ID of the membership that was assigned to the client when the client signed up for a contract. |
| `assignsMembershipName` | `string \| undefined` | Optional | The name of the membership that was assigned to the client when the client signed up for this contract. |
| `soldOnline` | `boolean \| undefined` | Optional | When `true`, indicates that this membership is intended to be shown to clients in client experiences.<br /><br>When `false`, this contract should only be shown to staff members. |
| `contractItems` | [`ContractItem[] \| undefined`](../../doc/models/contract-item.md) | Optional | Contains information about the items in the contract. |
| `introOffer` | `string \| undefined` | Optional | Defines whether this contract is treated as an introductory offer. If this is an introductory offer, then clients are always charged a set number of times rather than month to month, using their AutoPays. Possible values are:<br><br>* None<br>* NewConsumer<br>* NewAndReturningConsumer |
| `autopaySchedule` | [`AutopaySchedule \| undefined`](../../doc/models/autopay-schedule.md) | Optional | - |
| `numberOfAutopays` | `number \| undefined` | Optional | The number of times that the AutoPay is to be run. This value is null if `FrequencyType` is `MonthToMonth`. |
| `autopayTriggerType` | `string \| undefined` | Optional | Defines whether the AutoPay, if applicable to this contract, runs on a set schedule or when the pricing option runs out or expires. Possible values are:<br><br>* OnSetSchedule<br>* PricingOptionRunsOutOrExpires |
| `actionUponCompletionOfAutopays` | `string \| undefined` | Optional | The renewal action to be taken when this AutoPay is completed. Possible values are:<br><br>* ContractExpires<br>* ContractAutomaticallyRenews |
| `clientsChargedOn` | `string \| undefined` | Optional | The value that indicates when clients are charged. Possible values are:<br><br>* OnSaleDate<br>* FirstOfTheMonth<br>* FifteenthOfTheMonth<br>* LastDayOfTheMonth<br>* FirstOrFifteenthOfTheMonth<br>* FirstOrSixteenthOfTheMonth<br>* FifteenthOrEndOfTheMonth<br>* SpecificDate |
| `clientsChargedOnSpecificDate` | `string \| undefined` | Optional | If `ClientsChargedOn` is defined as a specific date, this property holds the value of that date. Otherwise, this property is null. |
| `discountAmount` | `number \| undefined` | Optional | The calculated discount applied to the items in this contract. |
| `depositAmount` | `number \| undefined` | Optional | The amount of the deposit required for this contract. |
| `firstAutopayFree` | `boolean \| undefined` | Optional | When `true`, indicates that the first payment for the AutoPay is free. |
| `lastAutopayFree` | `boolean \| undefined` | Optional | When `true`, indicates that the last payment for the AutoPay is free. |
| `clientTerminateOnline` | `boolean \| undefined` | Optional | When `true`, indicates that the client can terminate this contract on the Internet. |
| `membershipTypeRestrictions` | [`MembershipTypeRestriction[] \| undefined`](../../doc/models/membership-type-restriction.md) | Optional | Contains information about the memberships that can purchase this contract. If null, then no membership restrictions exist, and anyone can purchase the contract. |
| `locationPurchaseRestrictionIds` | `number[] \| undefined` | Optional | The IDs of the locations where this contract may be sold. If there are no restrictions, this value is null. |
| `locationPurchaseRestrictionNames` | `string[] \| undefined` | Optional | Location names where the contract may be purchased. If this value is null, there are no restrictions. |
| `agreementTerms` | `string \| undefined` | Optional | Business-defined terms and conditions for the contract. |
| `requiresElectronicConfirmation` | `boolean \| undefined` | Optional | When `true`, clients who purchase the contract are prompted to agree to the terms of the contract the next time that they log in. |
| `autopayEnabled` | `boolean \| undefined` | Optional | When `true`, this contract establishes an AutoPay on the client’s account. |
| `firstPaymentAmountSubtotal` | `number \| undefined` | Optional | The subtotal of the amount that the client is to be charged when signing up for the contract. |
| `firstPaymentAmountTax` | `number \| undefined` | Optional | The amount of tax that the client is to be charged when signing up for the contract. |
| `firstPaymentAmountTotal` | `number \| undefined` | Optional | The total amount that the client is to be charged when signing up for the contract. |
| `recurringPaymentAmountSubtotal` | `number \| undefined` | Optional | The subtotal amount that the client is to be charged on an ongoing basis. |
| `recurringPaymentAmountTax` | `number \| undefined` | Optional | The amount of tax the client is to be charged on an ongoing basis. |
| `recurringPaymentAmountTotal` | `number \| undefined` | Optional | The total amount that the client is to be charged on an ongoing basis. |
| `totalContractAmountSubtotal` | `number \| undefined` | Optional | The subtotal amount that the client is to be charged over the lifespan of the contract. |
| `totalContractAmountTax` | `number \| undefined` | Optional | The total amount of tax the client is to be charged over the lifespan of the contract. |
| `totalContractAmountTotal` | `number \| undefined` | Optional | The total amount the client is to be charged over the lifespan of the contract. |
| `promoPaymentAmountSubtotal` | `number \| undefined` | Optional | Subtotal promotional period |
| `promoPaymentAmountTax` | `number \| undefined` | Optional | Taxes of promotional period |
| `promoPaymentAmountTotal` | `number \| undefined` | Optional | Total of promotional period |
| `numberOfPromoAutopays` | `number \| undefined` | Optional | Number of times that the AutoPay runs under the promotional period |

## Example (as JSON)

```json
{
  "Id": 170,
  "Name": "Name8",
  "Description": "Description2",
  "AssignsMembershipId": 46,
  "AssignsMembershipName": "AssignsMembershipName8"
}
```

