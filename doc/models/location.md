
# Location

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `additionalImageURLs` | `string[] \| undefined` | Optional | A list of URLs of any images associated with this location. |
| `address` | `string \| undefined` | Optional | The first line of the location’s street address. |
| `address2` | `string \| undefined` | Optional | A second address line for the location’s street address, if needed. |
| `amenities` | [`Amenity[] \| undefined`](../../doc/models/amenity.md) | Optional | A list of strings representing amenities available at the location. |
| `businessDescription` | `string \| undefined` | Optional | The business description for the location, as configured by the business owner. |
| `city` | `string \| undefined` | Optional | The location’s city. |
| `description` | `string \| undefined` | Optional | A description of the location. |
| `hasClasses` | `boolean \| undefined` | Optional | When `true`, indicates that classes are held at this location.<br /><br>When `false`, Indicates that classes are not held at this location. |
| `id` | `number \| undefined` | Optional | The ID assigned to this location. |
| `latitude` | `number \| undefined` | Optional | The location’s latitude. |
| `longitude` | `number \| undefined` | Optional | The location’s longitude. |
| `name` | `string \| undefined` | Optional | The name of this location. |
| `phone` | `string \| undefined` | Optional | The location’s phone number. |
| `phoneExtension` | `string \| undefined` | Optional | The location’s phone extension. |
| `postalCode` | `string \| undefined` | Optional | The location’s postal code. |
| `siteID` | `number \| undefined` | Optional | The ID number assigned to this location. |
| `stateProvCode` | `string \| undefined` | Optional | The location’s state or province code. |
| `tax1` | `number \| undefined` | Optional | A decimal representation of the location’s first tax rate. Tax properties are provided to apply all taxes to the purchase price that the purchase is subject to. Use as many tax properties as needed to represent all the taxes that apply in the location. Enter a decimal number that represents the appropriate tax rate. For example, for an 8% sales tax, enter 0.08. |
| `tax2` | `number \| undefined` | Optional | A decimal representation of the location’s second tax rate. See the example in the description of Tax1. |
| `tax3` | `number \| undefined` | Optional | A decimal representation of the location’s third tax rate. See the example in the description of Tax1. |
| `tax4` | `number \| undefined` | Optional | A decimal representation of the location’s fourth tax rate. See the example in the description of Tax1. |
| `tax5` | `number \| undefined` | Optional | A decimal representation of the location’s fifth tax rate. See the example in the description of Tax1. |
| `totalNumberOfRatings` | `number \| undefined` | Optional | The number of reviews that clients have left for this location. |
| `averageRating` | `number \| undefined` | Optional | The average rating for the location, out of five stars. |
| `totalNumberOfDeals` | `bigint \| undefined` | Optional | The number of distinct introductory pricing options available for purchase at this location. |

## Example (as JSON)

```json
{
  "AdditionalImageURLs": [
    "AdditionalImageURLs4"
  ],
  "Address": "Address2",
  "Address2": "Address24",
  "Amenities": [
    {
      "Id": 214,
      "Name": "Name8"
    },
    {
      "Id": 214,
      "Name": "Name8"
    },
    {
      "Id": 214,
      "Name": "Name8"
    }
  ],
  "BusinessDescription": "BusinessDescription8"
}
```

