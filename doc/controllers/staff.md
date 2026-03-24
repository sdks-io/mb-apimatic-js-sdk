# Staff

```ts
const staffController = new StaffController(client);
```

## Class Name

`StaffController`

## Methods

* [Get Staff Image URL](../../doc/controllers/staff.md#get-staff-image-url)
* [Get Sales Reps](../../doc/controllers/staff.md#get-sales-reps)
* [Get Staff Session Types](../../doc/controllers/staff.md#get-staff-session-types)
* [Get Staff](../../doc/controllers/staff.md#get-staff)
* [Get Staff Permissions](../../doc/controllers/staff.md#get-staff-permissions)
* [Add Staff](../../doc/controllers/staff.md#add-staff)
* [Assign Staff Session Type](../../doc/controllers/staff.md#assign-staff-session-type)
* [Add Staff Availability](../../doc/controllers/staff.md#add-staff-availability)
* [Update Staff](../../doc/controllers/staff.md#update-staff)
* [Update Staff Permissions](../../doc/controllers/staff.md#update-staff-permissions)


# Get Staff Image URL

Retrieves the available image URLs for a specified staff member, including desktop and mobile versions.
<br />
The resolution of these images is determined by the Mindbody product at the time the image is uploaded. Staff images are automatically resized within Core (typically around 200×151 pixels), and this endpoint surfaces only the stored versions. The API does not resize or limit the images itself .
<br />
For more information about how image sizes are managed in Mindbody product, refer to the related support article: [link here](https://support.mindbodyonline.com/s/article/203253783-Staff-profiles-Creating-logins-updating-info-and-enabling-settings?language=en_US).

```ts
async getStaffImageURL(
  version: string,
  siteId: string,
  authorization?: string,
  requestStaffId?: bigint,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetStaffImageURLResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestStaffId` | `bigint \| undefined` | Query, Optional | The ID of the staff member whose image URL details you want to retrieve. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetStaffImageURLResponse`](../../doc/models/get-staff-image-url-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestStaffId = BigInt(180);

try {
  const response = await staffController.getStaffImageURL(
    version,
    siteId,
    authorization,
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


# Get Sales Reps

This endpoint returns the basic details of the staffs that are marked as sales reps.

```ts
async getSalesReps(
  version: string,
  siteId: string,
  authorization?: string,
  requestActiveOnly?: boolean,
  requestLimit?: number,
  requestOffset?: number,
  requestSalesRepNumbers?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetSalesRepsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestActiveOnly` | `boolean \| undefined` | Query, Optional | When `true`, will return only active reps data.<br>Default : **false** |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSalesRepNumbers` | `number[] \| undefined` | Query, Optional | This is the list of the sales rep numbers for which the salesrep data will be fetched. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetSalesRepsResponse`](../../doc/models/get-sales-reps-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestActiveOnly = false;

const requestLimit = 62;

const requestOffset = 100;

const requestSalesRepNumbers: number[] = [
  123,
  124,
  125
];

try {
  const response = await staffController.getSalesReps(
    version,
    siteId,
    authorization,
    requestActiveOnly,
    requestLimit,
    requestOffset,
    requestSalesRepNumbers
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


# Get Staff Session Types

Gets a list of active session types for a specific staff member. A staff user token must be included with staff assigned the ManageStaffPayRates permission.

```ts
async getStaffSessionTypes(
  version: string,
  requestStaffId: bigint,
  siteId: string,
  authorization?: string,
  requestLimit?: number,
  requestOffset?: number,
  requestOnlineOnly?: boolean,
  requestProgramIds?: number[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetStaffSessionTypesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestStaffId` | `bigint` | Query, Required | The ID of the staff member whose session types you want to return. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestOnlineOnly` | `boolean \| undefined` | Query, Optional | When `true`, indicates that only the session types that can be booked online should be returned.<br>Default: **false** |
| `requestProgramIds` | `number[] \| undefined` | Query, Optional | Filters results to session types that belong to one of the given program IDs. If omitted, all program IDs return. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetStaffSessionTypesResponse`](../../doc/models/get-staff-session-types-response.md).

## Example Usage

```ts
const version = '6';

const requestStaffId = BigInt(180);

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

try {
  const response = await staffController.getStaffSessionTypes(
    version,
    requestStaffId,
    siteId,
    authorization,
    requestLimit,
    requestOffset,
    requestOnlineOnly,
    requestProgramIds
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


# Get Staff

When a user token is not passed with the request or the passed user token has insufficient viewing permissions, only the following staff data is returned in the response:

* FirstName
* LastName
* Id
* Bio
* DisplayName
* ImageUrl
* EmpID

```ts
async getStaff(
  version: string,
  siteId: string,
  authorization?: string,
  requestFilters?: string[],
  requestLimit?: number,
  requestLocationId?: number,
  requestOffset?: number,
  requestSessionTypeId?: number,
  requestStaffIds?: bigint[],
  requestStartDateTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetStaffResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestFilters` | `string[] \| undefined` | Query, Optional | Filters to apply to the search. Possible values are:<br><br>* StaffViewable<br>* AppointmentInstructor<br>* ClassInstructor<br>* Male<br>* Female |
| `requestLimit` | `number \| undefined` | Query, Optional | Number of results to include, defaults to 100 |
| `requestLocationId` | `number \| undefined` | Query, Optional | Return only staff members that are available at the specified location. You must supply a valid `SessionTypeID` and `StartDateTime` to use this parameter. |
| `requestOffset` | `number \| undefined` | Query, Optional | Page offset, defaults to 0. |
| `requestSessionTypeId` | `number \| undefined` | Query, Optional | Return only staff members that are available for the specified session type. You must supply a valid `StartDateTime` and `LocationID` to use this parameter. |
| `requestStaffIds` | `bigint[] \| undefined` | Query, Optional | A list of the requested staff IDs. |
| `requestStartDateTime` | `string \| undefined` | Query, Optional | Return only staff members that are available at the specified date and time. You must supply a valid `SessionTypeID` and `LocationID` to use this parameter. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetStaffResponse`](../../doc/models/get-staff-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

const requestFilters: string[] = [
  'request.filters0',
  'request.filters1',
  'request.filters2'
];

const requestLimit = 62;

const requestLocationId = 90;

const requestOffset = 100;

const requestSessionTypeId = 100;

const requestStaffIds: bigint[] = [
  BigInt(23),
  BigInt(24),
  BigInt(25)
];

const requestStartDateTime = '2016-03-13T12:52:32.123Z';

try {
  const response = await staffController.getStaff(
    version,
    siteId,
    authorization,
    requestFilters,
    requestLimit,
    requestLocationId,
    requestOffset,
    requestSessionTypeId,
    requestStaffIds,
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


# Get Staff Permissions

Get configured staff permissions for a staff member.

```ts
async getStaffPermissions(
  version: string,
  requestStaffId: bigint,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetStaffPermissionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `requestStaffId` | `bigint` | Query, Required | The ID of the staff member whose permissions you want to return. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetStaffPermissionsResponse`](../../doc/models/get-staff-permissions-response.md).

## Example Usage

```ts
const version = '6';

const requestStaffId = BigInt(180);

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await staffController.getStaffPermissions(
    version,
    requestStaffId,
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


# Add Staff

Creates a new staff member record at the specified business. The `FirstName` and `LastName` parameters are always required for this request.

```ts
async addStaff(
  version: string,
  request: AddStaffRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AddStaffResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddStaffRequest`](../../doc/models/add-staff-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AddStaffResponse`](../../doc/models/add-staff-response.md).

## Example Usage

```ts
const version = '6';

const request: AddStaffRequest = {
  firstName: 'FirstName8',
  lastName: 'LastName8',
  email: 'Email8',
  isMale: false,
  homePhone: 'HomePhone8',
  workPhone: 'WorkPhone2',
  mobilePhone: 'MobilePhone6',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await staffController.addStaff(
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


# Assign Staff Session Type

Assigns a staff member to an appointment session type with staff specific properties such as time length and pay rate. A staff user token must be included with staff assigned the ManageStaffPayRates permission.

```ts
async assignStaffSessionType(
  version: string,
  request: AssignStaffSessionTypeRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssignStaffSessionTypeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AssignStaffSessionTypeRequest`](../../doc/models/assign-staff-session-type-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssignStaffSessionTypeResponse`](../../doc/models/assign-staff-session-type-response.md).

## Example Usage

```ts
const version = '6';

const request: AssignStaffSessionTypeRequest = {
  staffId: BigInt(188),
  sessionTypeId: 82,
  active: false,
  timeLength: 222,
  prepTime: 166,
  finishTime: 246,
  payRateType: 'PayRateType2',
  payRateAmount: 169.62,
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await staffController.assignStaffSessionType(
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


# Add Staff Availability

Enables to add staff availability or unavailability for a given staff member.

```ts
async addStaffAvailability(
  version: string,
  request: AddStaffAvailabilityRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`AddStaffAvailabilityRequest`](../../doc/models/add-staff-availability-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const version = '6';

const request: AddStaffAvailabilityRequest = {
  staffId: BigInt(188),
  isAvailability: false,
  daysOfWeek: [
    'DaysOfWeek7'
  ],
  startTime: 'StartTime4',
  endTime: 'EndTime0',
  startDate: 'StartDate0',
  endDate: 'EndDate6',
  description: 'Description0',
  programIds: [
    238
  ],
  locationId: 238,
  status: 'Status4',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await staffController.addStaffAvailability(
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


# Update Staff

Updates an existing staff member record at the specified business. The ID is a required parameters for this request.

```ts
async updateStaff(
  version: string,
  request: UpdateStaffRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateStaffResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateStaffRequest`](../../doc/models/update-staff-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateStaffResponse`](../../doc/models/update-staff-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateStaffRequest = {
  iD: BigInt(142),
  firstName: 'FirstName8',
  lastName: 'LastName8',
  email: 'Email8',
  isMale: false,
  homePhone: 'HomePhone8',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await staffController.updateStaff(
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


# Update Staff Permissions

Assigns a permission group to a staff member. A staff user token must be included with staff assigned the ManageStaffPayRates permission.

```ts
async updateStaffPermissions(
  version: string,
  request: UpdateStaffPermissionsRequest,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateStaffPermissionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdateStaffPermissionsRequest`](../../doc/models/update-staff-permissions-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateStaffPermissionsResponse`](../../doc/models/update-staff-permissions-response.md).

## Example Usage

```ts
const version = '6';

const request: UpdateStaffPermissionsRequest = {
  staffId: BigInt(188),
  permissionGroupName: 'PermissionGroupName8',
};

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await staffController.updateStaffPermissions(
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

