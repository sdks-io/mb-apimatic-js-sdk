
# Scheduled Service Earnings Event

## Structure

`ScheduledServiceEarningsEvent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `staffId` | `bigint \| undefined` | Optional | The ID of the staff member who taught the class. |
| `scheduledServiceId` | `bigint \| undefined` | Optional | The class' ID. |
| `scheduledServiceType` | [`ScheduledServiceTypeEnum \| undefined`](../../doc/models/scheduled-service-type-enum.md) | Optional | The type of the scheduled service; i.e, a class, appointment, or enrollment. |
| `earnings` | `number \| undefined` | Optional | The total monetary amount the staff is to be paid for this class. |
| `dateTime` | `string \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "StaffId": 110,
  "ScheduledServiceId": 194,
  "ScheduledServiceType": "Enrollment",
  "Earnings": 215.14,
  "DateTime": "2016-03-13T12:52:32.123Z"
}
```

