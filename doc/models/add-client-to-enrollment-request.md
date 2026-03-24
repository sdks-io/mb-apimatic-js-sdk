
# Add Client to Enrollment Request

Add Client To Enrollment Request Model

## Structure

`AddClientToEnrollmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string` | Required | The client IDs of the clients to add to the specified enrollments. |
| `classScheduleId` | `number` | Required | The class schedule IDs of the enrollments to add the clients to. The ClassScheduleId can be found in GetEnrollments as the EnrollmentId. |
| `enrollDateForward` | `string \| undefined` | Optional | Enroll the clients from this date forward. `EnrollDateForward` takes priority over open enrollment.<br>Default: **null** |
| `enrollOpen` | `string[] \| undefined` | Optional | Enroll for selected dates. |
| `test` | `boolean \| undefined` | Optional | When `true`, input information is validated, but not committed.<br /><br>Default: **false** |
| `sendEmail` | `boolean \| undefined` | Optional | When `true`, indicates that the client should be sent an email. An email is only sent if the client has an email address and automatic emails have been set up. <br /><br>Default: **false** |
| `waitlist` | `boolean \| undefined` | Optional | When `true`, the client is added to a specific enrollments waiting list.<br>Default: **false** |
| `waitlistEntryId` | `number \| undefined` | Optional | The waiting list entry to add. Used to add a client to an enrollment from a waiting list entry. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "ClassScheduleId": 238,
  "EnrollDateForward": "2016-03-13T12:52:32.123Z",
  "EnrollOpen": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "Test": false,
  "SendEmail": false,
  "Waitlist": false
}
```

