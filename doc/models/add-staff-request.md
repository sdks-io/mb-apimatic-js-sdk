
# Add Staff Request

## Structure

`AddStaffRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `firstName` | `string` | Required | The staff member first name. You must specify a first name when you add a staff member. |
| `lastName` | `string` | Required | The staff member last name. You must specify a last name when you add a staff member. |
| `email` | `string \| undefined` | Optional | The staff member’s email address. |
| `isMale` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is male.<br>When `false`, indicates that the staff member is female. |
| `homePhone` | `string \| undefined` | Optional | The staff member’s home phone number. |
| `workPhone` | `string \| undefined` | Optional | The staff member’s work phone number. |
| `mobilePhone` | `string \| undefined` | Optional | The staff member’s mobile phone number. |
| `bio` | `string \| undefined` | Optional | The staff member’s biography. This string contains HTML. |
| `address` | `string \| undefined` | Optional | The first line of the staff member street address. |
| `address2` | `string \| undefined` | Optional | The second line of the staff member street address, if needed. |
| `city` | `string \| undefined` | Optional | The staff member’s city. |
| `state` | `string \| undefined` | Optional | The staff member’s state. |
| `country` | `string \| undefined` | Optional | The staff member’s country. |
| `postalCode` | `string \| undefined` | Optional | The staff member’s postal code. |
| `classAssistant` | `boolean \| undefined` | Optional | Is the staff an assistant |
| `classAssistant2` | `boolean \| undefined` | Optional | Is the staff an assistant2 |
| `independentContractor` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is an independent contractor.<br>When `false`, indicates that the staff member is not an independent contractor. |
| `appointmentInstructor` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member offers appointments.<br /><br>When `false`, indicates that the staff member does not offer appointments. |
| `alwaysAllowDoubleBooking` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member can be scheduled for overlapping services.<br /><br>When `false`, indicates that the staff can only be scheduled for one service at a time in any given time-frame. |
| `classTeacher` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member can teach classes.<br>When `false`, indicates that the staff member cannot teach classes. |
| `employmentStart` | `string \| undefined` | Optional | The start date of employment |
| `employmentEnd` | `string \| undefined` | Optional | The end date of employment |
| `sortOrder` | `number \| undefined` | Optional | If configured by the business owner, this field determines a staff member’s weight when sorting. Use this field to sort staff members on your interface. |
| `providerIDs` | `string[] \| undefined` | Optional | A list of providerIDs for the staff.  In the US it is one per staff and is numeric, otherwise it can be a list and is alpha-numeric<br>for more information see <a href=" https://support.mindbodyonline.com/s/article/204075743-Provider-IDs?language=en_US" target="blank">Provider IDs</a> |
| `notes` | `string \| undefined` | Optional | The staff member private notes. |
| `empID` | `string \| undefined` | Optional | The custom staff ID assigned to the staff member. |

## Example (as JSON)

```json
{
  "FirstName": "FirstName2",
  "LastName": "LastName2",
  "Email": "Email2",
  "IsMale": false,
  "HomePhone": "HomePhone6",
  "WorkPhone": "WorkPhone8",
  "MobilePhone": "MobilePhone2"
}
```

