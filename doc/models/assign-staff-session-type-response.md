
# Assign Staff Session Type Response

## Structure

`AssignStaffSessionTypeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `staffId` | `bigint \| undefined` | Optional | Staff member assigned to the session type |
| `sessionTypeId` | `number \| undefined` | Optional | The session type the staff member is assigned to |
| `payRateType` | `string \| undefined` | Optional | The pay rate type name<br>Can be: "Flat", "Percent", or "No Pay" |
| `payRateAmount` | `number \| undefined` | Optional | The pay rate amount. It is interpreted based on the value of PayRateTypeId |
| `timeLength` | `number \| undefined` | Optional | The staff specific amount of time that a session of this type typically lasts. |
| `prepTime` | `number \| undefined` | Optional | Prep time in minutes |
| `finishTime` | `number \| undefined` | Optional | Finish time in minutes |
| `active` | `boolean \| undefined` | Optional | Whether this association is active |

## Example (as JSON)

```json
{
  "StaffId": 148,
  "SessionTypeId": 42,
  "PayRateType": "PayRateType0",
  "PayRateAmount": 87.3,
  "TimeLength": 182
}
```

