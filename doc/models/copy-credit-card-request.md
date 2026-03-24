
# Copy Credit Card Request

crosssite/copycreditcard

## Structure

`CopyCreditCardRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sourceSiteId` | `number \| undefined` | Optional | The siteId of the source clientId. |
| `sourceClientId` | `string \| undefined` | Optional | The clientId at the source siteId. |
| `sourceUniqueClientId` | `bigint \| undefined` | Optional | The unique clidnetId at the source siteId. |
| `targetSiteId` | `number \| undefined` | Optional | The siteId of the target clientId. |
| `targetClientId` | `string \| undefined` | Optional | The clientId at the target siteId. |
| `targetUniqueClientId` | `bigint \| undefined` | Optional | The unique clidnetId at the target siteId. |

## Example (as JSON)

```json
{
  "SourceSiteId": 96,
  "SourceClientId": "SourceClientId8",
  "SourceUniqueClientId": 172,
  "TargetSiteId": 228,
  "TargetClientId": "TargetClientId2"
}
```

