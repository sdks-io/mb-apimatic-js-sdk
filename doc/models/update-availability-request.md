
# Update Availability Request

This is the update avaialability request coming DTO

## Structure

`UpdateAvailabilityRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `availabilityIds` | `number[] \| undefined` | Optional | Unique IDs for the availabilities or unavailabilities. |
| `publicDisplay` | [`PublicDisplayEnum \| undefined`](../../doc/models/public-display-enum.md) | Optional | Choice that decides whether the availablity should be publicly visible, masked or hidden. |
| `daysOfWeek` | [`DaysOfWeekEnum[] \| undefined`](../../doc/models/days-of-week-enum.md) | Optional | The days of week to update the availabilities or unavailabilities.<br /><br>Default: **All** |
| `programIds` | `number[] \| undefined` | Optional | The program Id to be set for the availabilities.<br>Default: **All** |
| `startDateTime` | `string \| undefined` | Optional | The start date and time for the availabilities or unavailabilities. |
| `endDateTime` | `string \| undefined` | Optional | The end date and time for the availabilities or unavailabilities. |
| `locationId` | `number \| undefined` | Optional | The location Id to be updated for the provided availability Ids. |
| `unavailableDescription` | `string \| undefined` | Optional | The description for unavailability. |
| `test` | `boolean \| undefined` | Optional | When `true`, the request ensures that its parameters are valid without affecting real data.<br>When ``false`, the request performs as intended and may affect live client data.<br>Default: **false** |

## Example (as JSON)

```json
{
  "AvailabilityIds": [
    134
  ],
  "PublicDisplay": "Show",
  "DaysOfWeek": [
    "Tuesday"
  ],
  "ProgramIds": [
    98
  ],
  "StartDateTime": "2016-03-13T12:52:32.123Z"
}
```

