
# Client Reward Transaction

Contains information about the transaction details.

## Structure

`ClientRewardTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `actionDateTime` | `string \| undefined` | Optional | The date and time when the points were earned or redeemed in the site local time zone. |
| `action` | [`Action10Enum \| undefined`](../../doc/models/action-10-enum.md) | Optional | Indicates if rewards were earned or redeemed. |
| `source` | `string \| undefined` | Optional | The source of the reward transaction. |
| `sourceID` | `bigint \| undefined` | Optional | The unique identifier in the MINDBODY system for the **Source**. |
| `expirationDateTime` | `string \| undefined` | Optional | The date and time when earned points expire. This is calculated based on site and client rewards settings. This date will be in the site local time zone and may be **null**. |
| `points` | `bigint \| undefined` | Optional | The amount of points the client earned or redeemed. |

## Example (as JSON)

```json
{
  "ActionDateTime": "2016-03-13T12:52:32.123Z",
  "Action": "Removed",
  "Source": "Source8",
  "SourceID": 80,
  "ExpirationDateTime": "2016-03-13T12:52:32.123Z"
}
```

