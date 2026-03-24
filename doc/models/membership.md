
# Membership

## Structure

`Membership`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `membershipId` | `number \| undefined` | Optional | The membership id. |
| `membershipName` | `string \| undefined` | Optional | The membership name. |
| `priority` | `number \| undefined` | Optional | The priority/sort order. |
| `memberRetailDiscount` | `number \| undefined` | Optional | The membership discount for retail as a percentage. |
| `memberServiceDiscount` | `number \| undefined` | Optional | The membership discount for services as a percentage. |
| `allowClientsToScheduleUnpaid` | `boolean \| undefined` | Optional | Allow clients in this membership to schedule unpaid. |
| `onlineBookingRestrictedToMembersOnly` | [`ProgramMembership[] \| undefined`](../../doc/models/program-membership.md) | Optional | List of programs that are restricted to clients in this membership only. |
| `dayOfMonthSchedulingOpensForNextMonth` | `number \| undefined` | Optional | Day of month scheduling opens for next month.  Unrestricted is a null value. |
| `restrictSelfSignInToMembersOnly` | `boolean \| undefined` | Optional | Restrict self sign in to members only. |
| `allowMembersToBookAppointmentsWithoutPaying` | `boolean \| undefined` | Optional | Allow members to book appointments without paying. |
| `allowMembersToPurchaseNonMembersServices` | `boolean \| undefined` | Optional | Allow members to purchase non-members services. |
| `allowMembersToPurchaseNonMembersProducts` | `boolean \| undefined` | Optional | Allow members to purchase non-members products. |
| `isActive` | `boolean \| undefined` | Optional | Indicates if the membership is active. |

## Example (as JSON)

```json
{
  "MembershipId": 228,
  "MembershipName": "MembershipName0",
  "Priority": 178,
  "MemberRetailDiscount": 155.74,
  "MemberServiceDiscount": 84.46
}
```

