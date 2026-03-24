# Pricing Option

```ts
const pricingOptionController = new PricingOptionController(client);
```

## Class Name

`PricingOptionController`


# Update Pricing Option

Update Pricing Option data such as name, details, price, discontinued using PricingOptionId(product id)

```ts
async updatePricingOption(
  version: string,
  request: UpdatePricingOptionRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdatePricingOptionRequest`](../../doc/models/update-pricing-option-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: UpdatePricingOptionRequest = {
  productId: 16.72,
  name: 'Name6',
  price: 195.96,
  onlinePrice: 230.48,
  count: 242,
  sellOnline: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pricingOptionController.updatePricingOption(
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

