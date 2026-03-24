
# Get Waitlist Entries Request

## Structure

`GetWaitlistEntriesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classIds` | `number[] \| undefined` | Optional | The requested class IDs. If a class ID is present, the request automatically disregards any class schedule IDs in the request. <br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all ClassIds** |
| `classScheduleIds` | `number[] \| undefined` | Optional | The requested class schedule IDs. If a class ID is present, the request automatically disregards any class schedule IDs in the request.<br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all ClassScheduleIds** |
| `clientIds` | `string[] \| undefined` | Optional | The requested client IDs.<br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all ClientIds** |
| `hidePastEntries` | `boolean \| undefined` | Optional | When `true`, indicates that past waiting list entries are hidden from clients.<br /><br>When `false`, indicates that past entries are not hidden from clients.<br /><br>Default: **false** |
| `waitlistEntryIds` | `number[] \| undefined` | Optional | The requested waiting list entry IDs.<br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all WaitlistEntryIds** |
| `limit` | `number \| undefined` | Optional | Number of results to include, defaults to 100 |
| `offset` | `number \| undefined` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClassIds": [
    83,
    84
  ],
  "ClassScheduleIds": [
    92,
    93
  ],
  "ClientIds": [
    "ClientIds7",
    "ClientIds8",
    "ClientIds9"
  ],
  "HidePastEntries": false,
  "WaitlistEntryIds": [
    65,
    66
  ]
}
```

