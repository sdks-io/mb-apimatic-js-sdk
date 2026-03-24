
# Staff Session Type

## Structure

`StaffSessionType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `staffId` | `bigint \| undefined` | Optional | The staff member Id |
| `type` | [`Type2Enum \| undefined`](../../doc/models/type-2-enum.md) | Optional | Contains the class description session type. |
| `id` | `number \| undefined` | Optional | This session type’s unique Id. |
| `name` | `string \| undefined` | Optional | The name of this session type. |
| `numDeducted` | `number \| undefined` | Optional | The number of sessions that this session type deducts from the pricing option used to pay for this type of session. |
| `programId` | `number \| undefined` | Optional | This session type’s service category Id. |
| `category` | `string \| undefined` | Optional | This session type’s category. |
| `categoryId` | `number \| undefined` | Optional | This session type’s category Id. |
| `subcategory` | `string \| undefined` | Optional | This session type’s subcategory. |
| `subcategoryId` | `number \| undefined` | Optional | This session type’s subcategory Id. |
| `timeLength` | `number \| undefined` | Optional | - |
| `prepTime` | `number \| undefined` | Optional | Prep time in minutes |
| `finishTime` | `number \| undefined` | Optional | Finish time in minutes |
| `payRateType` | `string \| undefined` | Optional | The pay rate type |
| `payRateAmount` | `number \| undefined` | Optional | The pay rate amount |

## Example (as JSON)

```json
{
  "StaffId": 216,
  "Type": "All",
  "Id": 206,
  "Name": "Name4",
  "NumDeducted": 166
}
```

