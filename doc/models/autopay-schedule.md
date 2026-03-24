
# Autopay Schedule

## Structure

`AutopaySchedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `frequencyType` | `string \| undefined` | Optional | Defines how often clients are charged. Possible values are:<br><br>* SetNumberOfAutopays<br>* MonthToMonth |
| `frequencyValue` | `number \| undefined` | Optional | The interval of AutoPay frequency, combined with `FrequencyTimeUnit`. This value is null if `FrequencyType` is `MonthToMonth`. |
| `frequencyTimeUnit` | `string \| undefined` | Optional | Defines the time unit that sets how often to run the AutoPay, combined with `FrequencyValue`. This value is null if `FrequencyType` is `MonthToMonth`. Possible values are:<br><br>* Weekly<br>* Monthly<br>* Yearly |

## Example (as JSON)

```json
{
  "FrequencyType": "FrequencyType2",
  "FrequencyValue": 132,
  "FrequencyTimeUnit": "FrequencyTimeUnit8"
}
```

