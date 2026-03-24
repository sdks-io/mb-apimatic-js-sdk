# Appointment

```ts
const appointmentController = new AppointmentController(client);
```

## Class Name

`AppointmentController`

## Methods

* [Get Active Session Times](../../doc/controllers/appointment.md#get-active-session-times)
* [Get Add Ons](../../doc/controllers/appointment.md#get-add-ons)
* [Get Appointment Options](../../doc/controllers/appointment.md#get-appointment-options)
* [Get Available Dates](../../doc/controllers/appointment.md#get-available-dates)
* [Get Bookable Items](../../doc/controllers/appointment.md#get-bookable-items)
* [Get Schedule Items](../../doc/controllers/appointment.md#get-schedule-items)
* [Get Staff Appointments](../../doc/controllers/appointment.md#get-staff-appointments)
* [Get Unavailabilities](../../doc/controllers/appointment.md#get-unavailabilities)
* [Add Appointment](../../doc/controllers/appointment.md#add-appointment)
* [Add Appointment Add On](../../doc/controllers/appointment.md#add-appointment-add-on)
* [Add Multiple Appointments](../../doc/controllers/appointment.md#add-multiple-appointments)
* [Update Availability](../../doc/controllers/appointment.md#update-availability)
* [Add Availabilities](../../doc/controllers/appointment.md#add-availabilities)
* [Update Appointment](../../doc/controllers/appointment.md#update-appointment)
* [Remove from Waitlist](../../doc/controllers/appointment.md#remove-from-waitlist)
* [Delete Availability](../../doc/controllers/appointment.md#delete-availability)
* [Delete Appointment Add On](../../doc/controllers/appointment.md#delete-appointment-add-on)


# Get Active Session Times

This is not appointment availability but rather the active business hours for studios and which increments services can be booked at. See BookableItems for appointment availability.

```ts
async getActiveSessionTimes(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndTime?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestScheduleType?: RequestScheduleTypeEnum,
  requestSessionTypeIds?: number[],
  requestStartTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetActiveSessionTimesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndTime` | `string \| undefined` | Query, Optional | Filters results to times that end on or before this time on the current date. Any date provided is ignored..<br><br />Default: **23:59:59** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestScheduleType` | [`RequestScheduleTypeEnum \| undefined`](../../doc/models/request-schedule-type-enum.md) | Query, Optional | Filters on the provided the schedule type. Either `SessionTypeIds` or `ScheduleType` must be provided. |
| `requestSessionTypeIds` | `number[] \| undefined` | Query, Optional | Filters on the provided session type IDs. Either `SessionTypeIds` or `ScheduleType` must be provided. |
| `requestStartTime` | `string \| undefined` | Query, Optional | Filters results to times that start on or after this time on the current date. Any date provided is ignored.<br><br />Default: **00:00:00** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetActiveSessionTimesResponse`](../../doc/models/get-active-session-times-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndTime = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestScheduleType = RequestScheduleTypeEnum.Resource;

const requestSessionTypeIds: number[] = [
  228,
  229
];

const requestStartTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await appointmentController.getActiveSessionTimes(
    version,
    siteId,
    authorization,
    requestEndTime,
    requestLimit,
    requestOffset,
    requestScheduleType,
    requestSessionTypeIds,
    requestStartTime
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


# Get Add Ons

Get active appointment add-ons.

```ts
async getAddOns(
  version: string,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestStaffId?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetAddOnsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffId` | `number \| undefined` | Query, Optional | Filter to add-ons only performed by this staff member. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetAddOnsResponse`](../../doc/models/get-add-ons-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestLimit = 62;

const requestOffset = 100;

const requestStaffId = 180;

try {
  const response = await appointmentController.getAddOns(
    version,
    siteId,
    authorization,
    requestLimit,
    requestOffset,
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


# Get Appointment Options

This endpoint has no query parameters.

```ts
async getAppointmentOptions(
  version: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetAppointmentOptionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetAppointmentOptionsResponse`](../../doc/models/get-appointment-options-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.getAppointmentOptions(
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


# Get Available Dates

Returns a list of dates to narrow down staff availability when booking. Dates are those which staff are scheduled to work and do not guarantee booking availabilities. After this call is made, use GET BookableItems to retrieve availabilities for specific dates before booking.

```ts
async getAvailableDates(
  version: string,
  requestSessionTypeId: number,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestLocationId?: number,
  requestStaffId?: bigint,
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetAvailableDatesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestSessionTypeId` | `number` | Query, Required | required requested session type ID. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of the requested date range.<br><br />Default: **StartDate** |
| `requestLocationId` | `number \| undefined` | Query, Optional | optional requested location ID. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | optional requested staff ID. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of the requested date range. If omitted, the default is used.<br><br />Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetAvailableDatesResponse`](../../doc/models/get-available-dates-response.md).

## Example Usage

```ts
const version = '6';

const requestSessionTypeId = 100;

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLocationId = 90;

const requestStaffId = BigInt(180);

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await appointmentController.getAvailableDates(
    version,
    requestSessionTypeId,
    siteId,
    authorization,
    requestEndDate,
    requestLocationId,
    requestStaffId,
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


# Get Bookable Items

Returns a list of availabilities with the information needed to book appointments. Availabilities include information such as the location and its amenities, staff members, programs, and session types. Recommended to use with GET AvailableDates to see what dates the staff is scheduled to work and narrow down the dates searched. Recommended to use with GET ActiveSessionTimes to see which increments each business allows for booking appointments.
Notes:

- With a wider range of dates, this call may take longer to return results.
- With a higher number of request.sessionTypeIds, this call may take longer to return results.

```ts
async getBookableItems(
  version: string,
  requestSessionTypeIds: number[],
  siteId: string,
  authorization?: string,
  requestAppointmentId?: bigint,
  requestEndDate?: string,
  requestIgnoreDefaultSessionLength?: boolean,
  requestIncludeResourceAvailability?: boolean,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestStaffIds?: bigint[],
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetBookableItemsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestSessionTypeIds` | `number[]` | Query, Required | A list of the requested session type IDs. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestAppointmentId` | `bigint \| undefined` | Query, Optional | If provided, filters out the appointment with this ID. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of the requested date range.<br><br />Default: **StartDate** |
| `requestIgnoreDefaultSessionLength` | `boolean \| undefined` | Query, Optional | When `true`, availabilities that are non-default return, for example, a 30-minute availability with a 60-minute default session length.<br /><br>When `false`, only availabilities that have the default session length return. |
| `requestIncludeResourceAvailability` | `boolean \| undefined` | Query, Optional | When `true`, resource availabilities for the session type are returned.<br /><br>When `false`, resource availabilities are not returned default. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | A list of the requested location IDs. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | A list of the requested staff IDs. Omit parameter to return all staff availabilities. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of the requested date range.<br><br />Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetBookableItemsResponse`](../../doc/models/get-bookable-items-response.md).

## Example Usage

```ts
const version = '6';

const requestSessionTypeIds: number[] = [
  228,
  229
];

const siteId = '-99';

const authorization = 'authorization6';

const requestAppointmentId = BigInt(194);

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestIgnoreDefaultSessionLength = false;

const requestIncludeResourceAvailability = false;

const requestLimit = 62;

const requestLocationIds: number[] = [
  192
];

const requestOffset = 100;

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await appointmentController.getBookableItems(
    version,
    requestSessionTypeIds,
    siteId,
    authorization,
    requestAppointmentId,
    requestEndDate,
    requestIgnoreDefaultSessionLength,
    requestIncludeResourceAvailability,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestStaffIds,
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


# Get Schedule Items

Returns a list of schedule items, including appointments, availabilities, and unavailabilities. Unavailabilities are the times at which appointments cannot be booked, for example, on holidays or after hours when the business is closed.

```ts
async getScheduleItems(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestIgnorePrepFinishTimes?: boolean,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestStaffIds?: bigint[],
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetScheduleItemsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of the requested date range.<br><br />Default: **today’s date** |
| `requestIgnorePrepFinishTimes` | `boolean \| undefined` | Query, Optional | When `true`, appointment preparation and finish unavailabilities are not returned.<br><br />Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | A list of requested location IDs. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | A list of requested staff IDs. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of the requested date range.<br><br />Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetScheduleItemsResponse`](../../doc/models/get-schedule-items-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestIgnorePrepFinishTimes = false;

const requestLimit = 62;

const requestLocationIds: number[] = [
  192
];

const requestOffset = 100;

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await appointmentController.getScheduleItems(
    version,
    siteId,
    authorization,
    requestEndDate,
    requestIgnorePrepFinishTimes,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestStaffIds,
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


# Get Staff Appointments

Returns a list of appointments by staff member.

```ts
async getStaffAppointments(
  version: string,
  siteId: string,
  authorization?: string,
  requestAppointmentIds?: number[],
  requestClientId?: string,
  requestEndDate?: string,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestStaffIds?: bigint[],
  requestStartDate?: string,
  requestUseSiteSettingsStaffName?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetStaffAppointmentsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestAppointmentIds` | `number[] \| undefined` | Query, Optional | A list of the requested appointment IDs. |
| `requestClientId` | `string \| undefined` | Query, Optional | The client ID to be returned. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of the requested date range.<br><br />Default: **StartDate** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | A list of the requested location IDs. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | List of staff IDs to be returned. Omit parameter to return staff appointments for all staff. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of the requested date range. If omitted, the default is used.<br><br />Default: **today's date** |
| `requestUseSiteSettingsStaffName` | `boolean \| undefined` | Query, Optional | When `true`, the staff DisplayName will be populated based on site-level settings.<br>When `false` or omitted, the staff DisplayName will contain only the FirstName. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetStaffAppointmentsResponse`](../../doc/models/get-staff-appointments-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestAppointmentIds: number[] = [
  17,
  18
];

const requestClientId = 'request.clientId2';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestLocationIds: number[] = [
  192
];

const requestOffset = 100;

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

const requestUseSiteSettingsStaffName = false;

try {
  const response = await appointmentController.getStaffAppointments(
    version,
    siteId,
    authorization,
    requestAppointmentIds,
    requestClientId,
    requestEndDate,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestStaffIds,
    requestStartDate,
    requestUseSiteSettingsStaffName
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


# Get Unavailabilities

Returns a list of unavailabilities. Unavailabilities are the times at which appointments cannot be booked, for example, on holidays or after hours when the business is closed.

```ts
async getUnavailabilities(
  version: string,
  siteId: string,
  authorization?: string,
  requestEndDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestStaffIds?: bigint[],
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetUnavailabilitiesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of the requested date range.<br><br />Default: **today’s date** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | A list of requested staff IDs. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of the requested date range.<br><br />Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetUnavailabilitiesResponse`](../../doc/models/get-unavailabilities-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await appointmentController.getUnavailabilities(
    version,
    siteId,
    authorization,
    requestEndDate,
    requestLimit,
    requestOffset,
    requestStaffIds,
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


# Add Appointment

A user token is required for this endpoint. To book an appointment, you must use a location ID, staff ID, client ID, session type ID, and the StartDateTime of the appointment. You can get most of this information using GET BookableItems.

Note: Request deduplication is enabled for this endpoint. More information can be found in the [Request Deduplication Page](https://developers.mindbodyonline.com/ui/documentation/public-api#/net-standard-library/mindbody-public-api-v6-0/request-deduplication).
Use the `X-RequestDeduplication-Skip` header to bypass deduplication if necessary. This may be useful in scenarios where you want to ensure a new appointment is created regardless of previous identical requests.

```ts
async addAppointment(
  version: string,
  request: AddAppointmentRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddAppointmentResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddAppointmentRequest`](../../doc/models/add-appointment-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddAppointmentResponse`](../../doc/models/add-appointment-response.md).

## Example Usage

```ts
const version = '6';

const request: AddAppointmentRequest = {
  clientId: 'ClientId0',
  locationId: 238,
  sessionTypeId: 82,
  staffId: BigInt(188),
  startDateTime: '2016-03-13T12:52:32.123Z',
  applyPayment: false,
  duration: 224,
  execute: 'Execute2',
  endDateTime: '2016-03-13T12:52:32.123Z',
  genderPreference: 'GenderPreference6',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.addAppointment(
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


# Add Appointment Add On

This endpoint books an add-on on top of an existing, regular appointment. To book an add-on, you must use an existing appointment ID and session type ID. You can get a session type ID using `GET AppointmentAddOns`.

```ts
async addAppointmentAddOn(
  version: string,
  request: AddAppointmentAddOnRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddAppointmentAddOnResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddAppointmentAddOnRequest`](../../doc/models/add-appointment-add-on-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddAppointmentAddOnResponse`](../../doc/models/add-appointment-add-on-response.md).

## Example Usage

```ts
const version = '6';

const request: AddAppointmentAddOnRequest = {
  applyPayment: false,
  appointmentId: BigInt(246),
  sessionTypeId: 82,
  staffId: BigInt(188),
  test: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.addAppointmentAddOn(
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


# Add Multiple Appointments

A user token is required for this endpoint. To book appointments, you must provide a location ID, staff ID, client ID, session type ID, and the StartDateTime for each appointment.
You can retrieve most of this information using the GET BookableItems endpoint.
This endpoint will handle errors that occur during the appointment creation process and return a list of errors, as well as the request object that generated each outcome.
You can pass the AddAppointmentRequestId for each request, or it will be automatically filled. This is intended to facilitate matching each request with the corresponding outcome.
This endpoint will send one notification when multiple Appointments are booked by one Client on a given day.

```ts
async addMultipleAppointments(
  version: string,
  request: AddMultipleAppointmentsRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddMultipleAppointmentsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddMultipleAppointmentsRequest`](../../doc/models/add-multiple-appointments-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddMultipleAppointmentsResponse`](../../doc/models/add-multiple-appointments-response.md).

## Example Usage

```ts
const version = '6';

const request: AddMultipleAppointmentsRequest = {
  addAppointmentRequests: [
    {
      clientId: 'ClientId4',
      locationId: 102,
      sessionTypeId: 202,
      staffId: BigInt(52),
      startDateTime: '2016-03-13T12:52:32.123Z',
      applyPayment: false,
      duration: 88,
      execute: 'Execute6',
      endDateTime: '2016-03-13T12:52:32.123Z',
      genderPreference: 'GenderPreference0',
    },
    {
      clientId: 'ClientId4',
      locationId: 102,
      sessionTypeId: 202,
      staffId: BigInt(52),
      startDateTime: '2016-03-13T12:52:32.123Z',
      applyPayment: false,
      duration: 88,
      execute: 'Execute6',
      endDateTime: '2016-03-13T12:52:32.123Z',
      genderPreference: 'GenderPreference0',
    }
  ],
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.addMultipleAppointments(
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


# Update Availability

To update the information for a specific availability or unavailability of the staff.<br />
Note: You must have a staff user token with the required permissions.

```ts
async updateAvailability(
  version: string,
  siteId: string,
  updateAvailabilityRequest: UpdateAvailabilityRequest,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateAvailabilityResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `updateAvailabilityRequest` | [`UpdateAvailabilityRequest`](../../doc/models/update-availability-request.md) | Body, Required | - |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateAvailabilityResponse`](../../doc/models/update-availability-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const updateAvailabilityRequest: UpdateAvailabilityRequest = {
  availabilityIds: [
    12,
    13
  ],
  publicDisplay: PublicDisplayEnum.Hide,
  daysOfWeek: [
    DaysOfWeekEnum.Sunday,
    DaysOfWeekEnum.Monday
  ],
  programIds: [
    40,
    41
  ],
  startDateTime: '2016-03-13T12:52:32.123Z',
};

const authorization = 'authorization6';

try {
  const response = await appointmentController.updateAvailability(
    version,
    siteId,
    updateAvailabilityRequest,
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


# Add Availabilities

Add availabilities and unavailabilities for a staff member.<br />
Note: You must have a staff user token with the required permissions.

```ts
async addAvailabilities(
  version: string,
  request: AddAvailabilitiesRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddAvailabilitiesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddAvailabilitiesRequest`](../../doc/models/add-availabilities-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddAvailabilitiesResponse`](../../doc/models/add-availabilities-response.md).

## Example Usage

```ts
const version = '6';

const request: AddAvailabilitiesRequest = {
  test: false,
  locationID: 38,
  staffIDs: [
    BigInt(125),
    BigInt(126)
  ],
  programIDs: [
    144,
    145,
    146
  ],
  startDateTime: '2016-03-13T12:52:32.123Z',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.addAvailabilities(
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


# Update Appointment

To update the information for a specific appointment, you must have a staff user token with the proper permissions. Note that you can only update the appointment’s `StartDateTime`, `EndDateTime`, `StaffId`, `Notes`, and `SessionTypeId`.

```ts
async updateAppointment(
  version: string,
  request: UpdateAppointmentRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateAppointmentResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateAppointmentRequest`](../../doc/models/update-appointment-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateAppointmentResponse`](../../doc/models/update-appointment-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateAppointmentRequest = {
  appointmentId: BigInt(246),
  endDateTime: '2016-03-13T12:52:32.123Z',
  execute: 'Execute2',
  genderPreference: 'GenderPreference6',
  notes: 'Notes8',
  partnerExternalId: 'PartnerExternalId0',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.updateAppointment(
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


# Remove from Waitlist

Remove an appointment from waitlist

```ts
async removeFromWaitlist(
  version: string,
  requestWaitlistEntryIds: number[],
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestWaitlistEntryIds` | `number[]` | Query, Required | A list of `WaitlistEntryIds` to remove from the waiting list. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const version = '6';

const requestWaitlistEntryIds: number[] = [
  138,
  139
];

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.removeFromWaitlist(
    version,
    requestWaitlistEntryIds,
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


# Delete Availability

This endpoint deletes the availability or unavailability.
Note: You must have a staff user token with the required permissions.

```ts
async deleteAvailability(
  version: string,
  siteId: string,
  authorization?: string,
  deleteAvailabilityRequestAvailabilityId?: number,
  deleteAvailabilityRequestTest?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `deleteAvailabilityRequestAvailabilityId` | `number \| undefined` | Query, Optional | The ID of the availability or unavailability. |
| `deleteAvailabilityRequestTest` | `boolean \| undefined` | Query, Optional | When `true`, indicates that this is a test request and no data is deleted from the subscriber’s database.<br>When `false`, the record will be deleted.<br>Default: **false** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const deleteAvailabilityRequestAvailabilityId = 186;

const deleteAvailabilityRequestTest = false;

try {
  const response = await appointmentController.deleteAvailability(
    version,
    siteId,
    authorization,
    deleteAvailabilityRequestAvailabilityId,
    deleteAvailabilityRequestTest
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


# Delete Appointment Add On

This endpoint can be used to early-cancel a booked appointment add-on.

```ts
async deleteAppointmentAddOn(
  version: string,
  id: bigint,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `id` | `bigint` | Query, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const version = '6';

const id = BigInt(112);

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await appointmentController.deleteAppointmentAddOn(
    version,
    id,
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

