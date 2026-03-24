
# Purchased Item

## Structure

`PurchasedItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `saleDetailId` | `number \| undefined` | Optional | The ID which gets assigned to the item when item is added to the cart. |
| `id` | `bigint \| undefined` | Optional | The ID of the purchased item. Use this ID when calling the GET Services or GET Products endpoint. |
| `isService` | `boolean \| undefined` | Optional | When `true`, indicates that the purchased item was a pricing option for a service. |
| `barcodeId` | `string \| undefined` | Optional | The barcode number of the purchased item. Use this ID when calling the GET Products endpoint. |
| `description` | `string \| undefined` | Optional | The description of the sale transaction/pricing option. |
| `contractId` | `number \| undefined` | Optional | The contract purchased by the client. Use this ID when calling the GET Contract endpoint. |
| `categoryId` | `number \| undefined` | Optional | The revenue category ID used for sale. Use this ID when calling the GET Categories endpoint. |
| `subCategoryId` | `number \| undefined` | Optional | The ID of revenue subcategory. |
| `unitPrice` | `number \| undefined` | Optional | er Unit Price of the item purchased. |
| `quantity` | `number \| undefined` | Optional | Quantity of the purchased item, applicable for products only. Note: Negative numbers indicate returned items. |
| `discountPercent` | `number \| undefined` | Optional | The percent discount that was applied to the items subtotal. |
| `discountAmount` | `number \| undefined` | Optional | The total discount amount that was applied to the items subtotal. |
| `tax1` | `number \| undefined` | Optional | A decimal representation of the first tax rate that was applied to the items subtotal. |
| `tax2` | `number \| undefined` | Optional | A decimal representation of the second tax rate that was applied to the items subtotal. |
| `tax3` | `number \| undefined` | Optional | A decimal representation of the third tax rate that was applied to the items subtotal. |
| `tax4` | `number \| undefined` | Optional | A decimal representation of the fourth tax rate that was applied to the items subtotal. |
| `tax5` | `number \| undefined` | Optional | A decimal representation of the fifth tax rate that was applied to the items subtotal. |
| `taxAmount` | `number \| undefined` | Optional | Total tax amount that is summation of tax1, tax2, tax3, tax4 and tax5. |
| `totalAmount` | `number \| undefined` | Optional | The items total, once discounts and/or tax was applied. |
| `notes` | `string \| undefined` | Optional | Note made by the customer while purchasing item. |
| `returned` | `boolean \| undefined` | Optional | When `true`, indicates that the purchased item is returned, `false` otherwise. |
| `paymentRefId` | `number \| undefined` | Optional | The payment reference ID generated during payment of sold item. |
| `expDate` | `string \| undefined` | Optional | The expiration date of the pricing option purchased. |
| `activeDate` | `string \| undefined` | Optional | The activation date of pricing option purchased. |
| `giftCardBarcodeId` | `string \| undefined` | Optional | Gift Card BarcodeId |

## Example (as JSON)

```json
{
  "SaleDetailId": 192,
  "Id": 70,
  "IsService": false,
  "BarcodeId": "BarcodeId0",
  "Description": "Description6"
}
```

