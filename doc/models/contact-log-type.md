
# Contact Log Type

A contact log type.

## Structure

`ContactLogType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The Id of the contactlog Type. |
| `name` | `string \| undefined` | Optional | The name of the contactlog Type. |
| `subTypes` | [`ContactLogSubType[] \| undefined`](../../doc/models/contact-log-sub-type.md) | Optional | Contains the SubType objects, each of which describes the subtypes for a contactlog Type. |

## Example (as JSON)

```json
{
  "Id": 80,
  "Name": "Name6",
  "SubTypes": [
    {
      "Id": 102,
      "Name": "Name6"
    },
    {
      "Id": 102,
      "Name": "Name6"
    },
    {
      "Id": 102,
      "Name": "Name6"
    }
  ]
}
```

