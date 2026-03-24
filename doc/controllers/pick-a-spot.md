# Pick a Spot

```ts
const pickASpotController = new PickASpotController(client);
```

## Class Name

`PickASpotController`

## Methods

* [Get Class List](../../doc/controllers/pick-a-spot.md#get-class-list)
* [Get Class](../../doc/controllers/pick-a-spot.md#get-class)
* [Get Reservation](../../doc/controllers/pick-a-spot.md#get-reservation)
* [Update Reservation](../../doc/controllers/pick-a-spot.md#update-reservation)
* [Create Reservation](../../doc/controllers/pick-a-spot.md#create-reservation)
* [Delete Reservation](../../doc/controllers/pick-a-spot.md#delete-reservation)


# Get Class List

This endpoint supports pagination. See Pagination object for a description.

```ts
async getClassList(
  version: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPickASpotClassResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPickASpotClassResponse`](../../doc/models/get-pick-a-spot-class-response.md).

## Example Usage

```ts
const version = '6';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pickASpotController.getClassList(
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


# Get Class

Get a class filtered by classId.

```ts
async getClass(
  version: string,
  classId: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPickASpotClassResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `classId` | `string` | Template, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPickASpotClassResponse`](../../doc/models/get-pick-a-spot-class-response.md).

## Example Usage

```ts
const version = '6';

const classId = 'classId0';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pickASpotController.getClass(
    version,
    classId,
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


# Get Reservation

Retrieves reservation for Pick a Spot.

```ts
async getReservation(
  version: string,
  pathInfo: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetReservationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `pathInfo` | `string` | Template, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetReservationResponse`](../../doc/models/get-reservation-response.md).

## Example Usage

```ts
const version = '6';

const pathInfo = 'pathInfo8';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pickASpotController.getReservation(
    version,
    pathInfo,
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


# Update Reservation

A user token is required for this endpoint.
This endpoint updates a single reservation.

```ts
async updateReservation(
  version: string,
  pathInfo: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateReservationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `pathInfo` | `string` | Template, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateReservationResponse`](../../doc/models/update-reservation-response.md).

## Example Usage

```ts
const version = '6';

const pathInfo = 'pathInfo8';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pickASpotController.updateReservation(
    version,
    pathInfo,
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


# Create Reservation

Creates a spot reservation for a given pick-a-spot class. The actual class visit must be created prior to calling this endpoint.
A user token is required for this endpoint.

Sample request:

    POST /pickaspot/v1/reservation
    {
        "SiteId": -1147483363,
        "LocationId": 1,
        "ClassId": "64b14ac8c20ae8f0afd2d409",
        "ReservationExternalId": "44724", // this is a Visit.Id and should be linked to a specific class visit
        "MemberExternalId": "100000136", // this is Client's UniqueId
        "SpotNumber": "5",
        "ReservationDisplayName": "ReservationDisplayName", // optional
        "ReservationType": "Member", // optional. Can be Member, Guest, Instructor, FamilyMember,
        "AutoConfirm": false, // optional. Default: false
        "AutoAssignSpot": false // optional. It will override the "SpotNumber" passed and auto assign one. Default: false
    }

```ts
async createReservation(
  version: string,
  pathInfo: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CreateReservationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `pathInfo` | `string` | Template, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CreateReservationResponse`](../../doc/models/create-reservation-response.md).

## Example Usage

```ts
const version = '6';

const pathInfo = 'pathInfo8';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pickASpotController.createReservation(
    version,
    pathInfo,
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


# Delete Reservation

A user token is required for this endpoint.
This endpoint deletes a single reservation.

```ts
async deleteReservation(
  version: string,
  pathInfo: string,
  siteId: string,
  authorization?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<HttpContent>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `pathInfo` | `string` | Template, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string \| undefined` | Header, Optional | A staff user authorization token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`HttpContent`](../../doc/models/http-content.md).

## Example Usage

```ts
const version = '6';

const pathInfo = 'pathInfo8';

const siteId = '-99';

const authorization = 'authorization6';

try {
  const response = await pickASpotController.deleteReservation(
    version,
    pathInfo,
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

