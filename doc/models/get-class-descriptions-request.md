
# Get Class Descriptions Request

## Structure

`GetClassDescriptionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classDescriptionId` | `number \| undefined` | Optional | The ID of the requested client. |
| `programIds` | `number[] \| undefined` | Optional | A list of requested program IDs. |
| `startClassDateTime` | `string \| undefined` | Optional | Filters the results to class descriptions for scheduled classes that happen on or after the given date and time. |
| `endClassDateTime` | `string \| undefined` | Optional | Filters the results to class descriptions for scheduled classes that happen before the given date and time. |
| `staffId` | `bigint \| undefined` | Optional | Filters results to class descriptions for scheduled classes taught by the given staff member. |
| `locationId` | `number \| undefined` | Optional | Filters results to classes descriptions for schedule classes as the given location. |
| `includeInactive` | `boolean \| undefined` | Optional | Includes inactive class descriptions, defaulting to true. When set to false, it filters out inactive class descriptions. |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClassDescriptionId": 242,
  "ProgramIds": [
    186,
    187,
    188
  ],
  "StartClassDateTime": "2016-03-13T12:52:32.123Z",
  "EndClassDateTime": "2016-03-13T12:52:32.123Z",
  "StaffId": 136
}
```

