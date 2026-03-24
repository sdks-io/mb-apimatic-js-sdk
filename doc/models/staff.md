
# Staff

The Staff

## Structure

`Staff`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `string \| undefined` | Optional | The address of the staff member who is teaching the class. |
| `appointmentInstructor` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member offers appointments.<br /><br>When `false`, indicates that the staff member does not offer appointments. |
| `alwaysAllowDoubleBooking` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member can be scheduled for overlapping services.<br /><br>When `false`, indicates that the staff can only be scheduled for one service at a time in any given time-frame. |
| `bio` | `string \| undefined` | Optional | The staff member’s biography. This string contains HTML. |
| `city` | `string \| undefined` | Optional | The staff member’s city. |
| `country` | `string \| undefined` | Optional | The staff member’s country. |
| `email` | `string \| undefined` | Optional | The staff member’s email address. |
| `firstName` | `string \| undefined` | Optional | The staff member’s first name. |
| `displayName` | `string \| undefined` | Optional | The staff member’s Nickname. |
| `homePhone` | `string \| undefined` | Optional | The staff member’s home phone number. |
| `id` | `bigint \| undefined` | Optional | The ID assigned to the staff member. |
| `independentContractor` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is an independent contractor.<br>When `false`, indicates that the staff member is not an independent contractor. |
| `isMale` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is male.<br>When `false`, indicates that the staff member is female. |
| `lastName` | `string \| undefined` | Optional | The staff member’s last name. |
| `mobilePhone` | `string \| undefined` | Optional | The staff member’s mobile phone number. |
| `name` | `string \| undefined` | Optional | The staff member’s name. |
| `postalCode` | `string \| undefined` | Optional | The staff member’s postal code. |
| `classTeacher` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member can teach classes.<br>When `false`, indicates that the staff member cannot teach classes. |
| `sortOrder` | `number \| undefined` | Optional | If configured by the business owner, this field determines a staff member’s weight when sorting. Use this field to sort staff members on your interface. |
| `state` | `string \| undefined` | Optional | The staff member’s state. |
| `workPhone` | `string \| undefined` | Optional | The staff member’s work phone number. |
| `imageUrl` | `string \| undefined` | Optional | The URL of the staff member’s image, if one has been uploaded. |
| `classAssistant` | `boolean \| undefined` | Optional | Is the staff an assistant |
| `classAssistant2` | `boolean \| undefined` | Optional | Is the staff an assistant2 |
| `employmentStart` | `string \| undefined` | Optional | The start date of employment |
| `employmentEnd` | `string \| undefined` | Optional | The end date of employment |
| `providerIDs` | `string[] \| undefined` | Optional | A list of ProviderIds for the staff. |
| `rep` | `boolean \| undefined` | Optional | return true if staff is sales Rep 1 else false. |
| `rep2` | `boolean \| undefined` | Optional | return true if staff is sales Rep 2 else false. |
| `rep3` | `boolean \| undefined` | Optional | return true if staff is sales Rep 3 else false. |
| `rep4` | `boolean \| undefined` | Optional | return true if staff is sales Rep 4 else false. |
| `rep5` | `boolean \| undefined` | Optional | return true if staff is sales Rep 5 else false. |
| `rep6` | `boolean \| undefined` | Optional | return true if staff is sales Rep 6 else false. |
| `staffSettings` | [`StaffSetting \| undefined`](../../doc/models/staff-setting.md) | Optional | contains the information about the staff settings. |
| `appointments` | [`Appointment[] \| undefined`](../../doc/models/appointment.md) | Optional | A list of appointments for the staff. |
| `unavailabilities` | [`Unavailability[] \| undefined`](../../doc/models/unavailability.md) | Optional | A list of unavailabilities for the staff. |
| `availabilities` | [`Availability[] \| undefined`](../../doc/models/availability.md) | Optional | A list of availabilities for the staff. |
| `empID` | `string \| undefined` | Optional | The EmpID assigned to the staff member. |

## Example (as JSON)

```json
{
  "Address": "Address8",
  "AppointmentInstructor": false,
  "AlwaysAllowDoubleBooking": false,
  "Bio": "Bio2",
  "City": "City8"
}
```

