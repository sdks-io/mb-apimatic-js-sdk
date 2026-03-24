
# Update Class Enrollment Schedule Request

## Structure

`UpdateClassEnrollmentScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classId` | `number \| undefined` | Optional | The class id, a block of schedules |
| `classDescriptionId` | `number \| undefined` | Optional | Used only internally, overridden if sent |
| `locationId` | `number \| undefined` | Optional | The location where the class is taking place |
| `startDate` | `string \| undefined` | Optional | Class start time (use null for TBD) |
| `endDate` | `string \| undefined` | Optional | Class end time (ignored if StartTime is null) |
| `startTime` | `string \| undefined` | Optional | Class start time (use null for TBD) |
| `endTime` | `string \| undefined` | Optional | Class end time (ignored if StartTime is null) |
| `daySunday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Sunday (ignored if EndDate is null) |
| `dayMonday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Monday (ignored if EndDate is null) |
| `dayTuesday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Tuesday (ignored if EndDate is null) |
| `dayWednesday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Wednesday (ignored if EndDate is null) |
| `dayThursday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Thursday (ignored if EndDate is null) |
| `dayFriday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Friday (ignored if EndDate is null) |
| `daySaturday` | `boolean \| undefined` | Optional | (optional) - If the class occurs on Saturday (ignored if EndDate is null |
| `staffId` | `bigint \| undefined` | Optional | The staff member teaching the class |
| `staffPayRate` | `number \| undefined` | Optional | The staff pay rate |
| `resourceId` | `number \| undefined` | Optional | (optional) - The room where the class is taking place |
| `maxCapacity` | `number \| undefined` | Optional | How many people can attend |
| `webCapacity` | `number \| undefined` | Optional | How many people can signup online (if 0 clients cannot signup online) |
| `waitlistCapacity` | `number \| undefined` | Optional | One of: PaymentRequired, BookAndPayLater, Free |
| `bookingStatus` | `string \| undefined` | Optional | One of: PaymentRequired, BookAndPayLater, Free |
| `allowOpenEnrollment` | `boolean \| undefined` | Optional | Allow clients to choose which sessions they'd like to sign up for |
| `allowDateForwardEnrollment` | `boolean \| undefined` | Optional | Allow booking after the enrollment has started |
| `retainScheduleChanges` | `boolean \| undefined` | Optional | Whether or not to retain manual schedule changes within the date range |

## Example (as JSON)

```json
{
  "ClassId": 200,
  "ClassDescriptionId": 176,
  "LocationId": 92,
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z"
}
```

