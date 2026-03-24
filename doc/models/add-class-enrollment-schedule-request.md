
# Add Class Enrollment Schedule Request

## Structure

`AddClassEnrollmentScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classDescriptionId` | `number \| undefined` | Optional | The Id of the class/enrollment description. This can be found in GetClassDescriptions. |
| `locationId` | `number \| undefined` | Optional | The Location Id of the enrollment schedule. |
| `startDate` | `string \| undefined` | Optional | The start date of the enrollment schedule. |
| `endDate` | `string \| undefined` | Optional | The end date of the enrollment schedule. |
| `startTime` | `string \| undefined` | Optional | Enrollment start time (use null or omit for TBD). |
| `endTime` | `string \| undefined` | Optional | Enrollment end time (ignored if StartTime is null or omitted). |
| `daySunday` | `boolean \| undefined` | Optional | If the enrollment occurs on Sunday(s). |
| `dayMonday` | `boolean \| undefined` | Optional | If the enrollment occurs on Monday(s). |
| `dayTuesday` | `boolean \| undefined` | Optional | If the enrollment occurs on Tuesday(s). |
| `dayWednesday` | `boolean \| undefined` | Optional | If the enrollment occurs on Wednesday(s). |
| `dayThursday` | `boolean \| undefined` | Optional | If the enrollment occurs on Thursday(s). |
| `dayFriday` | `boolean \| undefined` | Optional | If the enrollment occurs on Friday(s). |
| `daySaturday` | `boolean \| undefined` | Optional | If the enrollment occurs on Saturday(s). |
| `staffId` | `bigint \| undefined` | Optional | The staff member teaching the enrollment. |
| `staffPayRate` | `number \| undefined` | Optional | The staff pay rate. Must be between 1-21. |
| `resourceId` | `number \| undefined` | Optional | The room where the enrollment is taking place. |
| `maxCapacity` | `number \| undefined` | Optional | How many people can attend. |
| `webCapacity` | `number \| undefined` | Optional | How many people can signup online.<br>Default: **0** |
| `waitlistCapacity` | `number \| undefined` | Optional | How many people can waitlist.<br>Default:**0** |
| `bookingStatus` | `string \| undefined` | Optional | One of: PaymentRequired, BookAndPayLater, Free |
| `allowOpenEnrollment` | `boolean \| undefined` | Optional | Allow clients to choose which sessions they’d like to sign up for.<br>Default: **false** |
| `allowDateForwardEnrollment` | `boolean \| undefined` | Optional | Allow booking after the enrollment has started.<br>Default: **false** |
| `pricingOptionsProductIds` | `number[] \| undefined` | Optional | Pricing Options for this schedule |
| `showToPublic` | `boolean \| undefined` | Optional | Allow clients to see this schedule<br>Default: **true** |

## Example (as JSON)

```json
{
  "ClassDescriptionId": 176,
  "LocationId": 4,
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "StartTime": "2016-03-13T12:52:32.123Z"
}
```

