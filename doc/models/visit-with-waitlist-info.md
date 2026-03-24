
# Visit with Waitlist Info

A Visit DTO with Waitlist Information

## Structure

`VisitWithWaitlistInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `waitlistInfo` | [`VisitWaitlistInfo \| undefined`](../../doc/models/visit-waitlist-info.md) | Optional | A Visit DTO with Waitlist Informatoin |
| `appointmentId` | `number \| undefined` | Optional | The appointment’s ID. |
| `appointmentGenderPreference` | [`AppointmentGenderPreferenceEnum \| undefined`](../../doc/models/appointment-gender-preference-enum.md) | Optional | The gender of staff member with whom the client prefers to book appointments.<br><br>Possible values are:<br><br>* Female - Indicates that the client prefers to book appointments with female staff members.<br>* Male - Indicates that the client prefers to book appointments with male staff members.<br>* None - Indicates that the client does not have a staff member gender preference. |
| `appointmentStatus` | [`AppointmentStatusEnum \| undefined`](../../doc/models/appointment-status-enum.md) | Optional | The status of the appointment. |
| `classId` | `number \| undefined` | Optional | The class ID that was used to retrieve the visits. |
| `clientId` | `string \| undefined` | Optional | The ID of the client associated with the visit. |
| `clientPhotoUrl` | `string \| undefined` | Optional | PhotoUrl for the client |
| `clientUniqueId` | `bigint \| undefined` | Optional | The unique ID of the client associated with the visit. |
| `startDateTime` | `string \| undefined` | Optional | The time this class is scheduled to start. |
| `endDateTime` | `string \| undefined` | Optional | The date and time the visit ends. The Public API returns UTC dates and times. For example, a class that occurs on June 25th, 2018 at 2:15PM (EST) appears as “2018-06-25T19:15:00Z” because EST is five hours behind UTC. Date time pairs always return in the format YYYY-MM-DDTHH:mm:ssZ. |
| `id` | `bigint \| undefined` | Optional | The ID of the visit. |
| `lastModifiedDateTime` | `string \| undefined` | Optional | When included in the request, only records modified on or after the specified `LastModifiedDate` are included in the response. The Public API returns UTC dates and times. For example, a class that occurs on June 25th, 2018 at 2:15PM (EST) appears as “2018-06-25T19:15:00Z” because EST is five hours behind UTC. Date time pairs always return in the format YYYY-MM-DDTHH:mm:ssZ. |
| `lateCancelled` | `boolean \| undefined` | Optional | When `true`, indicates that the class has been `LateCancelled`.<br /><br>When `false`, indicates that the class has not been `LateCancelled`. |
| `siteId` | `number \| undefined` | Optional | The ID of the business where the visit is booked. |
| `locationId` | `number \| undefined` | Optional | The ID of the location where the visit took place or is to take place. |
| `makeUp` | `boolean \| undefined` | Optional | When `true`, the client can make up this session and a session is not deducted from the pricing option that was used to sign the client into the enrollment. When the client has the make-up session, a session is automatically removed from a pricing option that matches the service category of the enrollment and is within the same date range of the missed session.<br /><br>When `false`, the client cannot make up this session. See [Enrollments: Make-ups](https://support.mindbodyonline.com/s/article/203259433-Enrollments-Make-ups?language=en_US) for more information. |
| `name` | `string \| undefined` | Optional | The name of the class. |
| `serviceId` | `bigint \| undefined` | Optional | The unique ID assigned to this pricing option when it was purchased by the client. |
| `serviceName` | `string \| undefined` | Optional | The name of the pricing option at the site where it was purchased. |
| `service` | [`ClientService \| undefined`](../../doc/models/client-service.md) | Optional | A service that is on a client's account. |
| `productId` | `bigint \| undefined` | Optional | The ID of the pricing option at the site where it was purchased. |
| `signedIn` | `boolean \| undefined` | Optional | When `true`, indicates that the client has been signed in.<br /><br>When `false`, indicates that the client has not been signed in. |
| `staffId` | `bigint \| undefined` | Optional | The ID of the staff member who is teaching the class. |
| `webSignup` | `boolean \| undefined` | Optional | When `true`, indicates that the client signed up online.<br /><br>When `false`, indicates that the client was signed up by a staff member. |
| `action` | [`Action1Enum \| undefined`](../../doc/models/action-1-enum.md) | Optional | The action taken. |
| `missed` | `boolean \| undefined` | Optional | When `true`, indicates that the class has been `Missed`.<br /><br>When `false`, indicates that the class has not been `Missed`. |
| `visitType` | `number \| undefined` | Optional | Indicates the Id of visit type. |
| `typeGroup` | `number \| undefined` | Optional | Indicates the Id of type group. |
| `typeTaken` | `string \| undefined` | Optional | Indicates the service type taken. |

## Example (as JSON)

```json
{
  "WaitlistInfo": {
    "WaitlistId": 98,
    "WaitlistOrderNumber": 238
  },
  "AppointmentId": 128,
  "AppointmentGenderPreference": "None",
  "AppointmentStatus": "Arrived",
  "ClassId": 208
}
```

