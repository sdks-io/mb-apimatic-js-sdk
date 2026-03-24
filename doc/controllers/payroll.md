# Payroll

```ts
const payrollController = new PayrollController(client);
```

## Class Name

`PayrollController`

## Methods

* [Get Commissions](../../doc/controllers/payroll.md#get-commissions)
* [Get Scheduled Service Earnings](../../doc/controllers/payroll.md#get-scheduled-service-earnings)
* [Get Time Cards](../../doc/controllers/payroll.md#get-time-cards)
* [Get Tips](../../doc/controllers/payroll.md#get-tips)


# Get Commissions

A staff authorization token is not required for this endpoint, but if one is passed, its permissions are honored. Depending on the access permissions configured for the staff member whose token is passed,
the endpoint returns either only the payroll information for that staff member or it returns the payroll information for all staff members.

```ts
async getCommissions(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDateTime?: string,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestStaffId?: bigint,
  requestStartDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetCommissionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `string \| undefined` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `string \| undefined` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetCommissionsResponse`](../../doc/models/get-commissions-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDateTime = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestStaffId = BigInt(180);

const requestStartDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await payrollController.getCommissions(
    version,
    siteId,
    authorization,
    requestEndDateTime,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestStaffId,
    requestStartDateTime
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


# Get Scheduled Service Earnings

A staff authorization token is not required for this endpoint, but if one is passed, its permissions are honored. Depending on the access permissions configured for the staff member whose token is passed, the endpoint returns either only the payroll information for that staff member or it returns the payroll information for all staff members.

Note that if a staff member is not paid for a class, earnings of zero are returned by this endpoint.

Note that this endpoint calculates both bonus and no-reg rates for assistants.These rates are not supported by the Payroll report in the web interface.

Note that this endpoint returns both the teacher’s adjusted rate and the assistant’s pay rate when the assistant is paid by the teacher.The Payroll report in the web interface only returns the teacher’s adjusted rate.

```ts
async getScheduledServiceEarnings(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDateTime?: string,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestScheduledServiceId?: bigint,
  requestScheduledServiceType?: string,
  requestStaffId?: bigint,
  requestStartDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetScheduledServiceEarningsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `string \| undefined` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestScheduledServiceId` | `bigint \| undefined` | Query, Optional | Filters the results to a single scheduled service. This parameter must be used with a single ScheduledServiceType. |
| `requestScheduledServiceType` | `string \| undefined` | Query, Optional | Filters the results to schedule service earnings for specific types of services. Possible values:<br><br>* Class<br>* Appointment |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `string \| undefined` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetScheduledServiceEarningsResponse`](../../doc/models/get-scheduled-service-earnings-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDateTime = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestScheduledServiceId = BigInt(216);

const requestScheduledServiceType = 'request.scheduledServiceType6';

const requestStaffId = BigInt(180);

const requestStartDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await payrollController.getScheduledServiceEarnings(
    version,
    siteId,
    authorization,
    requestEndDateTime,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestScheduledServiceId,
    requestScheduledServiceType,
    requestStaffId,
    requestStartDateTime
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


# Get Time Cards

This endpoint returns information for all locations. The **View reports for all locations permission **is not supported for staff auth tokens.

```ts
async getTimeCards(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDateTime?: string,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestStaffId?: bigint,
  requestStartDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetTimeCardsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `string \| undefined` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `string \| undefined` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetTimeCardsResponse`](../../doc/models/get-time-cards-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDateTime = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestStaffId = BigInt(180);

const requestStartDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await payrollController.getTimeCards(
    version,
    siteId,
    authorization,
    requestEndDateTime,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestStaffId,
    requestStartDateTime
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


# Get Tips

A staff authorization token is not required for this endpoint, but if one is passed, its permissions are honored. Depending on the access permissions configured for the staff member whose token is passed,
the endpoint returns either only the payroll information for that staff member or it returns the payroll information for all staff members.
This endpoint returns information for all locations.The** View reports for all locations **permission is not supported for staff auth tokens.

```ts
async getTips(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDateTime?: string,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestStaffId?: bigint,
  requestStartDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetTipsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDateTime` | `string \| undefined` | Query, Optional | The end of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br /><br>Default: **Today’s date**<br><br>* If you do not supply an `EndDateTime`, the data returns for the period from the `StartDateTime` that you supply to today’s date.<br>* If you do not supply an `EndDateTime` or a `StartDateTime`, data returns for the seven days prior to today’s date. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | A LocationId that you want to retrieve payroll information for. If you do not supply a `LocationId`, data from all locations is returned. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | A list of staff IDs that you want to retrieve payroll information for. If you do not supply a `StaffId`, all active staff members return, ordered by staff ID. |
| `requestStartDateTime` | `string \| undefined` | Query, Optional | The beginning of the date range for the payroll information to be returned. The maximum allowed date range is 14 days.<br><br>* If you do not supply a `StartDateTime`, data returns for the seven days prior to the `EndDateTime` that you supply.<br>* If you do not supply either a `StartDateTime` or an `EndDateTime`, the data returns for seven days prior to today’s date. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetTipsResponse`](../../doc/models/get-tips-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDateTime = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestStaffId = BigInt(180);

const requestStartDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await payrollController.getTips(
    version,
    siteId,
    authorization,
    requestEndDateTime,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestStaffId,
    requestStartDateTime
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

