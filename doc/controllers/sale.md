# Sale

```ts
const saleController = new SaleController(client);
```

## Class Name

`SaleController`

## Methods

* [Get Accepted Card Types](../../doc/controllers/sale.md#get-accepted-card-types)
* [Get Alternative Payment Methods](../../doc/controllers/sale.md#get-alternative-payment-methods)
* [Get Contracts](../../doc/controllers/sale.md#get-contracts)
* [Get Custom Payment Methods](../../doc/controllers/sale.md#get-custom-payment-methods)
* [Get Gift Card Balance](../../doc/controllers/sale.md#get-gift-card-balance)
* [Get Gift Cards](../../doc/controllers/sale.md#get-gift-cards)
* [Get Packages](../../doc/controllers/sale.md#get-packages)
* [Get Products](../../doc/controllers/sale.md#get-products)
* [Update Products](../../doc/controllers/sale.md#update-products)
* [Get Products Inventory](../../doc/controllers/sale.md#get-products-inventory)
* [Get Purchase Contract Status](../../doc/controllers/sale.md#get-purchase-contract-status)
* [Get Sales](../../doc/controllers/sale.md#get-sales)
* [Get Services](../../doc/controllers/sale.md#get-services)
* [Update Services](../../doc/controllers/sale.md#update-services)
* [Get Transactions](../../doc/controllers/sale.md#get-transactions)
* [Checkout Shopping Cart](../../doc/controllers/sale.md#checkout-shopping-cart)
* [Complete Checkout Shopping Cart Using Alternative Payments](../../doc/controllers/sale.md#complete-checkout-shopping-cart-using-alternative-payments)
* [Initiate Checkout Shopping Cart Using Alternative Payments](../../doc/controllers/sale.md#initiate-checkout-shopping-cart-using-alternative-payments)
* [Initiate Purchase Contract Using Alternative Payments](../../doc/controllers/sale.md#initiate-purchase-contract-using-alternative-payments)
* [Purchase Account Credit](../../doc/controllers/sale.md#purchase-account-credit)
* [Purchase Contract](../../doc/controllers/sale.md#purchase-contract)
* [Purchase Gift Card](../../doc/controllers/sale.md#purchase-gift-card)
* [Return Sale](../../doc/controllers/sale.md#return-sale)
* [Update Product Price](../../doc/controllers/sale.md#update-product-price)
* [Update Sale Date](../../doc/controllers/sale.md#update-sale-date)


# Get Accepted Card Types

Gets a list of card types that the site accepts. You can also use `GET Sites` to return the Site object, which contains individual accepted card types for requested sites.

This endpoint has no query parameters.The response returns a list of strings. Possible values are:

* Visa
* MasterCard
* Discover
* AMEX

```ts
async getAcceptedCardTypes(
  version: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<string[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `string[]`.

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.getAcceptedCardTypes(
    version,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Alternative Payment Methods

Get alternative and local payment methods that are allowed for a site.
These payment methods can later be used in `Initiate Checkout Shopping Cart Using Alternative Payments`
and `Initiate Purchase Contract Using Alternative Payments` to make the payment.

The currently supported alternative payments are:

- iDEAL
- Apple Pay

**Notes:**

- This endpoint is only available for Studios on MBPS (Mindbody Payments) with Stripe payment processor.
- This endpoint only supports the online store location (LocationId = 98). If LocationId is not provided, it will default to 98.

```ts
async getAlternativePaymentMethods(
  version: string,
  siteId: string,
  authorization?: string,
  requestClientId?: string,
  requestLocationId?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetAlternativePaymentMethodsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientId` | `string \| undefined` | Query, Optional | The client ID |
| `requestLocationId` | `number \| undefined` | Query, Optional | The location ID<br>Default: **null** (Online store location) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetAlternativePaymentMethodsResponse`](../../doc/models/get-alternative-payment-methods-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientId = 'request.clientId2';

const requestLocationId = 90;

try {
  const response = await saleController.getAlternativePaymentMethods(
    version,
    siteId,
    authorization,
    requestClientId,
    requestLocationId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Contracts

Returns the contracts and autopay options that are available on a location-by-location basis. Depending on the configurations established by the site, this endpoint returns options that can be used to sign up clients for recurring payments for services offered by the business.

```ts
async getContracts(
  version: string,
  requestLocationId: number,
  siteId: string,
  authorization?: string,
  requestContractIds?: number[],
  requestLimit?: number,
  requestOffset?: number,
  requestPromoCode?: string,
  requestSoldOnline?: boolean,
  requestUniqueClientId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetContractsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestLocationId` | `number` | Query, Required | The ID of the location that has the requested contracts and AutoPay options. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestContractIds` | `number[] \| undefined` | Query, Optional | When included, the response only contains details about the specified contract IDs. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestPromoCode` | `string \| undefined` | Query, Optional | PromoCode to apply |
| `requestSoldOnline` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains details about contracts and AutoPay options that can be sold online.<br>When `false`, all contracts are returned.<br>Default: **false** |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The ID of the client. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetContractsResponse`](../../doc/models/get-contracts-response.md).

## Example Usage

```ts
const version = '6';

const requestLocationId = 90;

const siteId = '-99';

const authorization = 'authorization6';

const requestContractIds: number[] = [
  39,
  40
];

const requestLimit = 62;

const requestOffset = 100;

const requestPromoCode = 'request.promoCode0';

const requestSoldOnline = false;

const requestUniqueClientId = BigInt(226);

try {
  const response = await saleController.getContracts(
    version,
    requestLocationId,
    siteId,
    authorization,
    requestContractIds,
    requestLimit,
    requestOffset,
    requestPromoCode,
    requestSoldOnline,
    requestUniqueClientId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Custom Payment Methods

Get payment methods that can be used to pay for sales at a site.

```ts
async getCustomPaymentMethods(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetCustomPaymentMethodsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetCustomPaymentMethodsResponse`](../../doc/models/get-custom-payment-methods-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await saleController.getCustomPaymentMethods(
    version,
    siteId,
    authorization,
    requestLimit,
    requestOffset
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Gift Card Balance

Returns a gift card’s remaining balance.

```ts
async getGiftCardBalance(
  version: string,
  siteId: string,
  authorization?: string,
  barcodeId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetGiftCardBalanceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `barcodeId` | `string \| undefined` | Query, Optional | The barcode ID of the gift card for which you want the balance. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetGiftCardBalanceResponse`](../../doc/models/get-gift-card-balance-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const barcodeId = 'barcodeId6';

try {
  const response = await saleController.getGiftCardBalance(
    version,
    siteId,
    authorization,
    barcodeId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Gift Cards

Returns information about gift cards that can be purchased.

```ts
async getGiftCards(
  version: string,
  siteId: string,
  authorization?: string,
  requestIds?: number[],
  requestIncludeCustomLayouts?: boolean,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestSoldOnline?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetGiftCardResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestIds` | `number[] \| undefined` | Query, Optional | Filters the results to the requested gift card IDs.<br /><br>Default: **all** gift cards. |
| `requestIncludeCustomLayouts` | `boolean \| undefined` | Query, Optional | When `true`, includes custom gift card layouts.<br /><br>When `false`, includes only system layouts.<br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | When included, returns gift cards that are sold at the provided location ID. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSoldOnline` | `boolean \| undefined` | Query, Optional | When `true`, only returns gift cards that are sold online.<br /><br>Default: **false** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetGiftCardResponse`](../../doc/models/get-gift-card-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestIds: number[] = [
  1,
  2
];

const requestIncludeCustomLayouts = false;

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestSoldOnline = false;

try {
  const response = await saleController.getGiftCards(
    version,
    siteId,
    authorization,
    requestIds,
    requestIncludeCustomLayouts,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestSoldOnline
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Packages

A package is typically used to combine multiple services and/or products into a single offering. Staff members can check out multiple appointments while selling the package, and can discount the items included. For example, a spa might bundle a massage, a pedicure, a manicure, a facial, and a few selected beauty products into a package.

```ts
async getPackages(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestPackageIds?: number[],
  requestSellOnline?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPackagesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | The location ID to use to determine the tax for the products that this request returns.<br /><br>Default: **online store** |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestPackageIds` | `number[] \| undefined` | Query, Optional | A list of the packages IDs to filter by. |
| `requestSellOnline` | `boolean \| undefined` | Query, Optional | When `true`, only returns products that can be sold online.<br /><br>When `false`, all products are returned.<br /><br>Default: **false** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPackagesResponse`](../../doc/models/get-packages-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestPackageIds: number[] = [
  158,
  159
];

const requestSellOnline = false;

try {
  const response = await saleController.getPackages(
    version,
    siteId,
    authorization,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestPackageIds,
    requestSellOnline
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Products

Get retail products available for purchase at a site.

```ts
async getProducts(
  version: string,
  siteId: string,
  authorization?: string,
  requestCategoryIds?: number[],
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestProductIds?: string[],
  requestSearchText?: string,
  requestSecondaryCategoryIds?: number[],
  requestSellOnline?: boolean,
  requestSubCategoryIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetProductsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestCategoryIds` | `number[] \| undefined` | Query, Optional | A list of revenue category IDs to filter by. Use this ID when calling the GET Categories endpoint. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | The location ID to use to determine the tax for the products that this request returns.<br /><br>Default: **online store** |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProductIds` | `string[] \| undefined` | Query, Optional | The barcode number of the product to be filter by. |
| `requestSearchText` | `string \| undefined` | Query, Optional | A search filter, used for searching by term. |
| `requestSecondaryCategoryIds` | `number[] \| undefined` | Query, Optional | A list of secondary categories to filter by. Use this ID when calling the GET Categories endpoint. |
| `requestSellOnline` | `boolean \| undefined` | Query, Optional | When `true`, only products that can be sold online are returned.<br /><br>When `false`, all products are returned.<br /><br>Default: **false** |
| `requestSubCategoryIds` | `number[] \| undefined` | Query, Optional | A list of subcategory IDs to filter by. Use this ID when calling the GET Categories endpoint. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetProductsResponse`](../../doc/models/get-products-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestCategoryIds: number[] = [
  140,
  141
];

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestProductIds: string[] = [
  'request.productIds3',
  'request.productIds4'
];

const requestSearchText = 'request.searchText0';

const requestSecondaryCategoryIds: number[] = [
  11,
  12,
  13
];

const requestSellOnline = false;

const requestSubCategoryIds: number[] = [
  173,
  174,
  175
];

try {
  const response = await saleController.getProducts(
    version,
    siteId,
    authorization,
    requestCategoryIds,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestProductIds,
    requestSearchText,
    requestSecondaryCategoryIds,
    requestSellOnline,
    requestSubCategoryIds
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Update Products

Update retail products available for purchase at a site.

```ts
async updateProducts(
  version: string,
  siteId: string,
  updateProductsRequests: UpdateProductRequest[],
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetProductsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `updateProductsRequests` | [`UpdateProductRequest[]`](../../doc/models/update-product-request.md) | Body, Required | - |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetProductsResponse`](../../doc/models/get-products-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const updateProductsRequests: UpdateProductRequest[] = [
  {
    barcodeId: 'BarcodeId2',
    price: 47.22,
    onlinePrice: 81.74,
  },
  {
    barcodeId: 'BarcodeId2',
    price: 47.22,
    onlinePrice: 81.74,
  }
];

const authorization = 'authorization6';

try {
  const response = await saleController.updateProducts(
    version,
    siteId,
    updateProductsRequests,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Products Inventory

Get retail products inventory data available at a site.

```ts
async getProductsInventory(
  version: string,
  siteId: string,
  authorization?: string,
  requestBarcodeIds?: string[],
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestProductIds?: string[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetProductsInventoryResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestBarcodeIds` | `string[] \| undefined` | Query, Optional | When included, the response only contains details about the specified Barcode Ids. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | When included, the response only contains details about the specified location Ids. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProductIds` | `string[] \| undefined` | Query, Optional | When included, the response only contains details about the specified product Ids. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetProductsInventoryResponse`](../../doc/models/get-products-inventory-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestBarcodeIds: string[] = [
  'request.barcodeIds6'
];

const requestLimit = 62;

const requestLocationIds: number[] = [
  192
];

const requestOffset = 100;

const requestProductIds: string[] = [
  'request.productIds3',
  'request.productIds4'
];

try {
  const response = await saleController.getProductsInventory(
    version,
    siteId,
    authorization,
    requestBarcodeIds,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestProductIds
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Purchase Contract Status

Fetches the status of an initiate purchase contract given accessToken.
This endpoint complements the `Initiate Purchase Contract Using Alternative Payments` endpoint. `Initiate Purchase Contract Using Alternative Payments` endpoint will capture the intent to purchase a contract, and return a redirect URL for the end user to make the payment. Once the payment concludes, the end user will be redirected back to the PaymentAuthenticationCallbackUrl, which was provided while invoking the `Initiate Purchase Contract Using Alternative Payments` endpoint. You can then invoke this endpoint to obtain the `PurchaseContractResponse`.

**For a comprehensive guide, follow this tutorial:** [Purchase a Contract](https://developers.mindbodyonline.com/ui/documentation/public-api#/http/tutorials/purchase-a-contract)

The currently supported alternative payments are:

- iDEAL
- Apple Pay

```ts
async getPurchaseContractStatus(
  version: string,
  accessToken: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PurchaseContractResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `accessToken` | `string` | Query, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PurchaseContractResponse`](../../doc/models/purchase-contract-response.md).

## Example Usage

```ts
const version = '6';

const accessToken = 'accessToken2';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.getPurchaseContractStatus(
    version,
    accessToken,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Sales

Get sales completed at a site.

```ts
async getSales(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndSaleDateTime?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestPaymentMethodId?: number,
  requestSaleId?: bigint,
  requestStartSaleDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetSalesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndSaleDateTime` | `string \| undefined` | Query, Optional | Filters results to sales that happened before this date and time. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestPaymentMethodId` | `number \| undefined` | Query, Optional | Filters results to sales paid for by the given payment method ID which indicates payment method(s) (i.e. cash, VISA, AMEX, Check, etc.). |
| `requestSaleId` | `bigint \| undefined` | Query, Optional | The sale ID associated with the particular item. It Filters results to the requested sale ID. |
| `requestStartSaleDateTime` | `string \| undefined` | Query, Optional | Filters results to sales that happened after this date and time. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetSalesResponse`](../../doc/models/get-sales-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndSaleDateTime = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestPaymentMethodId = 140;

const requestSaleId = BigInt(32);

const requestStartSaleDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await saleController.getSales(
    version,
    siteId,
    authorization,
    requestEndSaleDateTime,
    requestLimit,
    requestOffset,
    requestPaymentMethodId,
    requestSaleId,
    requestStartSaleDateTime
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Services

Get pricing options available for purchase at a site

```ts
async getServices(
  version: string,
  siteId: string,
  authorization?: string,
  requestClassId?: number,
  requestClassScheduleId?: number,
  requestHideRelatedPrograms?: boolean,
  requestIncludeDiscontinued?: boolean,
  requestIncludeSaleInContractOnly?: boolean,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestProgramIds?: number[],
  requestSellOnline?: boolean,
  requestServiceIds?: string[],
  requestSessionTypeIds?: number[],
  requestStaffId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetServicesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClassId` | `number \| undefined` | Query, Optional | Filters to the pricing options for the specified class ID. |
| `requestClassScheduleId` | `number \| undefined` | Query, Optional | Filters to the pricing options for the specified class schedule ID. |
| `requestHideRelatedPrograms` | `boolean \| undefined` | Query, Optional | When `true`, indicates that pricing options of related programs are omitted from the response.<br /><br>Default: **false** |
| `requestIncludeDiscontinued` | `boolean \| undefined` | Query, Optional | When `true`, indicates that the filtered pricing option list includes discontinued pricing options.<br /><br>Default: **false** |
| `requestIncludeSaleInContractOnly` | `boolean \| undefined` | Query, Optional | When `true`, indicates that the filtered pricing option list includes sale in contract only pricing options.<br /><br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | When specified, for each returned pricing option, `TaxRate` and `TaxIncluded` are calculated according to the specified location. Note that this does not filter results to only services provided at the given location, and for locations where Value-Added Tax (VAT) rules apply, the `TaxRate` is set to zero. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | Filters to pricing options with the specified program IDs. |
| `requestSellOnline` | `boolean \| undefined` | Query, Optional | When `true`, filters the pricing options to display only those available for online purchase.<br>This parameter is only applicable in Business Mode (when a staff authentication header is included) and ignored in Consumer Mode (when no authentication header is passed).<br><br />Default: `false` (for staff users)<br><br />Business Mode: This parameter controls the filtering behavior. Staff users can set this to `true`<br>to show only pricing options that can be sold online, or `false` to show all available pricing options.<br><br />Consumer Mode: This value is automatically set to `true` and cannot be overridden,<br>ensuring consumers only see pricing options available for online purchase. |
| `requestServiceIds` | `string[] \| undefined` | Query, Optional | Filters to the pricing options with the specified IDs. In this context, service and pricing option are used interchangeably. These are the `PurchasedItems[].Id` returned from GET Sales. |
| `requestSessionTypeIds` | `number[] \| undefined` | Query, Optional | Filters to the pricing options with the specified session types IDs. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | Sets `Price` and `OnlinePrice` to the particular pricing of a specific staff member, if allowed by the business. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetServicesResponse`](../../doc/models/get-services-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClassId = 206;

const requestClassScheduleId = 226;

const requestHideRelatedPrograms = false;

const requestIncludeDiscontinued = false;

const requestIncludeSaleInContractOnly = false;

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestProgramIds: number[] = [
  91,
  92,
  93
];

const requestSellOnline = false;

const requestServiceIds: string[] = [
  'request.serviceIds6',
  'request.serviceIds7',
  'request.serviceIds8'
];

const requestSessionTypeIds: number[] = [
  228,
  229
];

const requestStaffId = BigInt(180);

try {
  const response = await saleController.getServices(
    version,
    siteId,
    authorization,
    requestClassId,
    requestClassScheduleId,
    requestHideRelatedPrograms,
    requestIncludeDiscontinued,
    requestIncludeSaleInContractOnly,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestProgramIds,
    requestSellOnline,
    requestServiceIds,
    requestSessionTypeIds,
    requestStaffId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Update Services

Update unit price and online price of provided services.

```ts
async updateServices(
  version: string,
  siteId: string,
  updateServicesRequest: UpdateServiceRequest[],
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateServiceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `updateServicesRequest` | [`UpdateServiceRequest[]`](../../doc/models/update-service-request.md) | Body, Required | - |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateServiceResponse`](../../doc/models/update-service-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const updateServicesRequest: UpdateServiceRequest[] = [
  {
    barcodeId: 'BarcodeId8',
    price: 176.98,
    onlinePrice: 211.5,
  }
];

const authorization = 'authorization6';

try {
  const response = await saleController.updateServices(
    version,
    siteId,
    updateServicesRequest,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Transactions

This endpoint returns a list of transaction details of processed sales.

```ts
async getTransactions(
  version: string,
  siteId: string,
  authorization?: string,
  requestClientId?: bigint,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestSaleId?: bigint,
  requestStatus?: string,
  requestTransactionEndDateTime?: string,
  requestTransactionId?: number,
  requestTransactionStartDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetTransactionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientId` | `bigint \| undefined` | Query, Optional | Filters results to the requested client ID. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | Filters the transaction results with the ID number associated with the location of the sale. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSaleId` | `bigint \| undefined` | Query, Optional | Filters the transaction results with the ID number associated with the sale. |
| `requestStatus` | `string \| undefined` | Query, Optional | Filters the transaction results by the estimated transaction status. |
| `requestTransactionEndDateTime` | `string \| undefined` | Query, Optional | Filters the transaction results that happpened before this date and time.<br>Default: **today’s date** |
| `requestTransactionId` | `number \| undefined` | Query, Optional | Filters the transaction results with the ID number generated when the sale is processed. |
| `requestTransactionStartDateTime` | `string \| undefined` | Query, Optional | Filters the transaction results that happpened after this date and time.<br>Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetTransactionsResponse`](../../doc/models/get-transactions-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientId = BigInt(222);

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestSaleId = BigInt(32);

const requestStatus = 'request.status2';

const requestTransactionEndDateTime = '2016-03-13T12:52:32.123Z';

const requestTransactionId = 200;

const requestTransactionStartDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await saleController.getTransactions(
    version,
    siteId,
    authorization,
    requestClientId,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestSaleId,
    requestStatus,
    requestTransactionEndDateTime,
    requestTransactionId,
    requestTransactionStartDateTime
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Checkout Shopping Cart

This endpoint provides a wide range of functionality. For example, you can use it when a client purchases new pricing options, retail products, packages, and tips. You can also combine purchasing a new pricing option and many other functions, such as booking a client into a class, booking a new appointment for a client, enrolling a client into an enrollment or course, or reconciling an unpaid, already booked appointment or class. Use this call when a client purchases:

* a pricing option, after calling `GET Services` and choosing a specific pricing option’s ID
* a retail product, after calling `GET Products` and choosing a specific retail product’s ID
* a package, after calling `GET Packages` and choosing a specific package’s ID
* a tip to give to a staff member, after calling `GET Staff` and choosing a specific staff member ID, and the amount that the client wants to tip
  The documentation provides explanations of the request body and response, as well as the cart item metadata, payment item metadata, and purchased cart items.
  This endpoint had been updated to support Strong Customer Authentication (SCA).
  **Note :**
  Protect yourself from processor fees and credit card fraud.Remember to always protect your web forms that leverage POST CheckoutShoppingCart, POST PurchaseContract or POST PurchaseGiftCard with a CAPTCHA!

```ts
async checkoutShoppingCart(
  version: string,
  request: CheckoutShoppingCartRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CheckoutShoppingCartResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`CheckoutShoppingCartRequest`](../../doc/models/checkout-shopping-cart-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CheckoutShoppingCartResponse`](../../doc/models/checkout-shopping-cart-response.md).

## Example Usage

```ts
const version = '6';

const request: CheckoutShoppingCartRequest = {
  items: [
    {
      item: {
        type: 'Type2',
        metadata: {
          'key0': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      salesNotes: 'SalesNotes6',
      discountAmount: 41.36,
      appointmentBookingRequests: [
        {
          staffId: BigInt(16),
          locationId: 66,
          sessionTypeId: 166,
          resources: [
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            }
          ],
          startDateTime: '2016-03-13T12:52:32.123Z',
        }
      ],
      enrollmentIds: [
        249,
        250
      ],
    },
    {
      item: {
        type: 'Type2',
        metadata: {
          'key0': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      salesNotes: 'SalesNotes6',
      discountAmount: 41.36,
      appointmentBookingRequests: [
        {
          staffId: BigInt(16),
          locationId: 66,
          sessionTypeId: 166,
          resources: [
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            }
          ],
          startDateTime: '2016-03-13T12:52:32.123Z',
        }
      ],
      enrollmentIds: [
        249,
        250
      ],
    },
    {
      item: {
        type: 'Type2',
        metadata: {
          'key0': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      salesNotes: 'SalesNotes6',
      discountAmount: 41.36,
      appointmentBookingRequests: [
        {
          staffId: BigInt(16),
          locationId: 66,
          sessionTypeId: 166,
          resources: [
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            }
          ],
          startDateTime: '2016-03-13T12:52:32.123Z',
        }
      ],
      enrollmentIds: [
        249,
        250
      ],
    }
  ],
  payments: [
    {
      type: 'Type8',
      metadata: {
        'key0': { 'key1': 'val1', 'key2': 'val2' },
        'key1': { 'key1': 'val1', 'key2': 'val2' }
      },
    },
    {
      type: 'Type8',
      metadata: {
        'key0': { 'key1': 'val1', 'key2': 'val2' },
        'key1': { 'key1': 'val1', 'key2': 'val2' }
      },
    },
    {
      type: 'Type8',
      metadata: {
        'key0': { 'key1': 'val1', 'key2': 'val2' },
        'key1': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  cartId: 'CartId0',
  clientId: 'ClientId0',
  uniqueClientId: BigInt(154),
  payerClientId: 'PayerClientId2',
  uniquePayerClientId: BigInt(42),
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.checkoutShoppingCart(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Complete Checkout Shopping Cart Using Alternative Payments

This endpoint complements the InitiateCheckoutShoppintCart endpoint. Please visit its documentation to understand further.

The currently supported alternative payments are:

- iDEAL
- Apple Pay

**How to use :**
InitiateCheckoutShoppingCart and CompleteCheckoutShoppingCart endpoints work together. InitiateCheckoutShoppingCart endpoint will capture the intent to perform a checkout, and return a redirect URL for the end user to make the payment. Once the payment concludes, the end user will be redirected back to the PaymentAuthenticationCallbackUrl, which was provided while invoking the InitiateCheckoutShoppingCart endpoint. You can then invoke the CompleteCheckoutShoppingCart endpoint to complete the remaining checkout activities and obtain the CheckoutShoppingCartResponse.

**For a comprehensive guide, follow this tutorial:** [Checkout Shopping Cart Using Alternative Payments](https://developers.mindbodyonline.com/ui/documentation/public-api#/http/tutorials/checkout-shopping-cart-using-alternative-payments)

**Notes:**

- This endpoint is only available for Studios on MBPS (Mindbody Payments) with Stripe payment processor.
- Protect yourself from processor fees. Remember to always protect your web forms that leverage POST InitiateCheckoutShoppingCart or POST CompleteCheckoutShoppingCart with a CAPTCHA!

```ts
async completeCheckoutShoppingCartUsingAlternativePayments(
  version: string,
  request: CompleteCheckoutShoppingCartUsingAlternativePaymentsRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CheckoutShoppingCartResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`CompleteCheckoutShoppingCartUsingAlternativePaymentsRequest`](../../doc/models/complete-checkout-shopping-cart-using-alternative-payments-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CheckoutShoppingCartResponse`](../../doc/models/checkout-shopping-cart-response.md).

## Example Usage

```ts
const version = '6';

const request: CompleteCheckoutShoppingCartUsingAlternativePaymentsRequest = {
  accessToken: 'AccessToken6',
  clientId: 'ClientId0',
  test: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.completeCheckoutShoppingCartUsingAlternativePayments(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Initiate Checkout Shopping Cart Using Alternative Payments

This endpoint provides a wide range of functionality. For example, you can use it when a client purchases new pricing options, retail products, packages, and tips. You can also combine purchasing a new pricing option and many other functions, such as booking a client into a class, booking a new appointment for a client, enrolling a client into an enrollment or course, or reconciling an unpaid, already booked appointment or class. Use this call when a client purchases:

* a pricing option, after calling `GET Services` and choosing a specific pricing option’s ID
* a retail product, after calling `GET Products` and choosing a specific retail product’s ID
* a package, after calling `GET Packages` and choosing a specific package’s ID
* a tip to give to a staff member, after calling `GET Staff` and choosing a specific staff member ID, and the amount that the client wants to tip
  The documentation provides explanations of the request body and response, as well as the cart item metadata, payment item metadata, and purchased cart items.

The currently supported alternative payments are:

- iDEAL
- Apple Pay

**How to use :**
InitiateCheckoutShoppingCart and CompleteCheckoutShoppingCart endpoints work together. InitiateCheckoutShoppingCart endpoint will capture the intent to perform a checkout, and return a redirect URL for the end user to make the payment. Once the payment concludes, the end user will be redirected back to the PaymentAuthenticationCallbackUrl, which was provided while invoking the InitiateCheckoutShoppingCart endpoint. You can then invoke the CompleteCheckoutShoppingCart endpoint to complete the remaining checkout activities and obtain the CheckoutShoppingCartResponse.

**For a comprehensive guide, follow this tutorial:** [Checkout Shopping Cart Using Alternative Payments](https://developers.mindbodyonline.com/ui/documentation/public-api#/http/tutorials/checkout-shopping-cart-using-alternative-payments)

**Notes:**

- This endpoint is only available for Studios on MBPS (Mindbody Payments) with Stripe payment processor.
- This endpoint only supports the online store location (LocationId = 98). If LocationId is not provided, it will default to 98.
- Product purchases are currently not supported on the online store location.
- This endpoint only supports those payment methods as obtained from the GetAlternativePaymentMethods endpoint.
- Protect yourself from processor fees. Remember to always protect your web forms that leverage POST InitiateCheckoutShoppingCart or POST CompleteCheckoutShoppingCart with a CAPTCHA!

```ts
async initiateCheckoutShoppingCartUsingAlternativePayments(
  version: string,
  request: InitiateCheckoutShoppingCartUsingAlternativePaymentsRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`InitiateCheckoutShoppingCartUsingAlternativePaymentsRequest`](../../doc/models/initiate-checkout-shopping-cart-using-alternative-payments-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: InitiateCheckoutShoppingCartUsingAlternativePaymentsRequest = {
  clientId: 'ClientId0',
  items: [
    {
      item: {
        type: 'Type2',
        metadata: {
          'key0': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      salesNotes: 'SalesNotes6',
      discountAmount: 41.36,
      appointmentBookingRequests: [
        {
          staffId: BigInt(16),
          locationId: 66,
          sessionTypeId: 166,
          resources: [
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            }
          ],
          startDateTime: '2016-03-13T12:52:32.123Z',
        }
      ],
      enrollmentIds: [
        249,
        250
      ],
    },
    {
      item: {
        type: 'Type2',
        metadata: {
          'key0': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      salesNotes: 'SalesNotes6',
      discountAmount: 41.36,
      appointmentBookingRequests: [
        {
          staffId: BigInt(16),
          locationId: 66,
          sessionTypeId: 166,
          resources: [
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            }
          ],
          startDateTime: '2016-03-13T12:52:32.123Z',
        }
      ],
      enrollmentIds: [
        249,
        250
      ],
    },
    {
      item: {
        type: 'Type2',
        metadata: {
          'key0': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      salesNotes: 'SalesNotes6',
      discountAmount: 41.36,
      appointmentBookingRequests: [
        {
          staffId: BigInt(16),
          locationId: 66,
          sessionTypeId: 166,
          resources: [
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            },
            {
              id: 216,
              name: 'Name6',
            }
          ],
          startDateTime: '2016-03-13T12:52:32.123Z',
        }
      ],
      enrollmentIds: [
        249,
        250
      ],
    }
  ],
  payments: [
    {
      paymentMethodId: 20,
      amount: 24.8,
    },
    {
      paymentMethodId: 20,
      amount: 24.8,
    },
    {
      paymentMethodId: 20,
      amount: 24.8,
    }
  ],
  paymentAuthenticationCallbackUrl: 'PaymentAuthenticationCallbackUrl8',
  cartId: 'CartId0',
  payerClientId: 'PayerClientId2',
  test: false,
  inStore: false,
  calculateTax: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.initiateCheckoutShoppingCartUsingAlternativePayments(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Initiate Purchase Contract Using Alternative Payments

Allows a client to sign up for a contract or autopay using the information returned from the `GET Contracts` endpoint. The client can pay with allowed alternative and local payment methods returned from `Get Alternative Payment Method`. The client must exist at the site specified before this call is made.

The currently supported alternative payments are:

- iDEAL
- Apple Pay

**For a comprehensive guide, follow this tutorial:** [Purchase a Contract](https://developers.mindbodyonline.com/ui/documentation/public-api#/http/tutorials/purchase-a-contract)

**Notes:**

- This endpoint is only available for Studios on MBPS (Mindbody Payments) with Stripe payment processor.
- This endpoint only supports the online store location (LocationId = 98). If LocationId is not provided, it will default to 98.
- This endpoint only supports those payment methods as obtained from the GetAlternativePaymentMethods endpoint.
- Protect yourself from processor fees and credit card fraud. Remember to always protect your web forms that leverage POST CheckoutShoppingCart, POST PurchaseContract or POST PurchaseGiftCard with a CAPTCHA!

```ts
async initiatePurchaseContractUsingAlternativePayments(
  version: string,
  request: InitiatePurchaseContractRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`InitiatePurchaseContractRequest`](../../doc/models/initiate-purchase-contract-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: InitiatePurchaseContractRequest = {
  clientId: 'ClientId0',
  contractId: 168,
  paymentMethodId: 192,
  test: false,
  locationId: 238,
  promotionCode: 'PromotionCode2',
  promotionCodes: [
    'PromotionCodes5'
  ],
  sendNotifications: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.initiatePurchaseContractUsingAlternativePayments(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Purchase Account Credit

Allows a client to purchase account credit from a business.

```ts
async purchaseAccountCredit(
  version: string,
  request: PurchaseAccountCreditRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PurchaseAccountCreditResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`PurchaseAccountCreditRequest`](../../doc/models/purchase-account-credit-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PurchaseAccountCreditResponse`](../../doc/models/purchase-account-credit-response.md).

## Example Usage

```ts
const version = '6';

const request: PurchaseAccountCreditRequest = {
  clientId: 'ClientId0',
  test: false,
  locationId: 238,
  sendEmailReceipt: false,
  salesRepId: BigInt(232),
  consumerPresent: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.purchaseAccountCredit(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Purchase Contract

Allows a client to sign up for a contract or autopay using the information returned from the `GET Contracts` endpoint. The client can pay with a new credit card or with a stored credit card. The client must exist at the site specified before this call is made.

This endpoint allows a developer to specify whether a client pays now or pays on the `StartDate`. If you are building a client-facing experience, you should talk with the business owner to understand the owner’s policies before you give clients a choice of the two payment types.
This endpoint also allows a developer to specify a `ProrateDate`. If the date is passed, the Totals returned will always include the pro-rate amount for instant payment, like:

- `FirstPaymentOccurs` = `Instant` =&gt; returns instant payment total for the contract + pro-rate amount.
- `FirstPaymentOccurs` = `StartDate` =&gt; returns pro-rate amount + contract amount requiring instant payment. The rest of the contract will be due on `StartDate`.
- Pro-rate amount payment on `StartDate` is not supported by this endpoint.
  This endpoint has been updated to support Strong Customer Authentication (SCA).

**Note:**
Protect yourself from processor fees and credit card fraud. Remember to always protect your web forms that leverage POST CheckoutShoppingCart, POST PurchaseContract or POST PurchaseGiftCard with a CAPTCHA!

```ts
async purchaseContract(
  version: string,
  request: PurchaseContractRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PurchaseContractResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`PurchaseContractRequest`](../../doc/models/purchase-contract-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PurchaseContractResponse`](../../doc/models/purchase-contract-response.md).

## Example Usage

```ts
const version = '6';

const request: PurchaseContractRequest = {
  contractId: 168,
  test: false,
  locationId: 238,
  clientId: 'ClientId0',
  uniqueClientId: BigInt(154),
  startDate: '2016-03-13T12:52:32.123Z',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.purchaseContract(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Purchase Gift Card

Allows a client to purchase a gift card from a business in a variety of designs. The card can be emailed to the recipient on a specific day, and a card title and a personal message can be added.
**Note**
Protect yourself from processor fees and credit card fraud.Remember to always protect your web forms that leverage POST CheckoutShoppingCart, POST PurchaseContract or POST PurchaseGiftCard with a CAPTCHA!

```ts
async purchaseGiftCard(
  version: string,
  request: PurchaseGiftCardRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PurchaseGiftCardResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`PurchaseGiftCardRequest`](../../doc/models/purchase-gift-card-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PurchaseGiftCardResponse`](../../doc/models/purchase-gift-card-response.md).

## Example Usage

```ts
const version = '6';

const request: PurchaseGiftCardRequest = {
  locationId: 238,
  purchaserClientId: 'PurchaserClientId6',
  giftCardId: 222,
  test: false,
  layoutId: 220,
  sendEmailReceipt: false,
  recipientEmail: 'RecipientEmail2',
  recipientName: 'RecipientName2',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.purchaseGiftCard(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Return Sale

Return a comped sale for a specified sale ID in business mode. The sale is returnable only if it is a sale of a service, product or gift card and it has not been used. Currently, only the comp payment method is supported.

```ts
async returnSale(
  version: string,
  returnSaleRequest: ReturnSaleRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ReturnSaleResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `returnSaleRequest` | [`ReturnSaleRequest`](../../doc/models/return-sale-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ReturnSaleResponse`](../../doc/models/return-sale-response.md).

## Example Usage

```ts
const version = '6';

const returnSaleRequest: ReturnSaleRequest = {
  saleId: BigInt(6),
  returnReason: 'ReturnReason8',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.returnSale(
    version,
    returnSaleRequest,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Update Product Price

This endpoint updates the retail price and an online price for a product. Passing at least one of them is mandatory.

```ts
async updateProductPrice(
  version: string,
  request: UpdateProductPriceRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateProductPriceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateProductPriceRequest`](../../doc/models/update-product-price-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateProductPriceResponse`](../../doc/models/update-product-price-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateProductPriceRequest = {
  barcodeId: 'BarcodeId6',
  price: 195.96,
  onlinePrice: 230.48,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.updateProductPrice(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Update Sale Date

This endpoint updates the SaleDate and returns the details of the sale.

```ts
async updateSaleDate(
  version: string,
  request: UpdateSaleDateRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateSaleDateResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateSaleDateRequest`](../../doc/models/update-sale-date-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateSaleDateResponse`](../../doc/models/update-sale-date-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateSaleDateRequest = {
  saleID: BigInt(232),
  saleDate: '2016-03-13T12:52:32.123Z',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await saleController.updateSaleDate(
    version,
    request,
    siteId,
    authorization
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

