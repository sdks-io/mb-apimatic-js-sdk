
# Client Service

A service that is on a client's account.

## Structure

`ClientService`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `activeDate` | `string \| undefined` | Optional | The date that this pricing option became active and could be used to pay for services. |
| `count` | `number \| undefined` | Optional | The number of service sessions this pricing option contained when first purchased. |
| `current` | `boolean \| undefined` | Optional | When `true`, there are service sessions remaining on the pricing option that can be used pay for the current session.<br /><br>When `false`, the client cannot use this pricing option to pay for other services. |
| `expirationDate` | `string \| undefined` | Optional | The date when the pricing option expires and can no longer be used to pay for services, even if unused service sessions remain on the option; expressed as UTC. |
| `id` | `bigint \| undefined` | Optional | The unique ID assigned to this pricing option, specific to when it was purchased by the client. |
| `productId` | `number \| undefined` | Optional | The unique ID of this pricing option, not specific to any client's purchase of it. |
| `name` | `string \| undefined` | Optional | The name of this pricing option. |
| `paymentDate` | `string \| undefined` | Optional | The date on which the client paid for this pricing option. |
| `program` | [`Program \| undefined`](../../doc/models/program.md) | Optional | - |
| `remaining` | `number \| undefined` | Optional | The number of service sessions remaining in the pricing option that can still be used. |
| `siteId` | `number \| undefined` | Optional | The ID of the subscriber site associated with this pricing option. |
| `action` | [`Action1Enum \| undefined`](../../doc/models/action-1-enum.md) | Optional | The action taken. |
| `clientID` | `string \| undefined` | Optional | The Client ID assigned to this pricing option, specific to when it was purchased by the client. |
| `returned` | `boolean \| undefined` | Optional | Identification for purchased service is returned or not. |

## Example (as JSON)

```json
{
  "ActiveDate": "2016-03-13T12:52:32.123Z",
  "Count": 70,
  "Current": false,
  "ExpirationDate": "2016-03-13T12:52:32.123Z",
  "Id": 6
}
```

