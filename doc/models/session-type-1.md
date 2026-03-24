
# Session Type 1

## Structure

`SessionType1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type1Enum \| undefined`](../../doc/models/type-1-enum.md) | Optional | - |
| `defaultTimeLength` | `number \| undefined` | Optional | - |
| `staffTimeLength` | `number \| undefined` | Optional | - |
| `programId` | `number \| undefined` | Optional | - |
| `numDeducted` | `number \| undefined` | Optional | - |
| `id` | `number \| undefined` | Optional | - |
| `name` | `string \| undefined` | Optional | - |
| `active` | `boolean \| undefined` | Optional | - |
| `capacity` | `number \| undefined` | Optional | - |
| `resourceRequired` | `boolean \| undefined` | Optional | - |
| `category` | [`ServiceTag \| undefined`](../../doc/models/service-tag.md) | Optional | ServiceTag refers to Category and Subcategory fields for classes and appointments |
| `subcategory` | [`ServiceTag \| undefined`](../../doc/models/service-tag.md) | Optional | ServiceTag refers to Category and Subcategory fields for classes and appointments |
| `onlineDescription` | `string \| undefined` | Optional | - |
| `availableForAddOn` | `boolean \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "Type": "Arrival",
  "DefaultTimeLength": 152,
  "StaffTimeLength": 130,
  "ProgramId": 134,
  "NumDeducted": 246
}
```

