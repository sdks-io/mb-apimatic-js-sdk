
# Program

## Structure

`Program`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The service category’s ID. |
| `name` | `string \| undefined` | Optional | The name of this service category. |
| `scheduleType` | [`ScheduleTypeEnum \| undefined`](../../doc/models/schedule-type-enum.md) | Optional | The service category’s schedule type. Possible values are:<br><br>* All<br>* Class<br>* Enrollment<br>* Appointment<br>* Resource<br>* Arrival |
| `cancelOffset` | `number \| undefined` | Optional | The offset to use for the service category. |
| `contentFormats` | `string[] \| undefined` | Optional | The content delivery platform(s) used by the service category. Possible values are:<br><br>* InPerson<br>* Livestream:Mindbody<br>* Livestream:Other |
| `pricingRelationships` | [`PricingRelationships \| undefined`](../../doc/models/pricing-relationships.md) | Optional | - |

## Example (as JSON)

```json
{
  "Id": 104,
  "Name": "Name0",
  "ScheduleType": "Arrival",
  "CancelOffset": 94,
  "ContentFormats": [
    "ContentFormats1",
    "ContentFormats2"
  ]
}
```

