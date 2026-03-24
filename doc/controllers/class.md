# Class

```ts
const classController = new ClassController(client);
```

## Class Name

`ClassController`

## Methods

* [Get Class Descriptions](../../doc/controllers/class.md#get-class-descriptions)
* [Get Classes](../../doc/controllers/class.md#get-classes)
* [Get Class Schedules](../../doc/controllers/class.md#get-class-schedules)
* [Get Class Visits](../../doc/controllers/class.md#get-class-visits)
* [Get Courses](../../doc/controllers/class.md#get-courses)
* [Get Semesters](../../doc/controllers/class.md#get-semesters)
* [Get Waitlist Entries](../../doc/controllers/class.md#get-waitlist-entries)
* [Add Class Schedule](../../doc/controllers/class.md#add-class-schedule)
* [Add Client to Class](../../doc/controllers/class.md#add-client-to-class)
* [Cancel Single Class](../../doc/controllers/class.md#cancel-single-class)
* [Remove Client from Class](../../doc/controllers/class.md#remove-client-from-class)
* [Remove Clients from Classes](../../doc/controllers/class.md#remove-clients-from-classes)
* [Remove from Waitlist](../../doc/controllers/class.md#remove-from-waitlist)
* [Substitute Class Teacher](../../doc/controllers/class.md#substitute-class-teacher)
* [Update Class Schedule](../../doc/controllers/class.md#update-class-schedule)
* [Update Class Schedule Notes](../../doc/controllers/class.md#update-class-schedule-notes)


# Get Class Descriptions

To find class descriptions associated with **scheduled classes**, pass `StaffId`, `StartClassDateTime`, `EndClassDateTime`, or `LocationId` in the request.

```ts
async getClassDescriptions(
  version: string,
  siteId: string,
  authorization?: string,
  requestClassDescriptionId?: number,
  requestEndClassDateTime?: string,
  requestIncludeInactive?: boolean,
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestProgramIds?: number[],
  requestStaffId?: bigint,
  requestStartClassDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClassDescriptionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClassDescriptionId` | `number \| undefined` | Query, Optional | The ID of the requested client. |
| `requestEndClassDateTime` | `string \| undefined` | Query, Optional | Filters the results to class descriptions for scheduled classes that happen before the given date and time. |
| `requestIncludeInactive` | `boolean \| undefined` | Query, Optional | Includes inactive class descriptions, defaulting to true. When set to false, it filters out inactive class descriptions. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | Filters results to classes descriptions for schedule classes as the given location. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | A list of requested program IDs. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | Filters results to class descriptions for scheduled classes taught by the given staff member. |
| `requestStartClassDateTime` | `string \| undefined` | Query, Optional | Filters the results to class descriptions for scheduled classes that happen on or after the given date and time. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClassDescriptionsResponse`](../../doc/models/get-class-descriptions-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClassDescriptionId = 62;

const requestEndClassDateTime = '2016-03-13T12:52:32.123Z';

const requestIncludeInactive = false;

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestProgramIds: number[] = [
  91,
  92,
  93
];

const requestStaffId = BigInt(180);

const requestStartClassDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await classController.getClassDescriptions(
    version,
    siteId,
    authorization,
    requestClassDescriptionId,
    requestEndClassDateTime,
    requestIncludeInactive,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestProgramIds,
    requestStaffId,
    requestStartClassDateTime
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


# Get Classes

Get scheduled classes.

```ts
async getClasses(
  version: string,
  siteId: string,
  authorization?: string,
  requestClassDescriptionIds?: number[],
  requestClassIds?: number[],
  requestClassScheduleIds?: number[],
  requestClientId?: string,
  requestEndDateTime?: string,
  requestHideCanceledClasses?: boolean,
  requestLastModifiedDate?: string,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestProgramIds?: number[],
  requestSchedulingWindow?: boolean,
  requestSemesterIds?: number[],
  requestSessionTypeIds?: number[],
  requestStaffIds?: bigint[],
  requestStartDateTime?: string,
  requestUniqueClientId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClassesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClassDescriptionIds` | `number[] \| undefined` | Query, Optional | The requested class description IDs. |
| `requestClassIds` | `number[] \| undefined` | Query, Optional | The requested class IDs. |
| `requestClassScheduleIds` | `number[] \| undefined` | Query, Optional | The requested classSchedule Ids. |
| `requestClientId` | `string \| undefined` | Query, Optional | The client ID of the client who is viewing this class list. Based on identity, the client may be able to see additional information, such as membership specials. |
| `requestEndDateTime` | `string \| undefined` | Query, Optional | The requested end date for filtering.<br>NOTE: ClassDate does not take Class Time into consideration.<br><br />Default: **today’s date** |
| `requestHideCanceledClasses` | `boolean \| undefined` | Query, Optional | When `true`, canceled classes are removed from the response.<br /><br>When `false`, canceled classes are included in the response.<br /><br>Default: **false** |
| `requestLastModifiedDate` | `string \| undefined` | Query, Optional | When included in the request, only records modified on or after the `LastModifiedDate` specified are included in the response. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | A list of location IDs on which to base the search. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | A list of program IDs on which to base the search. |
| `requestSchedulingWindow` | `boolean \| undefined` | Query, Optional | When `true`, classes outside scheduling window are removed from the response.<br /><br>When `false`, classes are included in the response, regardless of the scheduling window.<br /><br>Default: **false** |
| `requestSemesterIds` | `number[] \| undefined` | Query, Optional | A list of semester IDs on which to base the search. |
| `requestSessionTypeIds` | `number[] \| undefined` | Query, Optional | A list of session type IDs on which to base the search. |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | The requested IDs of the teaching staff members. |
| `requestStartDateTime` | `string \| undefined` | Query, Optional | The requested start date for filtering. This also determines what you will see for the ‘BookingWindow’ StartDateTime in the response. For example, if you pass a StartDateTime that is on OR before the BookingWindow ‘Open’ days of the class, you will retrieve the actual ‘StartDateTime’ for the Booking Window. If you pass a StartDateTime that is after the BookingWindow ‘date’, then you will receive results based on that start date.<br>NOTE: ClassDate does not take Class Time into consideration. |
| `requestUniqueClientId` | `bigint \| undefined` | Query, Optional | The unique ID of the client who is viewing this class list. Based on identity, the client may be able to see additional information, such as membership specials.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClassesResponse`](../../doc/models/get-classes-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClassDescriptionIds: number[] = [
  107,
  108
];

const requestClassIds: number[] = [
  87,
  88,
  89
];

const requestClassScheduleIds: number[] = [
  149,
  150,
  151
];

const requestClientId = 'request.clientId2';

const requestEndDateTime = '2016-03-13T12:52:32.123Z';

const requestHideCanceledClasses = false;

const requestLastModifiedDate = '2016-03-13T12:52:32.123Z';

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

const requestSchedulingWindow = false;

const requestSemesterIds: number[] = [
  251,
  252
];

const requestSessionTypeIds: number[] = [
  228,
  229
];

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDateTime = '2016-03-13T12:52:32.123Z';

const requestUniqueClientId = BigInt(226);

try {
  const response = await classController.getClasses(
    version,
    siteId,
    authorization,
    requestClassDescriptionIds,
    requestClassIds,
    requestClassScheduleIds,
    requestClientId,
    requestEndDateTime,
    requestHideCanceledClasses,
    requestLastModifiedDate,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestProgramIds,
    requestSchedulingWindow,
    requestSemesterIds,
    requestSessionTypeIds,
    requestStaffIds,
    requestStartDateTime,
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


# Get Class Schedules

Get class schedules.

```ts
async getClassSchedules(
  version: string,
  siteId: string,
  authorization?: string,
  requestClassScheduleIds?: number[],
  requestEndDate?: string,
  requestLimit?: number,
  requestLocationIds?: number[],
  requestOffset?: number,
  requestProgramIds?: number[],
  requestSessionTypeIds?: number[],
  requestStaffIds?: bigint[],
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClassSchedulesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClassScheduleIds` | `number[] \| undefined` | Query, Optional | The class schedule IDs.<br><br />Default: **all** |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date of the range. Return any active enrollments that occur on or before this day.<br><br />Default: **StartDate** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationIds` | `number[] \| undefined` | Query, Optional | The location IDs.<br><br />Default: **all** |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | The program IDs.<br><br />Default: **all** |
| `requestSessionTypeIds` | `number[] \| undefined` | Query, Optional | The session type IDs.<br><br />Default: **all** |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | The staff IDs.<br><br />Default: **all** |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date of the range. Return any active enrollments that occur on or after this day.<br><br />Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClassSchedulesResponse`](../../doc/models/get-class-schedules-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClassScheduleIds: number[] = [
  149,
  150,
  151
];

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

const requestSessionTypeIds: number[] = [
  228,
  229
];

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await classController.getClassSchedules(
    version,
    siteId,
    authorization,
    requestClassScheduleIds,
    requestEndDate,
    requestLimit,
    requestLocationIds,
    requestOffset,
    requestProgramIds,
    requestSessionTypeIds,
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


# Get Class Visits

Returns a list of visits that contain information for a specified class. On success, this request returns the class object in the response with a list of visits.

```ts
async getClassVisits(
  version: string,
  requestClassID: bigint,
  siteId: string,
  authorization?: string,
  requestLastModifiedDate?: string,
  requestUseSiteSettingsStaffName?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetClassVisitsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestClassID` | `bigint` | Query, Required | The class ID. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLastModifiedDate` | `string \| undefined` | Query, Optional | When included in the request, only records modified on or after the `LastModifiedDate` specified are included in the response. |
| `requestUseSiteSettingsStaffName` | `boolean \| undefined` | Query, Optional | When `true`, the staff DisplayName will be populated based on site-level settings.<br>When `false` or omitted, the staff DisplayName will contain only the FirstName. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetClassVisitsResponse`](../../doc/models/get-class-visits-response.md).

## Example Usage

```ts
const version = '6';

const requestClassID = BigInt(222);

const siteId = '-99';

const authorization = 'authorization6';

const requestLastModifiedDate = '2016-03-13T12:52:32.123Z';

const requestUseSiteSettingsStaffName = false;

try {
  const response = await classController.getClassVisits(
    version,
    requestClassID,
    siteId,
    authorization,
    requestLastModifiedDate,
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


# Get Courses

This endpoint will provide all the data related to courses depending on the access level.<br />
Note: The Authorization is an optional header.If Authorization header is not passed, the response will be masked else full response will be provided.

```ts
async getCourses(
  version: string,
  siteId: string,
  authorization?: string,
  getCoursesRequestCourseIDs?: bigint[],
  getCoursesRequestEndDate?: string,
  getCoursesRequestLimit?: number,
  getCoursesRequestLocationIDs?: number[],
  getCoursesRequestOffset?: number,
  getCoursesRequestProgramIDs?: number[],
  getCoursesRequestSemesterIDs?: number[],
  getCoursesRequestStaffIDs?: bigint[],
  getCoursesRequestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetCoursesReponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `getCoursesRequestCourseIDs` | `bigint[] \| undefined` | Query, Optional | Return only courses that are available for the specified CourseIds. |
| `getCoursesRequestEndDate` | `string \| undefined` | Query, Optional | The end date range. Any active courses that are on or before this day.<br><br />(optional) Defaults to StartDate. |
| `getCoursesRequestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `getCoursesRequestLocationIDs` | `number[] \| undefined` | Query, Optional | Return only courses that are available for the specified LocationIds. |
| `getCoursesRequestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `getCoursesRequestProgramIDs` | `number[] \| undefined` | Query, Optional | Return only courses that are available for the specified ProgramIds. |
| `getCoursesRequestSemesterIDs` | `number[] \| undefined` | Query, Optional | Return only courses that are available for the specified SemesterIds. |
| `getCoursesRequestStaffIDs` | `bigint[] \| undefined` | Query, Optional | Return only courses that are available for the specified StaffIds. |
| `getCoursesRequestStartDate` | `string \| undefined` | Query, Optional | The start date range. Any active courses that are on or after this day.<br><br />(optional) Defaults to today. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetCoursesReponse`](../../doc/models/get-courses-reponse.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const getCoursesRequestCourseIDs: bigint[] = [
  BigInt(11),
  BigInt(12),
  BigInt(13)
];

const getCoursesRequestEndDate = '2016-03-13T12:52:32.123Z';

const getCoursesRequestLimit = 158;

const getCoursesRequestLocationIDs: number[] = [
  175,
  176
];

const getCoursesRequestOffset = 92;

const getCoursesRequestProgramIDs: number[] = [
  250
];

const getCoursesRequestSemesterIDs: number[] = [
  73,
  74,
  75
];

const getCoursesRequestStaffIDs: bigint[] = [
  BigInt(73)
];

const getCoursesRequestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await classController.getCourses(
    version,
    siteId,
    authorization,
    getCoursesRequestCourseIDs,
    getCoursesRequestEndDate,
    getCoursesRequestLimit,
    getCoursesRequestLocationIDs,
    getCoursesRequestOffset,
    getCoursesRequestProgramIDs,
    getCoursesRequestSemesterIDs,
    getCoursesRequestStaffIDs,
    getCoursesRequestStartDate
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


# Get Semesters

This endpoint retrieves the business class semesters.

```ts
async getSemesters(
  version: string,
  siteId: string,
  authorization?: string,
  requestActive?: boolean,
  requestEndDate?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestSemesterIDs?: number[],
  requestStartDate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetSemestersResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActive` | `boolean \| undefined` | Query, Optional | When true, the response only contains semesters which are activated. When false, only deactivated semesters are returned.<br>Default: **All semesters** |
| `requestEndDate` | `string \| undefined` | Query, Optional | The end date for the range. All semesters that are on or before this day.<br>Default: **StartDate** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSemesterIDs` | `number[] \| undefined` | Query, Optional | The requested semester IDs. |
| `requestStartDate` | `string \| undefined` | Query, Optional | The start date for the range. All semesters that are on or after this day.<br>Default: **today’s date** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetSemestersResponse`](../../doc/models/get-semesters-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActive = false;

const requestEndDate = '2016-03-13T12:52:32.123Z';

const requestLimit = 62;

const requestOffset = 100;

const requestSemesterIDs: number[] = [
  126
];

const requestStartDate = '2016-03-13T12:52:32.123Z';

try {
  const response = await classController.getSemesters(
    version,
    siteId,
    authorization,
    requestActive,
    requestEndDate,
    requestLimit,
    requestOffset,
    requestSemesterIDs,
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


# Get Waitlist Entries

Returns a list of waiting list entries for a specified class schedule or class. The request requires staff credentials and either a class schedule ID or class ID.

```ts
async getWaitlistEntries(
  version: string,
  siteId: string,
  authorization?: string,
  requestClassIds?: number[],
  requestClassScheduleIds?: number[],
  requestClientIds?: string[],
  requestHidePastEntries?: boolean,
  requestLimit?: number,
  requestOffset?: number,
  requestWaitlistEntryIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetWaitlistEntriesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestClassIds` | `number[] \| undefined` | Query, Optional | The requested class IDs. If a class ID is present, the request automatically disregards any class schedule IDs in the request. <br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all ClassIds** |
| `requestClassScheduleIds` | `number[] \| undefined` | Query, Optional | The requested class schedule IDs. If a class ID is present, the request automatically disregards any class schedule IDs in the request.<br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all ClassScheduleIds** |
| `requestClientIds` | `string[] \| undefined` | Query, Optional | The requested client IDs.<br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all ClientIds** |
| `requestHidePastEntries` | `boolean \| undefined` | Query, Optional | When `true`, indicates that past waiting list entries are hidden from clients.<br /><br>When `false`, indicates that past entries are not hidden from clients.<br /><br>Default: **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestWaitlistEntryIds` | `number[] \| undefined` | Query, Optional | The requested waiting list entry IDs.<br /><br>Either `ClassScheduleIds`, `ClientIds`, `WaitlistEntryIds`, or `ClassIds` is required; the others become optional.<br /><br>Default: **all WaitlistEntryIds** |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetWaitlistEntriesResponse`](../../doc/models/get-waitlist-entries-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestClassIds: number[] = [
  87,
  88,
  89
];

const requestClassScheduleIds: number[] = [
  149,
  150,
  151
];

const requestClientIds: string[] = [
  'request.clientIds9',
  'request.clientIds0',
  'request.clientIds1'
];

const requestHidePastEntries = false;

const requestLimit = 62;

const requestOffset = 100;

const requestWaitlistEntryIds: number[] = [
  138,
  139
];

try {
  const response = await classController.getWaitlistEntries(
    version,
    siteId,
    authorization,
    requestClassIds,
    requestClassScheduleIds,
    requestClientIds,
    requestHidePastEntries,
    requestLimit,
    requestOffset,
    requestWaitlistEntryIds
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


# Add Class Schedule

This endpoint adds a class schedule. For a single day schedule, the EndDate parameter can be omitted.

```ts
async addClassSchedule(
  version: string,
  request: AddClassEnrollmentScheduleRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WrittenClassSchedulesInfo>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddClassEnrollmentScheduleRequest`](../../doc/models/add-class-enrollment-schedule-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WrittenClassSchedulesInfo`](../../doc/models/written-class-schedules-info.md).

## Example Usage

```ts
const version = '6';

const request: AddClassEnrollmentScheduleRequest = {
  classDescriptionId: 66,
  locationId: 238,
  startDate: '2016-03-13T12:52:32.123Z',
  endDate: '2016-03-13T12:52:32.123Z',
  startTime: '2016-03-13T12:52:32.123Z',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.addClassSchedule(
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


# Add Client to Class

This endpoint adds a client to a class or to a class waiting list. To prevent overbooking a class or booking outside the schedule windows set forth by the business, it is necessary to first check the capacity level of the class (‘MaxCapacity’ and 'TotalBooked’) and the 'IsAvailable’ parameter by running the GetClasses REQUEST. It is helpful to use this endpoint in the following situations:

* Use after calling `GET Clients` and `GET Classes` so that you are sure which client to book in which class.
* If adding a client to a class from a waiting list, use this call after you call `GET WaitlistEntries` and determine the ID of the waiting list from which you are moving the client.
* If adding a client to a class and using a pricing option that the client has already purchased, use this call after you call `GET ClientServices` to determine the ID of the pricing option that the client wants to use.

If you add a client to a class and the client purchases a new pricing option, use `GET Services`, `GET Classes`, and then `POST CheckoutShoppingCart` in place of this call.

This endpoint also supports cross-regional class bookings. If you want to perform a cross-regional class booking, set `CrossRegionalBooking` to `true`. This endpoint does not support adding a user to a waiting list using a cross-regional client pricing option(service). Cross-regional booking workflows do not support client service scheduling restrictions.

When performing a cross-regional class booking, this endpoint loops through the first ten sites that the client is associated with, looks for client pricing options at each of those sites, and then uses the oldest client pricing option found.It is important to note that this endpoint only loops through a maximum of ten associated client sites. If a `ClientID` is associated with more than ten sites in an organization, this endpoint only loops through the first ten.If you know that a client has a client service at another site, you can specify that site using the `CrossRegionalBookingClientServiceSiteId` query parameter.

If you perform a cross-regional booking, two additional fields are included in the `SessionType` object of the response:

* `SiteID`, which specifies where the client service is coming from
* `CrossRegionalBookingPerformed`, a Boolean field that is set to `true`

As a prerequisite to using this endpoint, your `SourceName` must have been granted access to the organization to which the site belongs.

Note: Request deduplication is enabled for this endpoint. More information can be found in the [Request Deduplication Page](https://developers.mindbodyonline.com/ui/documentation/public-api#/net-standard-library/mindbody-public-api-v6-0/request-deduplication).
Use the `X-RequestDeduplication-Skip` header to bypass deduplication if necessary. This may be useful in scenarios where you want to ensure a new appointment is created regardless of previous identical requests.

```ts
async addClientToClass(
  version: string,
  request: AddClientToClassRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddClientToClassResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddClientToClassRequest`](../../doc/models/add-client-to-class-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddClientToClassResponse`](../../doc/models/add-client-to-class-response.md).

## Example Usage

```ts
const version = '6';

const request: AddClientToClassRequest = {
  clientId: 'ClientId0',
  classId: 90,
  test: false,
  requirePayment: false,
  waitlist: false,
  sendEmail: false,
  waitlistEntryId: 54,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.addClientToClass(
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


# Cancel Single Class

This endpoint will cancel a single class from studio.

```ts
async cancelSingleClass(
  version: string,
  request: CancelSingleClassRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CancelSingleClassResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`CancelSingleClassRequest`](../../doc/models/cancel-single-class-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CancelSingleClassResponse`](../../doc/models/cancel-single-class-response.md).

## Example Usage

```ts
const version = '6';

const request: CancelSingleClassRequest = {
  classID: BigInt(30),
  hideCancel: false,
  sendClientEmail: false,
  sendStaffEmail: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.cancelSingleClass(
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


# Remove Client from Class

Remove a client from a class.

```ts
async removeClientFromClass(
  version: string,
  request: RemoveClientFromClassRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RemoveClientFromClassResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`RemoveClientFromClassRequest`](../../doc/models/remove-client-from-class-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RemoveClientFromClassResponse`](../../doc/models/remove-client-from-class-response.md).

## Example Usage

```ts
const version = '6';

const request: RemoveClientFromClassRequest = {
  classId: 90,
  clientId: 'ClientId0',
  uniqueClientId: BigInt(154),
  test: false,
  sendEmail: false,
  lateCancel: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.removeClientFromClass(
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


# Remove Clients from Classes

This endpoint can be utilized for removing multiple clients from multiple classes in one request.

```ts
async removeClientsFromClasses(
  version: string,
  request: RemoveClientsFromClassesRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RemoveClientsFromClassesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`RemoveClientsFromClassesRequest`](../../doc/models/remove-clients-from-classes-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RemoveClientsFromClassesResponse`](../../doc/models/remove-clients-from-classes-response.md).

## Example Usage

```ts
const version = '6';

const request: RemoveClientsFromClassesRequest = {
  details: [
    {
      clientIds: [
        'ClientIds5'
      ],
      classId: 190,
    },
    {
      clientIds: [
        'ClientIds5'
      ],
      classId: 190,
    }
  ],
  test: false,
  sendEmail: false,
  lateCancel: false,
  limit: 32,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.removeClientsFromClasses(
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

This endpoint does not return a response. If a call to this endpoint results in a 200 OK HTTP status code, then the call was successful.

```ts
async removeFromWaitlist(
  version: string,
  requestWaitlistEntryIds: number[],
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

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
  const response = await classController.removeFromWaitlist(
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


# Substitute Class Teacher

Substitute a class teacher.

```ts
async substituteClassTeacher(
  version: string,
  request: SubstituteClassTeacherRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SubstituteClassTeacherResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`SubstituteClassTeacherRequest`](../../doc/models/substitute-class-teacher-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SubstituteClassTeacherResponse`](../../doc/models/substitute-class-teacher-response.md).

## Example Usage

```ts
const version = '6';

const request: SubstituteClassTeacherRequest = {
  classId: 90,
  staffId: BigInt(188),
  overrideConflicts: false,
  sendClientEmail: false,
  sendOriginalTeacherEmail: false,
  sendSubstituteTeacherEmail: false,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.substituteClassTeacher(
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


# Update Class Schedule

This endpoint updates a class schedule.

```ts
async updateClassSchedule(
  version: string,
  request: UpdateClassEnrollmentScheduleRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WrittenClassSchedulesInfo>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateClassEnrollmentScheduleRequest`](../../doc/models/update-class-enrollment-schedule-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WrittenClassSchedulesInfo`](../../doc/models/written-class-schedules-info.md).

## Example Usage

```ts
const version = '6';

const request: UpdateClassEnrollmentScheduleRequest = {
  classId: 90,
  classDescriptionId: 66,
  locationId: 238,
  startDate: '2016-03-13T12:52:32.123Z',
  endDate: '2016-03-13T12:52:32.123Z',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.updateClassSchedule(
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


# Update Class Schedule Notes

This endpoint updates the notes of class instances based on the schedule's schedule ID.
Note: Every coming class instance for the given ScheduleID will have the notes updated the same way.

```ts
async updateClassScheduleNotes(
  version: string,
  classScheduleId: number,
  request: UpdateClassScheduleNotesRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `classScheduleId` | `number` | Template, Required | - |
| `request` | [`UpdateClassScheduleNotesRequest`](../../doc/models/update-class-schedule-notes-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const version = '6';

const classScheduleId = 142;

const request: UpdateClassScheduleNotesRequest = {
  notes: 'Notes8',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await classController.updateClassScheduleNotes(
    version,
    classScheduleId,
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

