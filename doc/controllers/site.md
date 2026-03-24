# Site

```ts
const siteController = new SiteController(client);
```

## Class Name

`SiteController`

## Methods

* [Get Activation Code](../../doc/controllers/site.md#get-activation-code)
* [Get Categories](../../doc/controllers/site.md#get-categories)
* [Get Genders](../../doc/controllers/site.md#get-genders)
* [Get Liability Waiver](../../doc/controllers/site.md#get-liability-waiver)
* [Get Locations](../../doc/controllers/site.md#get-locations)
* [Get Memberships](../../doc/controllers/site.md#get-memberships)
* [Get Mobile Providers](../../doc/controllers/site.md#get-mobile-providers)
* [Get Payment Types](../../doc/controllers/site.md#get-payment-types)
* [Get Programs](../../doc/controllers/site.md#get-programs)
* [Get Promo Codes](../../doc/controllers/site.md#get-promo-codes)
* [Get Prospect Stages](../../doc/controllers/site.md#get-prospect-stages)
* [Get Relationships](../../doc/controllers/site.md#get-relationships)
* [Get Resource Availabilities](../../doc/controllers/site.md#get-resource-availabilities)
* [Get Resources](../../doc/controllers/site.md#get-resources)
* [Get Session Types](../../doc/controllers/site.md#get-session-types)
* [Get Sites](../../doc/controllers/site.md#get-sites)
* [Add Client Index](../../doc/controllers/site.md#add-client-index)
* [Add Promo Code](../../doc/controllers/site.md#add-promo-code)
* [Deactivate Promo Code](../../doc/controllers/site.md#deactivate-promo-code)
* [Update Client Index](../../doc/controllers/site.md#update-client-index)


# Get Activation Code

Before you can use this endpoint, MINDBODY must approve your developer account for live access. If you have finished testing in the sandbox and are ready to begin working with MINDBODY customers, log into your account and request to go live.

See [Accessing Business Data From MINDBODY](https://developers.mindbodyonline.com/PublicDocumentation/V6#accessing-business-data) for more information about the activation code and how to use it.

Once you are approved, this endpoint returns an activation code.This endpoint supports only one site per call.

```ts
async getActivationCode(
  version: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetActivationCodeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetActivationCodeResponse`](../../doc/models/get-activation-code-response.md).

## Example Usage

```ts
const version = '6';

const authorization = 'authorization6';

try {
  const response = await siteController.getActivationCode(
    version,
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


# Get Categories

Gets the categories.

```ts
async getCategories(
  version: string,
  siteId: string,
  authorization?: string,
  requestActive?: boolean,
  requestCategoryIds?: number[],
  requestLimit?: number,
  requestOffset?: number,
  requestService?: boolean,
  requestSubCategoryIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetCategoriesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActive` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains categories which are activated.<br>When `false`, only deactivated categories are returned.<br>Default: **All Categories** |
| `requestCategoryIds` | `number[] \| undefined` | Query, Optional | When included, the response only contains details about the specified category Ids. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestService` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains details about Revenue Categories.<br>When `false`, only Product Revenue Categories are returned.<br>Default: **All Categories** |
| `requestSubCategoryIds` | `number[] \| undefined` | Query, Optional | When included, the response only contains details about the specified subcategory Ids. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetCategoriesResponse`](../../doc/models/get-categories-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActive = false;

const requestCategoryIds: number[] = [
  140,
  141
];

const requestLimit = 62;

const requestOffset = 100;

const requestService = false;

const requestSubCategoryIds: number[] = [
  173,
  174,
  175
];

try {
  const response = await siteController.getCategories(
    version,
    siteId,
    authorization,
    requestActive,
    requestCategoryIds,
    requestLimit,
    requestOffset,
    requestService,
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


# Get Genders

The endpoint returns a list of configured client gender options for a site. Custom gender options are assignable to client genders only. Currently, custom values returned from this endpoint cannot be used as input for other endpoints to specify the genders of staff or client preferences.

```ts
async getGenders(
  version: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetGendersResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetGendersResponse`](../../doc/models/get-genders-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await siteController.getGenders(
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


# Get Liability Waiver

Gets Liability Waiver content at the specified business.
This endpoint requires staff user credentials.

```ts
async getLiabilityWaiver(
  version: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetLiabilityWaiverResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetLiabilityWaiverResponse`](../../doc/models/get-liability-waiver-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await siteController.getLiabilityWaiver(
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


# Get Locations

Get locations for a site.

```ts
async getLocations(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetLocationsResponse>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetLocationsResponse`](../../doc/models/get-locations-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await siteController.getLocations(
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


# Get Memberships

Get the memberships at a site.

```ts
async getMemberships(
  version: string,
  siteId: string,
  authorization?: string,
  requestMembershipIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetMembershipsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestMembershipIds` | `number[] \| undefined` | Query, Optional | The requested membership IDs.<br /><br>Default: **all** IDs that the authenticated user’s access level allows. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetMembershipsResponse`](../../doc/models/get-memberships-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestMembershipIds: number[] = [
  213,
  214
];

try {
  const response = await siteController.getMemberships(
    version,
    siteId,
    authorization,
    requestMembershipIds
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


# Get Mobile Providers

Get the list of mobile providers that are supported by the business.

```ts
async getMobileProviders(
  version: string,
  siteId: string,
  authorization?: string,
  requestActive?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetMobileProvidersResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActive` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains mobile providers which are activated.<br>When `false`, only deactivated mobile providers are returned.<br>Default: **All Mobile Providers** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetMobileProvidersResponse`](../../doc/models/get-mobile-providers-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActive = false;

try {
  const response = await siteController.getMobileProviders(
    version,
    siteId,
    authorization,
    requestActive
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


# Get Payment Types

Get payment types for a site.

```ts
async getPaymentTypes(
  version: string,
  siteId: string,
  authorization?: string,
  requestActive?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPaymentTypesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActive` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains payment types which are activated.<br>When `false`, only deactivated payment types are returned.<br>Default: **All Payment Types** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPaymentTypesResponse`](../../doc/models/get-payment-types-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActive = false;

try {
  const response = await siteController.getPaymentTypes(
    version,
    siteId,
    authorization,
    requestActive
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


# Get Programs

Get service categories offered at a site.

```ts
async getPrograms(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOnlineOnly?: boolean,
  requestProgramIds?: number[],
  requestScheduleType?: RequestScheduleTypeEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetProgramsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOnlineOnly` | `boolean \| undefined` | Query, Optional | If `true`, filters results to show only those programs that are shown online.<br /><br>If `false`, all programs are returned.<br /><br>Default: **false** |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | Program Ids to filter for |
| `requestScheduleType` | [`RequestScheduleTypeEnum \| undefined`](../../doc/models/request-schedule-type-enum.md) | Query, Optional | A schedule type used to filter the returned results. Possible values are:<br><br>* All<br>* Class<br>* Enrollment<br>* Appointment<br>* Resource<br>* Media<br>* Arrival |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetProgramsResponse`](../../doc/models/get-programs-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

const requestOnlineOnly = false;

const requestProgramIds: number[] = [
  91,
  92,
  93
];

const requestScheduleType = RequestScheduleTypeEnum.Resource;

try {
  const response = await siteController.getPrograms(
    version,
    siteId,
    authorization,
    requestLimit,
    requestOffset,
    requestOnlineOnly,
    requestProgramIds,
    requestScheduleType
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


# Get Promo Codes

Gets a list of promocodes at the specified business. This endpoint requires staff user credentials.
This staff member should have enabled the Set up promotions / **Semester discounts** staff permission.

```ts
async getPromoCodes(
  version: string,
  siteId: string,
  authorization?: string,
  requestActiveOnly?: boolean,
  requestEndDate?: string,
  requestLastModifiedDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOnlineOnly?: boolean,
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPromoCodesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActiveOnly` | `boolean \| undefined` | Query, Optional | If true, filters results to show only promocodes that are active. If **false**, all promocodes are returned.<br>Default: **true** |
| `requestEndDate` | `string \| undefined` | Query, Optional | Filters results to promocodes that were activated before this date. |
| `requestLastModifiedDate` | `string \| undefined` | Query, Optional | Filters results to promocodes that were modified on or after this date. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOnlineOnly` | `boolean \| undefined` | Query, Optional | If `true`, filters results to show only promocodes that can be used for online sale.<br>If `false`, all promocodes are returned.<br>Default: **false** |
| `requestStartDate` | `string \| undefined` | Query, Optional | Filters results to promocodes that were activated after this date. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPromoCodesResponse`](../../doc/models/get-promo-codes-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActiveOnly = false;

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLastModifiedDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestOnlineOnly = false;

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await siteController.getPromoCodes(
    version,
    siteId,
    authorization,
    requestActiveOnly,
    requestEndDate,
    requestLastModifiedDate,
    requestLimit,
    requestOffset,
    requestOnlineOnly,
    requestStartDate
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


# Get Prospect Stages

Get the list of prospect stages that represent the prospect stage options for prospective clients.

```ts
async getProspectStages(
  version: string,
  siteId: string,
  authorization?: string,
  requestActive?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetProspectStagesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActive` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains prospect stages which are activated.<br>When `false`, only deactivated prospect stages are returned.<br>Default: **All Prospect Stages** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetProspectStagesResponse`](../../doc/models/get-prospect-stages-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActive = false;

try {
  const response = await siteController.getProspectStages(
    version,
    siteId,
    authorization,
    requestActive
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


# Get Relationships

This endpoint retrieves the business site relationships.

```ts
async getRelationships(
  version: string,
  siteId: string,
  authorization?: string,
  requestActive?: boolean,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetRelationshipsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActive` | `boolean \| undefined` | Query, Optional | When `true`, the response only contains relationships which are activated.<br>When `false`, only deactivated relationships are returned.<br>Default: **All Relationships** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetRelationshipsResponse`](../../doc/models/get-relationships-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActive = false;

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await siteController.getRelationships(
    version,
    siteId,
    authorization,
    requestActive,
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


# Get Resource Availabilities

Get resource availabilities used at a site.

```ts
async getResourceAvailabilities(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestProgramIds?: number[],
  requestResourceIds?: number[],
  requestScheduleTypes?: RequestScheduleTypeEnum[],
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetResourcesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | End date. If default, StartDate is used. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | Filter by location ids (optional) |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | Filter by program ids (optional) |
| `requestResourceIds` | `number[] \| undefined` | Query, Optional | Filter on resourceIds |
| `requestScheduleTypes` | [`RequestScheduleTypeEnum[] \| undefined`](../../doc/models/request-schedule-type-enum.md) | Query, Optional | Filter by schedule types (optional) |
| `requestStartDate` | `string \| undefined` | Query, Optional | Start time |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetResourcesResponse`](../../doc/models/get-resources-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestLocationIds: number[] = [
  192
];

const requestOffset = 100;

const requestProgramIds: number[] = [
  91,
  92,
  93
];

const requestResourceIds: number[] = [
  62
];

const requestScheduleTypes: RequestScheduleTypeEnum[] = [
  RequestScheduleTypeEnum.Appointment,
  RequestScheduleTypeEnum.Resource,
  RequestScheduleTypeEnum.Media
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await siteController.getResourceAvailabilities(
    version,
    siteId,
    authorization,
    requestEndDate,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestProgramIds,
    requestResourceIds,
    requestScheduleTypes,
    requestStartDate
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


# Get Resources

Get resources used at a site.

```ts
async getResources(
  version: string,
  siteId: string,
  authorization?: string,
  requestIncludeInactive?: boolean,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestProgramIds?: number[],
  requestResourceIds?: number[],
  requestScheduleTypes?: RequestScheduleTypeEnum[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestIncludeInactive` | `boolean \| undefined` | Query, Optional | Enable to include inactive |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | Filter by location ids (optional) |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | Filter by program ids (optional) |
| `requestResourceIds` | `number[] \| undefined` | Query, Optional | Filter on resourceIds |
| `requestScheduleTypes` | [`RequestScheduleTypeEnum[] \| undefined`](../../doc/models/request-schedule-type-enum.md) | Query, Optional | Filter by schedule types (optional) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestIncludeInactive = false;

const requestLimit = 62;

const requestLocationIds: number[] = [
  192
];

const requestOffset = 100;

const requestProgramIds: number[] = [
  91,
  92,
  93
];

const requestResourceIds: number[] = [
  62
];

const requestScheduleTypes: RequestScheduleTypeEnum[] = [
  RequestScheduleTypeEnum.Appointment,
  RequestScheduleTypeEnum.Resource,
  RequestScheduleTypeEnum.Media
];

try {
  const response = await siteController.getResources(
    version,
    siteId,
    authorization,
    requestIncludeInactive,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestProgramIds,
    requestResourceIds,
    requestScheduleTypes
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


# Get Session Types

Get the session types used at a site.

```ts
async getSessionTypes(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOnlineOnly?: boolean,
  requestProgramIDs?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetSessionTypesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOnlineOnly` | `boolean \| undefined` | Query, Optional | When `true`, indicates that only the session types that can be booked online should be returned.<br /><br>Default: **false** |
| `requestProgramIDs` | `number[] \| undefined` | Query, Optional | Filters results to session types that belong to one of the given program IDs. If omitted, all program IDs return. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetSessionTypesResponse`](../../doc/models/get-session-types-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

const requestOnlineOnly = false;

const requestProgramIDs: number[] = [
  52,
  53,
  54
];

try {
  const response = await siteController.getSessionTypes(
    version,
    siteId,
    authorization,
    requestLimit,
    requestOffset,
    requestOnlineOnly,
    requestProgramIDs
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


# Get Sites

Gets a list of sites that the developer has permission to view.

* Passing in no `SiteIds` returns all sites that the developer has access to.
* Passing in one `SiteIds` returns more detailed information about the specified site.

Important Behavior Notice:
When calling GetSites without specifying a SiteId, or when passing multiple SiteIds, the response will include only limited data for each site. This is expected behavior designed to help identify accessible sites without returning full site-level configuration details.
To retrieve complete information for a specific site, please make a separate GetSites request using a single SiteId.

This design helps reduce payload size for multi-site queries, but we recognize it may require additional requests when full detail is needed. If your integration depends on full site-level data, we recommend retrieving the list of site IDs first, then querying each one individually as needed.

```ts
async getSites(
  version: string,
  authorization?: string,
  requestIncludeLeadChannels?: boolean,
  requestIncludePerStaffPricing?: boolean,
  requestLimit?: number,
  requestOffset?: number,
  requestSiteIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetSitesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestIncludeLeadChannels` | `boolean \| undefined` | Query, Optional | This is an optional parameter to get lead channels for a Site. |
| `requestIncludePerStaffPricing` | `boolean \| undefined` | Query, Optional | Include whether or not studios have per staff pricing enabled. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSiteIds` | `number[] \| undefined` | Query, Optional | List of the requested site IDs. When omitted, returns all sites that the source has access to. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetSitesResponse`](../../doc/models/get-sites-response.md).

## Example Usage

```ts
const version = '6';

const authorization = 'authorization6';

const requestIncludeLeadChannels = false;

const requestIncludePerStaffPricing = false;

const requestLimit = 62;

const requestOffset = 100;

const requestSiteIds: number[] = [
  135,
  136
];

try {
  const response = await siteController.getSites(
    version,
    authorization,
    requestIncludeLeadChannels,
    requestIncludePerStaffPricing,
    requestLimit,
    requestOffset,
    requestSiteIds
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


# Add Client Index

Creates a new client index record at the specified business.
This endpoint requires staff user credentials.

```ts
async addClientIndex(
  version: string,
  request: AddSiteClientIndexRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddSiteClientIndexResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddSiteClientIndexRequest`](../../doc/models/add-site-client-index-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddSiteClientIndexResponse`](../../doc/models/add-site-client-index-response.md).

## Example Usage

```ts
const version = '6';

const request: AddSiteClientIndexRequest = {
  clientIndexName: 'ClientIndexName2',
  active: false,
  showOnNewClient: false,
  showOnEnrollmentRoster: false,
  editOnEnrollmentRoster: false,
  sortOrder: 50,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await siteController.addClientIndex(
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


# Add Promo Code

Creates a new promocode record at the specified business.
This endpoint requires staff user credentials. This staff memeber should have enabled the **Set up promotions / Semester discounts** staff permission.

```ts
async addPromoCode(
  version: string,
  request: AddPromoCodeRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddPromoCodeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddPromoCodeRequest`](../../doc/models/add-promo-code-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddPromoCodeResponse`](../../doc/models/add-promo-code-response.md).

## Example Usage

```ts
const version = '6';

const request: AddPromoCodeRequest = {
  code: 'Code6',
  name: 'Name6',
  active: false,
  discount: {
    type: 'Type6',
    amount: 80.68,
  },
  activationDate: '2016-03-13T12:52:32.123Z',
  expirationDate: '2016-03-13T12:52:32.123Z',
  maxUses: 192,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await siteController.addPromoCode(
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


# Deactivate Promo Code

Deactivates an existing promocode record at the specified business.
This endpoint requires staff user credentials. This staff memeber should have enabled the **Set up promotions / Semester discounts** staff permission.

```ts
async deactivatePromoCode(
  version: string,
  request: DeactivatePromoCodeRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`DeactivatePromoCodeRequest`](../../doc/models/deactivate-promo-code-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: DeactivatePromoCodeRequest = {
  promotionId: 42,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await siteController.deactivatePromoCode(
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


# Update Client Index

Updates an exisitng client index record at the specified business.
This endpoint requires staff user credentials.

```ts
async updateClientIndex(
  version: string,
  request: UpdateSiteClientIndexRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateSiteClientIndexResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateSiteClientIndexRequest`](../../doc/models/update-site-client-index-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateSiteClientIndexResponse`](../../doc/models/update-site-client-index-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateSiteClientIndexRequest = {
  clientIndexID: 194,
  clientIndexName: 'ClientIndexName2',
  active: false,
  showOnNewClient: false,
  showOnEnrollmentRoster: false,
  editOnEnrollmentRoster: false,
  sortOrder: 50,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await siteController.updateClientIndex(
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

