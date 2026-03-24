
# Category

## Structure

`Category`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number \| undefined` | Optional | The category Id used for api calls. |
| `categoryName` | `string \| undefined` | Optional | Category Name |
| `description` | `string \| undefined` | Optional | Category Description |
| `service` | `boolean \| undefined` | Optional | Category service |
| `active` | `boolean \| undefined` | Optional | Check if Category is active. |
| `isPrimary` | `boolean \| undefined` | Optional | Check if Category is of primary type. |
| `isSecondary` | `boolean \| undefined` | Optional | Check if Category is of secondary type. |
| `createdDateTimeUTC` | `string \| undefined` | Optional | Category Created DateTime UTC |
| `modifiedDateTimeUTC` | `string \| undefined` | Optional | Category Modified DateTime UTC |
| `subCategories` | [`SubCategory[] \| undefined`](../../doc/models/sub-category.md) | Optional | Contains the SubCategory objects, each of which describes the subcategories for a category. |
| `totalCount` | `number \| undefined` | Optional | Get total number of rows |

## Example (as JSON)

```json
{
  "Id": 30,
  "CategoryName": "CategoryName0",
  "Description": "Description8",
  "Service": false,
  "Active": false
}
```

