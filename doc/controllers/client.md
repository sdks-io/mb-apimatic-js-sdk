# Client

```ts
const mClientController = new MClientController(client);
```

## Class Name

`MClientController`

## Methods

* [Get Active Client Memberships](../../doc/controllers/client.md#get-active-client-memberships)
* [Get Active Clients Memberships](../../doc/controllers/client.md#get-active-clients-memberships)
* [Get Client Account Balances](../../doc/controllers/client.md#get-client-account-balances)
* [Get Client Complete Info](../../doc/controllers/client.md#get-client-complete-info)
* [Get Client Contracts](../../doc/controllers/client.md#get-client-contracts)
* [Get Direct Debit Info](../../doc/controllers/client.md#get-direct-debit-info)
* [Delete Direct Debit Info](../../doc/controllers/client.md#delete-direct-debit-info)
* [Get Client Duplicates](../../doc/controllers/client.md#get-client-duplicates)
* [Get Client Formula Notes](../../doc/controllers/client.md#get-client-formula-notes)
* [Get Client Indexes](../../doc/controllers/client.md#get-client-indexes)
* [Get Client Purchases](../../doc/controllers/client.md#get-client-purchases)
* [Get Client Referral Types](../../doc/controllers/client.md#get-client-referral-types)
* [Get Client Rewards](../../doc/controllers/client.md#get-client-rewards)
* [Update Client Rewards](../../doc/controllers/client.md#update-client-rewards)
* [Get Clients](../../doc/controllers/client.md#get-clients)
* [Get Client Schedule](../../doc/controllers/client.md#get-client-schedule)
* [Get Client Services](../../doc/controllers/client.md#get-client-services)
* [Get Client Visits](../../doc/controllers/client.md#get-client-visits)
* [Get Contact Logs](../../doc/controllers/client.md#get-contact-logs)
* [Get Contact Log Types](../../doc/controllers/client.md#get-contact-log-types)
* [Get Cross Regional Client Associations](../../doc/controllers/client.md#get-cross-regional-client-associations)
* [Get Custom Client Fields](../../doc/controllers/client.md#get-custom-client-fields)
* [Get Required Client Fields](../../doc/controllers/client.md#get-required-client-fields)
* [Add Arrival](../../doc/controllers/client.md#add-arrival)
* [Add Client](../../doc/controllers/client.md#add-client)
* [Add Client Direct Debit Info](../../doc/controllers/client.md#add-client-direct-debit-info)
* [Add Formula Note](../../doc/controllers/client.md#add-formula-note)
* [Add Contact Log](../../doc/controllers/client.md#add-contact-log)
* [Merge Client](../../doc/controllers/client.md#merge-client)
* [Send Auto Email](../../doc/controllers/client.md#send-auto-email)
* [Send Password Reset Email](../../doc/controllers/client.md#send-password-reset-email)
* [Suspend Contract](../../doc/controllers/client.md#suspend-contract)
* [Terminate Contract](../../doc/controllers/client.md#terminate-contract)
* [Update Client](../../doc/controllers/client.md#update-client)
* [Update Client Contract Autopays](../../doc/controllers/client.md#update-client-contract-autopays)
* [Update Client Service](../../doc/controllers/client.md#update-client-service)
* [Update Client Visit](../../doc/controllers/client.md#update-client-visit)
* [Update Contact Log](../../doc/controllers/client.md#update-contact-log)
* [Upload Client Document](../../doc/controllers/client.md#upload-client-document)
* [Upload Client Photo](../../doc/controllers/client.md#upload-client-photo)
* [Delete Client Formula Note](../../doc/controllers/client.md#delete-client-formula-note)
* [Delete Contact Log](../../doc/controllers/client.md#delete-contact-log)


# Get Active Client Memberships

Please note that client memberships with location restrictions can only be used to pay for scheduled services at the site to which they belong. Memberships with location restrictions can not be used to pay for scheduled services at other sites within an organization.

```ts
async getActiveClientMemberships(
  version: string,
  requestClientId: string,
  siteId: string,
  authorization?: string,
  requestClientAssociatedSitesOffset?: number,
  requestCrossRegionalLookup?: boolean,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestUniqueClientId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetActiveClientMembershipsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The ID of the client for whom memberships are returned. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | Used to retrieve a client’s memberships from multiple sites within an organization when the client is associated with more than ten sites. To change which ten sites are searched, change this offset value. A value of 0 means that no sites are skipped and the first ten sites are returned. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that you must always have `CrossRegionalLookup` set to `true` to use this parameter.<br /><br>Default: **0**<br><br>For example, if a client is associated with 25 sites, you need to call GET `ActiveClientMemberships` three times, as follows:<br><br>* Use GET `CrossRegionalClientAssociations` to determine how many sites a client is associated with, which tells you how many additional calls you need to make.<br>* Either omit `ClientAssociatedSitesOffset` or set it to 0 to return the client’s memberships from sites 1-10<br>* Set `ClientAssociatedSitesOffset` to 10 to return the client’s memberships from sites 11-20<br>* Set `ClientAssociatedSitesOffset` to 20 to return the client’s memberships from sites 21-25 |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | Used to retrieve a client’s memberships from multiple sites within an organization. When included and set to `true`, it searches a maximum of ten sites with which this client is associated. When a client is associated with more than ten sites, use `ClientAssociatedSitesOffset` as many times as needed to search the additional sites with which the client is associated. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that a `SiteID` is returned and populated in the `ClientServices` response when `CrossRegionalLookup` is set to `true`.<br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | Filters results to memberships that can be used to pay for scheduled services at that location. This parameter can not be passed when `CrossRegionalLookup` is `true`. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The Unique ID of the client for whom memberships are returned. Note that UniqueClientId takes precedence over ClientId if both are provided. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetActiveClientMembershipsResponse`](../../doc/models/get-active-client-memberships-response.md).

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientAssociatedSitesOffset = 146;

const requestCrossRegionalLookup = false;

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestUniqueClientId = BigInt(226);

try {
  const response = await mClientController.getActiveClientMemberships(
    version,
    requestClientId,
    siteId,
    authorization,
    requestClientAssociatedSitesOffset,
    requestCrossRegionalLookup,
    requestLimit,
    requestLocationId,
    requestOffset,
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


# Get Active Clients Memberships

The endpoint returns a list of memberships for multiple clients we pass in query parameter. Please note that clients memberships with location restrictions can only be used to pay for scheduled services at the site to which they belong. Memberships with location restrictions can not be used to pay for scheduled services at other sites within an organization.

```ts
async getActiveClientsMemberships(
  version: string,
  requestClientIds: string[],
  siteId: string,
  authorization?: string,
  requestClientAssociatedSitesOffset?: number,
  requestCrossRegionalLookup?: boolean,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetActiveClientsMembershipsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientIds` | `string[]` | Query, Required | The ID of the client for whom memberships are returned. Maximum allowed : 200. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | Used to retrieve a client’s memberships from multiple sites within an organization when the client is associated with more than ten sites. To change which ten sites are searched, change this offset value. A value of 0 means that no sites are skipped and the first ten sites are returned. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that you must always have `CrossRegionalLookup` set to `true` to use this parameter.<br /><br>Default: **0**<br><br>For example, if a client is associated with 25 sites, you need to call `GetClientServices` three times, as follows:<br><br>* Use `GET CrossRegionalClientAssociations` to determine how many sites a client is associated with, which tells you how many additional calls you need to make.<br>* Either omit `ClientAssociatedSitesOffset` or set it to 0 to return the client’s services (pricing options) from sites 1-10.<br>* Set `ClientAssociatedSitesOffset` to 10 to return the client pricing options from sites 11-20<br>* Set `ClientAssociatedSitesOffset` to 20 to return the client pricing options from sites 21-25 |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | Used to retrieve a client’s memberships from multiple sites within an organization. When included and set to `true`, it searches a maximum of ten sites with which this client is associated. When a client is associated with more than ten sites, use `ClientAssociatedSitesOffset` as many times as needed to search the additional sites with which the client is associated. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that a `SiteID` is returned and populated in the `ClientServices` response when `CrossRegionalLookup` is set to `true`.<br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | Filters results to memberships that can be used to pay for scheduled services at that location. This parameter can not be passed when `CrossRegionalLookup` is `true`. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetActiveClientsMembershipsResponse`](../../doc/models/get-active-clients-memberships-response.md).

## Example Usage

```ts
const version = '6';

const requestClientIds: string[] = [
  'request.clientIds9',
  'request.clientIds0',
  'request.clientIds1'
];

const siteId = '-99';

const authorization = 'authorization6';

const requestClientAssociatedSitesOffset = 146;

const requestCrossRegionalLookup = false;

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

try {
  const response = await mClientController.getActiveClientsMemberships(
    version,
    requestClientIds,
    siteId,
    authorization,
    requestClientAssociatedSitesOffset,
    requestCrossRegionalLookup,
    requestLimit,
    requestLocationId,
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


# Get Client Account Balances

Get account balance information for one or more client(s).

```ts
async getClientAccountBalances(
  version: string,
  requestClientIds: string[],
  siteId: string,
  authorization?: string,
  requestBalanceDate?: string,
  requestClassId?: number,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientAccountBalancesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientIds` | `string[]` | Query, Required | The list of clients IDs for which you want account balances. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestBalanceDate` | `string \| undefined` | Query, Optional | The date you want a balance relative to.<br>Default: **the current date** |
| `requestClassId` | `number \| undefined` | Query, Optional | The class ID of the event for which you want a balance. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientAccountBalancesResponse`](../../doc/models/get-client-account-balances-response.md).

## Example Usage

```ts
const version = '6';

const requestClientIds: string[] = [
  'request.clientIds9',
  'request.clientIds0',
  'request.clientIds1'
];

const siteId = '-99';

const authorization = 'authorization6';

const requestBalanceDate = '2016-03-13T12:52:32.123Z';

const requestClassId = 206;

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await mClientController.getClientAccountBalances(
    version,
    requestClientIds,
    siteId,
    authorization,
    requestBalanceDate,
    requestClassId,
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


# Get Client Complete Info

This endpoint returns complete client information along with list of purchased services, contract details, membership details and arrival programs for a specific client.

```ts
async getClientCompleteInfo(
  version: string,
  requestClientId: string,
  siteId: string,
  authorization?: string,
  consumerIdentityToken?: string,
  requestClientAssociatedSitesOffset?: number,
  requestCrossRegionalLookup?: boolean,
  requestEndDate?: string,
  requestExcludeInactiveSites?: boolean,
  requestRequiredClientData?: string[],
  requestShowActiveOnly?: boolean,
  requestStartDate?: string,
  requestUniqueClientId?: bigint,
  requestUseActivateDate?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientCompleteInfoResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | Filters results to client with these ID. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `consumerIdentityToken` | `string \| undefined` | Header, Optional | A consumers authorization token to replace the need of clientId in the request. |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | Used to retrieve a client’s pricing options from multiple sites within an organization when the client is associated with more than ten sites. To change which ten sites are searched, change this offset value. A value of 0 means that no sites are skipped and the first ten sites are returned. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that you must always have `CrossRegionalLookup` set to `true` to use this parameter.<br /><br>Default: **0**<br><br>For example, if a client is associated with 25 sites, you need to call `GetClientServices` three times, as follows:<br><br>* Use `GET CrossRegionalClientAssociations` to determine how many sites a client is associated with, which tells you how many additional calls you need to make.<br>* Either omit `ClientAssociatedSitesOffset` or set it to 0 to return the client’s services (pricing options) from sites 1-10.<br>* Set `ClientAssociatedSitesOffset` to 10 to return the client pricing options from sites 11-20<br>* Set `ClientAssociatedSitesOffset` to 20 to return the client pricing options from sites 21-25 |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | Used to retrieve a clients pricing options from multiple sites within an organization.When included and set to `true`,<br>it searches a maximum of ten sites with which this client is associated.When a client is associated with more than ten sites, use `ClientAssociatedSitesOffset` as many times as needed to search the additional sites with which the client is associated.<br>You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with.<br>Note that a `SiteID` is returned and populated in the `ClientServices` response when `CrossRegionalLookup` is set to `true`.<br>Default: **false** |
| `requestEndDate` | `string \| undefined` | Query, Optional | Filters results to pricing options that are purchased on or before this date.<br>Default: **today’s date**. |
| `requestExcludeInactiveSites` | `boolean \| undefined` | Query, Optional | When this flag is set to `true`, will exclude inactive sites from the response<br>Default: **false** |
| `requestRequiredClientData` | `string[] \| undefined` | Query, Optional | Used to retrieve list of purchased services, contract details, membership details and arrival programs for a specific client.<br>Default `ClientServices`, `ClientContracts`, `ClientMemberships` and `ClientArrivals` will be returned when `RequiredClientDatais` not set.<br>When `RequiredClientData` is set to `Contracts` then only `ClientContracts` will be returned in the response.<br>When `RequiredClientData` is set to Services then only `ClientServices` will be returned in the response.<br>When `RequiredClientData` is set to `Memberships` then only `ClientMemberships` will be returned in the response.<br>When `RequiredClientData` is set to `ArrivalPrograms` then only `ClientArrivals` will be returned in the response. |
| `requestShowActiveOnly` | `boolean \| undefined` | Query, Optional | When `true`, includes active services only. Set this field to `true` when trying to determine if a client has a<br>service that can pay for a class or appointment.<br>Default: **false** |
| `requestStartDate` | `string \| undefined` | Query, Optional | Filters results to pricing options that are purchased on or after this date.<br>Default: **today’s date**. |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the client who is viewing this class list. |
| `requestUseActivateDate` | `boolean \| undefined` | Query, Optional | When this flag is set to `true`, the date filtering will use activate date to filter the pricing options.<br>When this flag is set to `false`, the date filtering will use purchase date to filter the pricing options.<br>Default: **false** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientCompleteInfoResponse`](../../doc/models/get-client-complete-info-response.md).

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const siteId = '-99';

const authorization = 'authorization6';

const consumerIdentityToken = 'consumer-identity-token6';

const requestClientAssociatedSitesOffset = 146;

const requestCrossRegionalLookup = false;

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestExcludeInactiveSites = false;

const requestRequiredClientData: string[] = [
  'request.requiredClientData4',
  'request.requiredClientData5'
];

const requestShowActiveOnly = false;

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestUniqueClientId = BigInt(226);

const requestUseActivateDate = false;

try {
  const response = await mClientController.getClientCompleteInfo(
    version,
    requestClientId,
    siteId,
    authorization,
    consumerIdentityToken,
    requestClientAssociatedSitesOffset,
    requestCrossRegionalLookup,
    requestEndDate,
    requestExcludeInactiveSites,
    requestRequiredClientData,
    requestShowActiveOnly,
    requestStartDate,
    requestUniqueClientId,
    requestUseActivateDate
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


# Get Client Contracts

Get contracts that a client has purchased.

```ts
async getClientContracts(
  version: string,
  requestClientId: string,
  siteId: string,
  authorization?: string,
  requestClientAssociatedSitesOffset?: number,
  requestCrossRegionalLookup?: boolean,
  requestLimit?: number,
  requestOffset?: number,
  requestUniqueClientId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientContractsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The ID of the client (RssId). |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | Determines how many sites are skipped over when retrieving a client’s cross regional contracts. Used when a client ID is linked to more than ten sites in an organization. Only a maximum of ten site databases are queried when this call is made and `CrossRegionalLookup` is set to `true`. To change which sites are queried, change this offset value.<br>Default: **0** |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | When `true`, indicates that the requesting client’s cross regional contracts are returned, if any.<br /><br>When `false`, indicates that cross regional contracts are not returned. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the requested client. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientContractsResponse`](../../doc/models/get-client-contracts-response.md).

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientAssociatedSitesOffset = 146;

const requestCrossRegionalLookup = false;

const requestLimit = 62;

const requestOffset = 100;

const requestUniqueClientId = BigInt(226);

try {
  const response = await mClientController.getClientContracts(
    version,
    requestClientId,
    siteId,
    authorization,
    requestClientAssociatedSitesOffset,
    requestCrossRegionalLookup,
    requestLimit,
    requestOffset,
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


# Get Direct Debit Info

This endpoint returns direct debit info stored on a client's account. This endpoint requires staff user credentials.

A null response from this endpoint indicates that the client has no usable direct debit information on their account.Use the POST AddClientDirectDebitInfo endpoint to add direct debit information to a client’s account.

```ts
async getDirectDebitInfo(
  version: string,
  siteId: string,
  authorization?: string,
  clientId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DirectDebitInfo>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `clientId` | `string \| undefined` | Query, Optional | The ID of the client. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DirectDebitInfo`](../../doc/models/direct-debit-info.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const clientId = 'clientId6';

try {
  const response = await mClientController.getDirectDebitInfo(
    version,
    siteId,
    authorization,
    clientId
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


# Delete Direct Debit Info

This endpoint deletes direct debit info from a client’s account. This endpoint requires staff user credentials.

```ts
async deleteDirectDebitInfo(
  version: string,
  siteId: string,
  authorization?: string,
  clientId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `clientId` | `string \| undefined` | Query, Optional | The ID of the client. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const clientId = 'clientId6';

try {
  const response = await mClientController.deleteDirectDebitInfo(
    version,
    siteId,
    authorization,
    clientId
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


# Get Client Duplicates

This endpoint gets client records that would be considered duplicates based on case-insensitive matching of the client's first name, last name, and email. For there to be results, all three parameters must match a client record. This endpoint requires staff user credentials.

An empty `ClientDuplicates` object in the response from this endpoint indicates that there were no client records found that match the first name, last name, and email fields passed in.

If one client record is returned, it is not a duplicate itself, but no other client record can be created or updated that would match this client's first name, last name, and email combination.

If more than one client record is returned, these clients are duplicates of each other.We recommend discussing with the business how they would like to resolve duplicate records in the event the response contains more than one client record.Businesses can use the Merge Duplicate Clients tool in the Core Business Mode software to resolve the duplicate client records.

```ts
async getClientDuplicates(
  version: string,
  siteId: string,
  authorization?: string,
  requestEmail?: string,
  requestFirstName?: string,
  requestLastName?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientDuplicatesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEmail` | `string \| undefined` | Query, Optional | The client email to match on when searching for duplicates. |
| `requestFirstName` | `string \| undefined` | Query, Optional | The client first name to match on when searching for duplicates. |
| `requestLastName` | `string \| undefined` | Query, Optional | The client last name to match on when searching for duplicates. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientDuplicatesResponse`](../../doc/models/get-client-duplicates-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEmail = 'request.email4';

const requestFirstName = 'request.firstName8';

const requestLastName = 'request.lastName8';

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await mClientController.getClientDuplicates(
    version,
    siteId,
    authorization,
    requestEmail,
    requestFirstName,
    requestLastName,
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


# Get Client Formula Notes

***QueryParams***: Enables to retrieve cross regional formula notes for a client, or for a specific appointment. The two parameters are optional, however at least one must be provided. This endpoint supports pagination.

```ts
async getClientFormulaNotes(
  version: string,
  siteId: string,
  authorization?: string,
  requestAppointmentId?: bigint,
  requestClientId?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientFormulaNotesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestAppointmentId` | `bigint \| undefined` | Query, Optional | The appointment ID of an appointment in the studio specified in the header of the request. |
| `requestClientId` | `string \| undefined` | Query, Optional | The client ID of the client whose formula notes are being requested. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientFormulaNotesResponse`](../../doc/models/get-client-formula-notes-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestAppointmentId = BigInt(194);

const requestClientId = 'request.clientId2';

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await mClientController.getClientFormulaNotes(
    version,
    siteId,
    authorization,
    requestAppointmentId,
    requestClientId,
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


# Get Client Indexes

Client indexes are used to analyze client demographics. A business owner can set up different categories with sets of values which they can assign to each client. Client indexes are used in client searches, for tagging clients so that the owner can send mass emails to similar groups, and for many reports.

For more information, see Client Indexes and [Client Index Values (video tutorial)](https://support.mindbodyonline.com/s/article/203261653-Client-indexes-and-client-index-values-video-tutorial?language=en_USclient).

```ts
async getClientIndexes(
  version: string,
  siteId: string,
  authorization?: string,
  requestRequiredOnly?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientIndexesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestRequiredOnly` | `boolean \| undefined` | Query, Optional | When `true`, filters the results to only indexes that are required on creation.<br /><br>When `false` or omitted, returns all of the client indexes. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientIndexesResponse`](../../doc/models/get-client-indexes-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestRequiredOnly = false;

try {
  const response = await mClientController.getClientIndexes(
    version,
    siteId,
    authorization,
    requestRequiredOnly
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


# Get Client Purchases

Gets a list of purchases made by a specific client.

```ts
async getClientPurchases(
  version: string,
  requestClientId: string,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestSaleId?: number,
  requestStartDate?: string,
  requestUniqueClientId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientPurchasesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The ID of the client you are querying for purchases. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | Filters results to purchases made before this timestamp.<br /><br>Default: **end of today** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSaleId` | `number \| undefined` | Query, Optional | Filters results to the single record associated with this ID. |
| `requestStartDate` | `string \| undefined` | Query, Optional | Filters results to purchases made on or after this timestamp.<br /><br>Default: **now** |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the requested client. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientPurchasesResponse`](../../doc/models/get-client-purchases-response.md).

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestSaleId = 32;

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestUniqueClientId = BigInt(226);

try {
  const response = await mClientController.getClientPurchases(
    version,
    requestClientId,
    siteId,
    authorization,
    requestEndDate,
    requestLimit,
    requestOffset,
    requestSaleId,
    requestStartDate,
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


# Get Client Referral Types

Gets a list of referral types. Referral types are options that new clients can choose to identify how they learned about the business. Referral types are typically used for the sign-up process.

```ts
async getClientReferralTypes(
  version: string,
  siteId: string,
  authorization?: string,
  requestIncludeInactive?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientReferralTypesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestIncludeInactive` | `boolean \| undefined` | Query, Optional | When `true`, filters the results to include subtypes and inactive referral types.<br /><br>When `false`, includes no subtypes and only active types.<br>Default:**false** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientReferralTypesResponse`](../../doc/models/get-client-referral-types-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestIncludeInactive = false;

try {
  const response = await mClientController.getClientReferralTypes(
    version,
    siteId,
    authorization,
    requestIncludeInactive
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


# Get Client Rewards

Gets the client rewards.

```ts
async getClientRewards(
  version: string,
  requestClientId: string,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientRewardsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The ID of the client. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of transaction.<br>Default: **StartDate** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of transaction.<br>Default: **today** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientRewardsResponse`](../../doc/models/get-client-rewards-response.md).

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await mClientController.getClientRewards(
    version,
    requestClientId,
    siteId,
    authorization,
    requestEndDate,
    requestLimit,
    requestOffset,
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


# Update Client Rewards

Earns or redeems rewards points for a given client, based on site settings. Cross regional rewards are not supported at this time.

```ts
async updateClientRewards(
  version: string,
  request: UpdateClientRewardsRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientRewardsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateClientRewardsRequest`](../../doc/models/update-client-rewards-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientRewardsResponse`](../../doc/models/get-client-rewards-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateClientRewardsRequest = {
  clientId: 'ClientId0',
  points: BigInt(10),
  action: 'Action6',
  source: 'Source6',
  sourceId: BigInt(112),
  actionDateTime: '2016-03-13T12:52:32.123Z',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.updateClientRewards(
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


# Get Clients

This endpoint requires staff user credentials. This endpoint supports pagination. See Pagination for a description of the Pagination information.

```ts
async getClients(
  version: string,
  siteId: string,
  authorization?: string,
  requestClientIDs?: string[],
  requestIncludeInactive?: boolean,
  requestIsProspect?: boolean,
  requestLastModifiedDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestSearchText?: string,
  requestUniqueIds?: bigint[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientIDs` | `string[] \| undefined` | Query, Optional | The requested client IDs.<br>Default: **all IDs** that the authenticated user’s access level allows.<br /><br>Note: You can fetch information for maximum 20 clients at once. |
| `requestIncludeInactive` | `boolean \| undefined` | Query, Optional | When `true`, indicates the results to include active and inactive clients.<br /><br>When `false`, indicates that only those clients who are marked as active should be returned.<br>Default: **false** |
| `requestIsProspect` | `boolean \| undefined` | Query, Optional | When `true`, filters the results to include only those clients marked as prospects for the business.<br /><br>When `false`, indicates that only those clients who are not marked prospects should be returned. |
| `requestLastModifiedDate` | `string \| undefined` | Query, Optional | Filters the results to include only the clients that have been modified on or after this date. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSearchText` | `string \| undefined` | Query, Optional | Text to use in the search. Can include FirstName, LastName, and Email. Note that user credentials must be provided. |
| `requestUniqueIds` | `bigint[] \| undefined` | Query, Optional | Filters results to clients with these `UniqueIDs`. This parameter cannot be used with `ClientIDs` or `SearchText`.<br>Default: **all UniqueIDs** that the authenticated user’s access level allows. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientsResponse`](../../doc/models/get-clients-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientIDs: string[] = [
  'request.clientIDs9',
  'request.clientIDs0',
  'request.clientIDs1'
];

const requestIncludeInactive = false;

const requestIsProspect = false;

const requestLastModifiedDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestSearchText = 'request.searchText0';

const requestUniqueIds: bigint[] = [
  BigInt(123),
  BigInt(124),
  BigInt(125)
];

try {
  const response = await mClientController.getClients(
    version,
    siteId,
    authorization,
    requestClientIDs,
    requestIncludeInactive,
    requestIsProspect,
    requestLastModifiedDate,
    requestLimit,
    requestOffset,
    requestSearchText,
    requestUniqueIds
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


# Get Client Schedule

This endpoint can be utilized to retrieve scheduled visits which is associated with the requested client.

```ts
async getClientSchedule(
  version: string,
  siteId: string,
  authorization?: string,
  requestClientAssociatedSitesOffset?: number,
  requestClientId?: string,
  requestCrossRegionalLookup?: boolean,
  requestEndDate?: string,
  requestIncludeWaitlistEntries?: boolean,
  requestLimit?: number,
  requestOffset?: number,
  requestStartDate?: string,
  requestUniqueClientId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientScheduleResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | The number of sites to skip when returning the site associated with a client. |
| `requestClientId` | `string \| undefined` | Query, Optional | The ID of the requested client. |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | When `true`, indicates that past and scheduled client visits across all sites in the region are returned.<br>When `false`, indicates that only visits at the current site are returned. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The date past which class visits are not returned.<br>Default is today’s date |
| `requestIncludeWaitlistEntries` | `boolean \| undefined` | Query, Optional | When `true`, waitlist entries are included in the response.<br>When `false`, waitlist entries are removed from the response.<br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The date before which class visits are not returned.<br>Default is the end date |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the requested client.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientScheduleResponse`](../../doc/models/get-client-schedule-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientAssociatedSitesOffset = 146;

const requestClientId = 'request.clientId2';

const requestCrossRegionalLookup = false;

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestIncludeWaitlistEntries = false;

const requestLimit = 62;

const requestOffset = 100;

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestUniqueClientId = BigInt(226);

try {
  const response = await mClientController.getClientSchedule(
    version,
    siteId,
    authorization,
    requestClientAssociatedSitesOffset,
    requestClientId,
    requestCrossRegionalLookup,
    requestEndDate,
    requestIncludeWaitlistEntries,
    requestLimit,
    requestOffset,
    requestStartDate,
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


# Get Client Services

Get pricing options that a client has purchased.

```ts
async getClientServices(
  version: string,
  siteId: string,
  authorization?: string,
  requestClassId?: number,
  requestClassScheduleID?: number[],
  requestClientAssociatedSitesOffset?: number,
  requestClientId?: string,
  requestClientIds?: string[],
  requestCrossRegionalLookup?: boolean,
  requestEndDate?: string,
  requestExcludeInactiveSites?: boolean,
  requestIgnoreCrossRegionalSiteLimit?: boolean,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestProgramIds?: number[],
  requestSessionTypeId?: number,
  requestShowActiveOnly?: boolean,
  requestStartDate?: string,
  requestUniqueClientId?: bigint,
  requestUniqueClientIds?: bigint[],
  requestUseActivateDate?: boolean,
  requestVisitCount?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientServicesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClassId` | `number \| undefined` | Query, Optional | Filters results to only those pricing options that can be used to pay for this class. |
| `requestClassScheduleID` | `number[] \| undefined` | Query, Optional | Filters results to pricing options which are associated with one of the ClassScheduleIDs |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | Used to retrieve a client’s pricing options from multiple sites within an organization when the client is associated with more than ten sites. To change which ten sites are searched, change this offset value. A value of 0 means that no sites are skipped and the first ten sites are returned. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that you must always have `CrossRegionalLookup` set to `true` to use this parameter.<br /><br>Default: **0**<br><br>For example, if a client is associated with 25 sites, you need to call `GetClientServices` three times, as follows:<br><br>* Use `GET CrossRegionalClientAssociations` to determine how many sites a client is associated with, which tells you how many additional calls you need to make.<br>* Either omit `ClientAssociatedSitesOffset` or set it to 0 to return the client’s services (pricing options) from sites 1-10.<br>* Set `ClientAssociatedSitesOffset` to 10 to return the client pricing options from sites 11-20<br>* Set `ClientAssociatedSitesOffset` to 20 to return the client pricing options from sites 21-25 |
| `requestClientId` | `string \| undefined` | Query, Optional | The ID of the client to query. The results are a list of pricing options that the client has purchased. Note that “service” and “pricing option” are synonymous in this section of the documentation. |
| `requestClientIds` | `string[] \| undefined` | Query, Optional | The IDs of the clients to query. The results are a list of pricing options that the clients have purchased.<br>ClientId parameter takes priority over ClientIds due to backward compatibility.<br>So if you want to use ClientIds, then ClientId needs to be empty.<br>Either of ClientId or ClientIds need to be specified |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | Used to retrieve a client’s pricing options from multiple sites within an organization. When included and set to `true`, it searches a maximum of ten sites with which this client is associated. When a client is associated with more than ten sites, use `ClientAssociatedSitesOffset` as many times as needed to search the additional sites with which the client is associated. You can use the `CrossRegionalClientAssociations` value from `GET CrossRegionalClientAssociations` to determine how many sites the client is associated with. Note that a `SiteID` is returned and populated in the `ClientServices` response when `CrossRegionalLookup` is set to `true`.<br>Default: **false** |
| `requestEndDate` | `string \| undefined` | Query, Optional | Filters results to pricing options that are purchased on or before this date.<br>Default: **today’s date** |
| `requestExcludeInactiveSites` | `boolean \| undefined` | Query, Optional | When this flag is set to `true`, will exclude inactive sites from the response.<br>Default: **false** |
| `requestIgnoreCrossRegionalSiteLimit` | `boolean \| undefined` | Query, Optional | Used to specify if the number of cross regional sites used to search for client’s pricing options should be ignored.<br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | Filters results to pricing options that can be used at the listed location IDs. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | Filters results to pricing options that belong to one of the given program IDs. |
| `requestSessionTypeId` | `number \| undefined` | Query, Optional | Filters results to pricing options that will pay for the given session type ID. Use this to find pricing options that will pay for a specific appointment type. |
| `requestShowActiveOnly` | `boolean \| undefined` | Query, Optional | When `true`, includes active services only.<br>Default: **false** |
| `requestStartDate` | `string \| undefined` | Query, Optional | Filters results to pricing options that are purchased on or after this date.<br>Default: **today’s date** |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the client to query. Note that UniqueClientId takes precedence over ClientId. |
| `requestUniqueClientIds` | `bigint[] \| undefined` | Query, Optional | The Unique IDs of the clients to query. Note that UniqueClientIds collection takes precedence over ClientIds collection. |
| `requestUseActivateDate` | `boolean \| undefined` | Query, Optional | When this flag is set to `true`, the date filtering will use activate date to filter the pricing options.<br>When this flag is set to `false`, the date filtering will use purchase date to filter the pricing options.<br>Default: **false** |
| `requestVisitCount` | `number \| undefined` | Query, Optional | A filter on the minimum number of visits a service can pay for. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientServicesResponse`](../../doc/models/get-client-services-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClassId = 206;

const requestClassScheduleID: number[] = [
  118,
  119
];

const requestClientAssociatedSitesOffset = 146;

const requestClientId = 'request.clientId2';

const requestClientIds: string[] = [
  'request.clientIds9',
  'request.clientIds0',
  'request.clientIds1'
];

const requestCrossRegionalLookup = false;

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestExcludeInactiveSites = false;

const requestIgnoreCrossRegionalSiteLimit = false;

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

const requestSessionTypeId = 100;

const requestShowActiveOnly = false;

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestUniqueClientId = BigInt(226);

const requestUniqueClientIds: bigint[] = [
  BigInt(219),
  BigInt(220)
];

const requestUseActivateDate = false;

const requestVisitCount = 18;

try {
  const response = await mClientController.getClientServices(
    version,
    siteId,
    authorization,
    requestClassId,
    requestClassScheduleID,
    requestClientAssociatedSitesOffset,
    requestClientId,
    requestClientIds,
    requestCrossRegionalLookup,
    requestEndDate,
    requestExcludeInactiveSites,
    requestIgnoreCrossRegionalSiteLimit,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestProgramIds,
    requestSessionTypeId,
    requestShowActiveOnly,
    requestStartDate,
    requestUniqueClientId,
    requestUniqueClientIds,
    requestUseActivateDate,
    requestVisitCount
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


# Get Client Visits

Gets the Client Visits for a specific client.

```ts
async getClientVisits(
  version: string,
  siteId: string,
  authorization?: string,
  requestClientAssociatedSitesOffset?: number,
  requestClientId?: string,
  requestCrossRegionalLookup?: boolean,
  requestEndDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestStartDate?: string,
  requestUniqueClientId?: bigint,
  requestUnpaidsOnly?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClientVisitsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientAssociatedSitesOffset` | `number \| undefined` | Query, Optional | The number of sites to skip when returning the site associated with a client. |
| `requestClientId` | `string \| undefined` | Query, Optional | The ID of the requested client. |
| `requestCrossRegionalLookup` | `boolean \| undefined` | Query, Optional | When `true`, indicates that past and scheduled client visits across all sites in the region are returned.<br /><br>When `false`, indicates that only visits at the current site are returned. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The date past which class visits are not returned.<br>Default: **today's date** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The date before which class visits are not returned.<br>Default: **the end date** |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the requested client.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. |
| `requestUnpaidsOnly` | `boolean \| undefined` | Query, Optional | When `true`, indicates that only visits that have not been paid for are returned.<br /><br>When `false`, indicates that all visits are returned, regardless of whether they have been paid for.<br /><br>Default: **false** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClientVisitsResponse`](../../doc/models/get-client-visits-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientAssociatedSitesOffset = 146;

const requestClientId = 'request.clientId2';

const requestCrossRegionalLookup = false;

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestUniqueClientId = BigInt(226);

const requestUnpaidsOnly = false;

try {
  const response = await mClientController.getClientVisits(
    version,
    siteId,
    authorization,
    requestClientAssociatedSitesOffset,
    requestClientId,
    requestCrossRegionalLookup,
    requestEndDate,
    requestLimit,
    requestOffset,
    requestStartDate,
    requestUniqueClientId,
    requestUnpaidsOnly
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


# Get Contact Logs

This endpoint contains a variety of filters that can return not just all contact logs, but also system-generated contact logs, contact logs assigned to specific staff members, and contact logs of specific types or subtypes.

```ts
async getContactLogs(
  version: string,
  requestClientId: string,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestShowSystemGenerated?: boolean,
  requestStaffIds?: bigint[],
  requestStartDate?: string,
  requestSubtypeIds?: number[],
  requestTypeIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetContactLogsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The ID of the client whose contact logs are being requested. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | Filters the results to contact logs created before this date.<br /><br>Default: **the start date** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestShowSystemGenerated` | `boolean \| undefined` | Query, Optional | When `true`, system-generated contact logs are returned in the results.<br /><br>Default: **false** |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | Filters the results to return contact logs assigned to one or more staff IDs. |
| `requestStartDate` | `string \| undefined` | Query, Optional | Filters the results to contact logs created on or after this date.<br /><br>Default: **the current date** |
| `requestSubtypeIds` | `number[] \| undefined` | Query, Optional | Filters the results to contact logs assigned one or more of these subtype IDs. |
| `requestTypeIds` | `number[] \| undefined` | Query, Optional | Filters the results to contact logs assigned one or more of these type IDs. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetContactLogsResponse`](../../doc/models/get-contact-logs-response.md).

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestShowSystemGenerated = false;

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestSubtypeIds: number[] = [
  141
];

const requestTypeIds: number[] = [
  63
];

try {
  const response = await mClientController.getContactLogs(
    version,
    requestClientId,
    siteId,
    authorization,
    requestEndDate,
    requestLimit,
    requestOffset,
    requestShowSystemGenerated,
    requestStaffIds,
    requestStartDate,
    requestSubtypeIds,
    requestTypeIds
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


# Get Contact Log Types

This endpoint contains a variety of filters that can return not just all contact logs, but also system-generated contact logs, contact logs assigned to specific staff members, and contact logs of specific types or subtypes.

```ts
async getContactLogTypes(
  version: string,
  siteId: string,
  authorization?: string,
  requestContactLogTypeId?: number,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetContactLogTypesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestContactLogTypeId` | `number \| undefined` | Query, Optional | The requested ContactLogType ID.<br>Default: **all** IDs that the authenticated user’s access level allows. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetContactLogTypesResponse`](../../doc/models/get-contact-log-types-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestContactLogTypeId = 24;

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await mClientController.getContactLogTypes(
    version,
    siteId,
    authorization,
    requestContactLogTypeId,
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


# Get Cross Regional Client Associations

Returns a list of sites that a particular client ID (also referred to as an RSSID) or a client email address is associated with in a cross-regional organization. Either the `ClientID` or `Email` parameter is required. If both are provided, the `ClientID` is used.

Use this endpoint to retrieve information for other Public API endpoints, about the same client at multiple sites within an organization. To use this endpoint, your developer account must have been granted permission to the site's entire organization.

Note that this endpoint does not work on the Developer Sandbox site, as it is not set up for cross-regional use cases.

```ts
async getCrossRegionalClientAssociations(
  version: string,
  siteId: string,
  authorization?: string,
  requestClientId?: string,
  requestEmail?: string,
  requestExcludeInactiveSites?: boolean,
  requestFirstName?: string,
  requestLastName?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestUniqueClientId?: bigint,
  requestV2?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetCrossRegionalClientAssociationsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClientId` | `string \| undefined` | Query, Optional | Looks up the cross regional associations by the client’s ID. |
| `requestEmail` | `string \| undefined` | Query, Optional | Looks up the cross regional associations by the client’s email address. |
| `requestExcludeInactiveSites` | `boolean \| undefined` | Query, Optional | Used to exclude inactive and deleted sites from the results.<br>When this flag is set to `true`, client profiles associated with inactive and deleted sites are not getting returned.<br>When this flag is set to `false`,client profiles associated with inactive and deleted sites are getting returned.<br>Default: **true** |
| `requestFirstName` | `string \| undefined` | Query, Optional | First name (used for email queries) |
| `requestLastName` | `string \| undefined` | Query, Optional | Last name (used for email queries) |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | Looks up the cross regional associations by the unique client’s ID.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId' OR the 'Email'.<br>'UniqueClientId' takes precedence when provided. If not, but both 'ClientId' and 'Email' are provided, 'ClientId' is used by default. |
| `requestV2` | `boolean \| undefined` | Query, Optional | Use newer method |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetCrossRegionalClientAssociationsResponse`](../../doc/models/get-cross-regional-client-associations-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClientId = 'request.clientId2';

const requestEmail = 'request.email4';

const requestExcludeInactiveSites = false;

const requestFirstName = 'request.firstName8';

const requestLastName = 'request.lastName8';

const requestLimit = 62;

const requestOffset = 100;

const requestUniqueClientId = BigInt(226);

const requestV2 = false;

try {
  const response = await mClientController.getCrossRegionalClientAssociations(
    version,
    siteId,
    authorization,
    requestClientId,
    requestEmail,
    requestExcludeInactiveSites,
    requestFirstName,
    requestLastName,
    requestLimit,
    requestOffset,
    requestUniqueClientId,
    requestV2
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


# Get Custom Client Fields

Get a site's configured custom client fields.

```ts
async getCustomClientFields(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetCustomClientFieldsResponse>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetCustomClientFieldsResponse`](../../doc/models/get-custom-client-fields-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await mClientController.getCustomClientFields(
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


# Get Required Client Fields

Gets the list of fields that a new client has to fill out in business mode, specifically for the sign-up process. `AddClient` and `UpdateClient` validate against these fields.

This endpoint has no query parameters.

```ts
async getRequiredClientFields(
  version: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetRequiredClientFieldsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetRequiredClientFieldsResponse`](../../doc/models/get-required-client-fields-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.getRequiredClientFields(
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


# Add Arrival

Marks a client as arrived for a specified location. A staff user token must be included with staff assigned the LaunchSignInScreen permission.

When used on a site that is part of a region, the following additional logic will apply:

* When a client exists within the region but not at the studio where the arrival is being logged, a local client record will be automatically created.
* If the local client does not have an applicable local membership or pricing option, a membership or pricing option will be automatically used if it exists elsewhere within the region.

```ts
async addArrival(
  version: string,
  request: AddArrivalRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddArrivalResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddArrivalRequest`](../../doc/models/add-arrival-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddArrivalResponse`](../../doc/models/add-arrival-response.md).

## Example Usage

```ts
const version = '6';

const request: AddArrivalRequest = {
  clientId: 'ClientId0',
  locationId: 238,
  arrivalTypeId: 120,
  leadChannelId: 216,
  test: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.addArrival(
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


# Add Client

Starting the week of May 11th, 2020 all versions of the Public API will no longer allow duplicate clients to be created. This applies to both adding a client and updating a client record. A duplicate client is created when two profiles have the same first name, last name and email.<br />
Creates a new client record at the specified business.Passing a User Token as Authorization will create a client and respect Business Mode required fields.Omitting the token will create a client and respect Consumer Mode required fi elds. To make sure you are collecting all required pieces of information, first run GetRequired ClientFields.<br />
If you have purchased an Ultimate tier then this endpoint will automatically start showing new opportunity on Sales Pipeline.

```ts
async addClient(
  version: string,
  request: AddClientRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddClientResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddClientRequest`](../../doc/models/add-client-request.md) | Body, Required | The `FirstName` and `LastName` parameters are always required in this request.<br>All other parameters are optional, but note that any of the optional parameters could be required by a particular business,<br>depending on how the business has configured the site settings. If `GetRequiredClientFields` returns `EmergContact` in the list of required fields,<br>then all emergency contact parameters are required, which includes `EmergencyContactInfoEmail`, `EmergencyContactInfoName`, `EmergencyContactInfoPhone`, and `EmergencyContactInfoRelationship`. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddClientResponse`](../../doc/models/add-client-response.md).

## Example Usage

```ts
const version = '6';

const request: AddClientRequest = {
  firstName: 'FirstName8',
  lastName: 'LastName8',
  accountBalance: 60.74,
  action: Action1Enum.Added,
  active: false,
  addressLine1: 'AddressLine12',
  addressLine2: 'AddressLine26',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.addClient(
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


# Add Client Direct Debit Info

This endpoint adds direct debit info to a client’s account. This endpoint requires staff user credentials.

```ts
async addClientDirectDebitInfo(
  version: string,
  request: AddClientDirectDebitInfoRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddClientDirectDebitInfoResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddClientDirectDebitInfoRequest`](../../doc/models/add-client-direct-debit-info-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddClientDirectDebitInfoResponse`](../../doc/models/add-client-direct-debit-info-response.md).

## Example Usage

```ts
const version = '6';

const request: AddClientDirectDebitInfoRequest = {
  test: false,
  clientId: 'ClientId0',
  nameOnAccount: 'NameOnAccount0',
  routingNumber: 'RoutingNumber6',
  accountNumber: 'AccountNumber0',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.addClientDirectDebitInfo(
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


# Add Formula Note

This endpoint adds a formula note for a specified client or specified client appointment. A staff user token must be included with staff assigned permission to view client profile or have both ViewAppointmentDetails and ModifyAppointment permissions.

```ts
async addFormulaNote(
  version: string,
  request: AddFormulaNoteRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FormulaNoteResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddFormulaNoteRequest`](../../doc/models/add-formula-note-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FormulaNoteResponse`](../../doc/models/formula-note-response.md).

## Example Usage

```ts
const version = '6';

const request: AddFormulaNoteRequest = {
  clientId: 'ClientId0',
  note: 'Note6',
  appointmentId: BigInt(246),
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.addFormulaNote(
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


# Add Contact Log

Add a contact log to a client's account.

```ts
async addContactLog(
  version: string,
  request: AddContactLogRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ContactLog>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddContactLogRequest`](../../doc/models/add-contact-log-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ContactLog`](../../doc/models/contact-log.md).

## Example Usage

```ts
const version = '6';

const request: AddContactLogRequest = {
  clientId: 'ClientId0',
  contactMethod: 'ContactMethod0',
  assignedToStaffId: BigInt(202),
  text: 'Text8',
  followupByDate: '2016-03-13T12:52:32.123Z',
  contactName: 'ContactName6',
  isComplete: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.addContactLog(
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


# Merge Client

This endpoint helps to merge clients.

```ts
async mergeClient(
  version: string,
  request: MergeClientsRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`MergeClientsRequest`](../../doc/models/merge-clients-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: MergeClientsRequest = {
  sourceClientId: BigInt(120),
  targetClientId: BigInt(110),
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.mergeClient(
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


# Send Auto Email

This endpoint requires staff user credentials.

```ts
async sendAutoEmail(
  version: string,
  request: SendAutoEmailRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`SendAutoEmailRequest`](../../doc/models/send-auto-email-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: SendAutoEmailRequest = {
  clientId: 'ClientId0',
  emailType: 'EmailType4',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.sendAutoEmail(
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


# Send Password Reset Email

Send a password reset email to a client.

```ts
async sendPasswordResetEmail(
  version: string,
  request: SendPasswordResetEmailRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`SendPasswordResetEmailRequest`](../../doc/models/send-password-reset-email-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const request: SendPasswordResetEmailRequest = {
  userEmail: 'UserEmail2',
  userFirstName: 'UserFirstName2',
  userLastName: 'UserLastName8',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.sendPasswordResetEmail(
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


# Suspend Contract

Suspend client contract

```ts
async suspendContract(
  version: string,
  request: SuspendContractRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SuspendContractResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`SuspendContractRequest`](../../doc/models/suspend-contract-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SuspendContractResponse`](../../doc/models/suspend-contract-response.md).

## Example Usage

```ts
const version = '6';

const request: SuspendContractRequest = {
  clientId: 'ClientId0',
  clientContractId: 118,
  suspensionType: 'SuspensionType0',
  suspensionStart: '2016-03-13T12:52:32.123Z',
  duration: 224,
  durationUnit: 102,
  openEnded: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.suspendContract(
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


# Terminate Contract

This endpoint terminates a client contract. This endpoint requires staff user credentials with TerminateClientContract permission.

```ts
async terminateContract(
  version: string,
  request: TerminateContractRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TerminateContractResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`TerminateContractRequest`](../../doc/models/terminate-contract-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TerminateContractResponse`](../../doc/models/terminate-contract-response.md).

## Example Usage

```ts
const version = '6';

const request: TerminateContractRequest = {
  clientId: 'ClientId0',
  clientContractId: 118,
  terminationDate: '2016-03-13T12:52:32.123Z',
  terminationCode: 'TerminationCode0',
  terminationComments: 'TerminationComments8',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.terminateContract(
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


# Update Client

Starting the week of May 11th, 2020 all versions of the Public API will no longer allow duplicate clients to be created. This applies to both adding a client and updating a client record. A duplicate client is created when two profiles have the same first name, last name and email.<br />
Updates an existing client for a specific subscriber.Passing a User Token as Authorization respects Business Mode required fields.Omitting the token respects Consumer Mode required fields.To make sure you are collecting all required pieces of information, first run GetRequiredClientFields.
<br />.
Use this endpoint as follows:

* If you need to update the `ReferredBy` parameter, use this endpoint after calling `GET ClientReferralTypes`.
* When updating a client's home location, use after calling `GET Locations`.
* If you are updating a client's stored credit card, use after calling `GET AcceptedCardTypes` so that you can make sure the card is a type that is accepted at the subscriber.
* If this endpoint is used on a cross-regional site, passing in a client's RSSID and email address creates a cross-regional link. This means that the client is created in cross-regional sites where the client does not exist and `GET CrossRegionalClientAssociations` returns all appropriate cross-regional sites.
* When `CrossRegionalUpdate` is omitted or set to `true`, the client's updated information is propagated to all of the region's sites. If `CrossRegionalUpdate` is set to `false`, only the local client is updated.
* Important: Starting in June 2025, the fields RSSID, Prefix, Name, Email, Birthday, Phone, and Address will automatically update cross-regionally when changed, regardless of the CrossRegionalUpdate setting. The update is rolling out on a per customer basis and is expected to complete to all customers by September 2025.

Note that the following items cannot be updated for a cross-regional client:

* `ClientIndexes`
* `ClientRelationships`
* `CustomClientFields`
* `SalesReps`
* `SendAccountEmails`
* `SendAccountTexts`
* `SendPromotionalEmails`
* `SendPromotionalTexts`
* `SendScheduleEmails`
* `SendScheduleTexts`
* `Gender` (for site custom values)

Custom client Gender options can only be created with non-cross-regional requests.

If you have purchased an Ultimate tier then this endpoint will automatically start showing a new opportunity on Sales Pipeline.It will create a new opportunity if the current request modify the contact as follows::

* You need to update the `IsProspect` parameter, to `true`.
* You need to update the `ProspectStage`.`Description parameter`, to `New Lead`.<br />

Updates made to any inactive clients will automatically reactivate the client unless the `Acive` property is explicitly set to `false` in the request body.

```ts
async updateClient(
  version: string,
  request: UpdateClientRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateClientResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateClientRequest`](../../doc/models/update-client-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateClientResponse`](../../doc/models/update-client-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateClientRequest = {
  client: {
    suspensionInfo: {
      bookingSuspended: false,
      suspensionStartDate: 'SuspensionStartDate8',
      suspensionEndDate: 'SuspensionEndDate2',
    },
    appointmentGenderPreference: AppointmentGenderPreference1Enum.None,
    birthDate: '2016-03-13T12:52:32.123Z',
    country: 'Country8',
    creationDate: '2016-03-13T12:52:32.123Z',
  },
  test: false,
  crossRegionalUpdate: false,
  newId: 'NewId2',
  leadChannelId: 216,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.updateClient(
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


# Update Client Contract Autopays

This endpoint can be used to update the amount and/or the item of a client’s autopay schedule.

```ts
async updateClientContractAutopays(
  version: string,
  request: UpdateClientContractAutopaysRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Contract>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateClientContractAutopaysRequest`](../../doc/models/update-client-contract-autopays-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Contract`](../../doc/models/contract.md).

## Example Usage

```ts
const version = '6';

const request: UpdateClientContractAutopaysRequest = {
  clientContractId: 118,
  autopayStartDate: '2016-03-13T12:52:32.123Z',
  autopayEndDate: '2016-03-13T12:52:32.123Z',
  productId: 136,
  replaceWithProductId: 56,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.updateClientContractAutopays(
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


# Update Client Service

Updates the active date and/or expiration date of a client pricing option. This request requires staff user credentials. If the active date is modified, the expiration date is also modified accordingly. If the expiration date is modified, the active date is unchanged.

```ts
async updateClientService(
  version: string,
  request: UpdateClientServiceRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateClientServiceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateClientServiceRequest`](../../doc/models/update-client-service-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateClientServiceResponse`](../../doc/models/update-client-service-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateClientServiceRequest = {
  serviceId: 130,
  activeDate: '2016-03-13T12:52:32.123Z',
  expirationDate: '2016-03-13T12:52:32.123Z',
  count: 242,
  test: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.updateClientService(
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


# Update Client Visit

Updates the status of the specified visit.

```ts
async updateClientVisit(
  version: string,
  request: UpdateClientVisitRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateClientVisitResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateClientVisitRequest`](../../doc/models/update-client-visit-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateClientVisitResponse`](../../doc/models/update-client-visit-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateClientVisitRequest = {
  visitId: 92,
  makeup: false,
  signedIn: false,
  clientServiceId: 244,
  execute: 'Execute2',
  test: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.updateClientVisit(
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


# Update Contact Log

Update a contact log on a client's account.

```ts
async updateContactLog(
  version: string,
  request: UpdateContactLogRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ContactLog>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateContactLogRequest`](../../doc/models/update-contact-log-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ContactLog`](../../doc/models/contact-log.md).

## Example Usage

```ts
const version = '6';

const request: UpdateContactLogRequest = {
  id: 178,
  test: false,
  assignedToStaffId: BigInt(202),
  text: 'Text8',
  contactName: 'ContactName6',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.updateContactLog(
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


# Upload Client Document

Uploads a document file for a specific client. Returns a string representation of the image byte array. The maximum size file that can be uploaded is **4MB**.

```ts
async uploadClientDocument(
  version: string,
  request: UploadClientDocumentRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UploadClientDocumentResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UploadClientDocumentRequest`](../../doc/models/upload-client-document-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UploadClientDocumentResponse`](../../doc/models/upload-client-document-response.md).

## Example Usage

```ts
const version = '6';

const request: UploadClientDocumentRequest = {
  clientId: 'ClientId0',
  file: {
    fileName: 'FileName6',
    mediaType: 'MediaType6',
    buffer: 'Buffer8',
  },
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.uploadClientDocument(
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


# Upload Client Photo

Uploads a client’s profile photo. The maximum file size is 4 MB and acceptable file types are:

* bmp
* jpeg
* gif
* tiff
* png

```ts
async uploadClientPhoto(
  version: string,
  request: UploadClientPhotoRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UploadClientPhotoResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UploadClientPhotoRequest`](../../doc/models/upload-client-photo-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UploadClientPhotoResponse`](../../doc/models/upload-client-photo-response.md).

## Example Usage

```ts
const version = '6';

const request: UploadClientPhotoRequest = {
  bytes: 'Bytes6',
  clientId: 'ClientId0',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await mClientController.uploadClientPhoto(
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


# Delete Client Formula Note

This endpoint deletes an existing formula note. A staff user token must be included with staff assigned permission to view client profile or have both ViewAppointmentDetails and ModifyAppointment permissions.

```ts
async deleteClientFormulaNote(
  version: string,
  requestClientId: string,
  requestFormulaNoteId: bigint,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The client ID of the client whose formula note needs to be deleted. |
| `requestFormulaNoteId` | `bigint` | Query, Required | The formula note ID for the note to be deleted. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const requestFormulaNoteId = BigInt(72);

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

try {
  const response = await mClientController.deleteClientFormulaNote(
    version,
    requestClientId,
    requestFormulaNoteId,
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


# Delete Contact Log

This endpoint deletes contactlog of client. This endpoint requires staff user credentials.

```ts
async deleteContactLog(
  version: string,
  requestClientId: string,
  requestContactLogId: bigint,
  siteId: string,
  authorization?: string,
  requestTest?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClientId` | `string` | Query, Required | The client ID of the client whose Contact Log is being deleted. |
| `requestContactLogId` | `bigint` | Query, Required | The Contact Log ID. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestTest` | `boolean \| undefined` | Query, Optional | When `true`, indicates that this is a test request and no data is inserted into the subscriber’s database.<br>When `false`, the database is updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const version = '6';

const requestClientId = 'request.clientId2';

const requestContactLogId = BigInt(90);

const siteId = '-99';

const authorization = 'authorization6';

const requestTest = false;

try {
  const response = await mClientController.deleteContactLog(
    version,
    requestClientId,
    requestContactLogId,
    siteId,
    authorization,
    requestTest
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

