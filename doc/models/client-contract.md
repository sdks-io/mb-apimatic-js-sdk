
# Client Contract

A client contract.

## Structure

`ClientContract`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agreementDate` | `string \| undefined` | Optional | The date on which the contract was signed. |
| `autopayStatus` | [`AutopayStatusEnum \| undefined`](../../doc/models/autopay-status-enum.md) | Optional | The status of the client’s autopay. |
| `autoRenewing` | `boolean \| undefined` | Optional | Determines if the contract is auto-renewing. |
| `firstAutoPay` | `number \| undefined` | Optional | The amount of the first autopay transaction. |
| `lastAutoPay` | `number \| undefined` | Optional | The amount of the last autopay transaction. |
| `normalAutoPay` | `number \| undefined` | Optional | The amount of the normal recurring autopay transaction. |
| `isMonthToMonth` | `boolean \| undefined` | Optional | Indicates if the contract renews on a month-to-month basis. |
| `autoRenewClientContractID` | `number \| undefined` | Optional | The ID of the contract that this one auto-renews from. |
| `contractText` | `string \| undefined` | Optional | The full text of the contract. |
| `contractAutoRenewed` | `boolean \| undefined` | Optional | Indicates whether the contract was auto-renewed from a previous one. |
| `contractName` | `string \| undefined` | Optional | The name of the contract. |
| `endDate` | `string \| undefined` | Optional | The date that the contract expires. |
| `id` | `number \| undefined` | Optional | The unique ID of the sale of the contract. Each time a contract is sold, this ID increases sequentially. |
| `originationLocationId` | `number \| undefined` | Optional | The ID of the location where the contract was issued. |
| `startDate` | `string \| undefined` | Optional | The date that the contract became active. |
| `siteId` | `number \| undefined` | Optional | The ID of the site where the contract was issued. |
| `upcomingAutopayEvents` | [`UpcomingAutopayEvent[] \| undefined`](../../doc/models/upcoming-autopay-event.md) | Optional | Contains details of the autopay events. |
| `contractID` | `number \| undefined` | Optional | The ID of the contract. |
| `terminationDate` | `string \| undefined` | Optional | The date that the contract was terminated. |
| `minimumCommitmentValue` | `number \| undefined` | Optional | Minimum commitment value. |
| `minimumCommitmentUnit` | [`MinimumCommitmentUnitEnum \| undefined`](../../doc/models/minimum-commitment-unit-enum.md) | Optional | Minimum commitment unit type. |
| `minimumCommitmentEndDate` | `string \| undefined` | Optional | The earliest date a contract termination can take effect if a minimum commitment applies.<br>This represents the last day the client is obligated to remain on the contract.<br>Returned even if the commitment has already been fulfilled. |

## Example (as JSON)

```json
{
  "AgreementDate": "2016-03-13T12:52:32.123Z",
  "AutopayStatus": "Suspended",
  "AutoRenewing": false,
  "FirstAutoPay": 152.34,
  "LastAutoPay": 0.68
}
```

