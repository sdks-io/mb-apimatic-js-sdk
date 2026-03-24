
# Product

Represents a product.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `productId` | `number \| undefined` | Optional | The unique ID associated with product. |
| `id` | `string \| undefined` | Optional | The barcode number of the product. This is the `PurchasedItems[].BarcodeId` returned from GET Sales. |
| `categoryId` | `number \| undefined` | Optional | The revenue category ID of the product. Use this ID when calling the GET Categories endpoint. |
| `subCategoryId` | `number \| undefined` | Optional | The SubCategory ID of the product. Use this ID when calling the GET Categories endpoint. |
| `secondaryCategoryId` | `number \| undefined` | Optional | The SecondaryCategory ID of the product. Use this ID when calling the GET Categories endpoint. |
| `price` | `number \| undefined` | Optional | The price of the product. |
| `taxIncluded` | `number \| undefined` | Optional | If tax inclusive-pricing is enabled, this field shows how much tax was added to the price. To fetch this value `LocationId` must be passed as a query parameter. |
| `taxRate` | `number \| undefined` | Optional | The tax rate that was applied to this purchase. To fetch this value `LocationId` must be passed as a query parameter. |
| `groupId` | `number \| undefined` | Optional | The unique ID of the product group. |
| `name` | `string \| undefined` | Optional | The name of the product. |
| `onlinePrice` | `number \| undefined` | Optional | The online price of the product. |
| `shortDescription` | `string \| undefined` | Optional | A short text description of the product. |
| `longDescription` | `string \| undefined` | Optional | A long, more detailed text description of the product. |
| `typeGroup` | `number \| undefined` | Optional | The Type group of the product. |
| `supplierId` | `number \| undefined` | Optional | The unique ID of the supplier of product. |
| `supplierName` | `string \| undefined` | Optional | The Supplier Name of the product. |
| `imageURL` | `string \| undefined` | Optional | The URL of the image associated with this product. |
| `color` | [`Color \| undefined`](../../doc/models/color.md) | Optional | A color used by products. |
| `size` | [`Size \| undefined`](../../doc/models/size.md) | Optional | - |
| `manufacturerId` | `string \| undefined` | Optional | The ID number attributed to the product by the manufacturer. |

## Example (as JSON)

```json
{
  "ProductId": 172,
  "Id": "Id0",
  "CategoryId": 128,
  "SubCategoryId": 164,
  "SecondaryCategoryId": 118
}
```

