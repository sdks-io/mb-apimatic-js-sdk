
# Staff 1

## Structure

`Staff1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `bigint \| undefined` | Optional | The ID assigned to the staff member. |
| `firstName` | `string \| undefined` | Optional | The staff member’s first name. |
| `lastName` | `string \| undefined` | Optional | The staff member’s last name. |
| `displayName` | `string \| undefined` | Optional | The display name of the staff member. |
| `email` | `string \| undefined` | Optional | The staff member’s email address. |
| `bio` | `string \| undefined` | Optional | The staff member’s biography. This string contains HTML. |
| `address` | `string \| undefined` | Optional | The address of the staff member who is teaching the class. |
| `address2` | `string \| undefined` | Optional | The address2 of the staff member who is teaching the class. |
| `city` | `string \| undefined` | Optional | The staff member’s city. |
| `state` | `string \| undefined` | Optional | The staff member’s state. |
| `postalCode` | `string \| undefined` | Optional | The staff member’s postal code. |
| `foreignZip` | `string \| undefined` | Optional | The staff member’s Foreign Zip code. |
| `country` | `string \| undefined` | Optional | The staff member’s country. |
| `workPhone` | `string \| undefined` | Optional | The staff member’s work phone number. |
| `homePhone` | `string \| undefined` | Optional | The staff member’s home phone number. |
| `cellPhone` | `string \| undefined` | Optional | The staff member’s mobile phone number. |
| `active` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is Active.<br>When `false`, indicates that the staff member is not Active. |
| `isSystem` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is a system .<br>When `false`, indicates that the staff member is not system. |
| `smodeId` | `number \| undefined` | Optional | The Staff's Smode Id |
| `appointmentTrn` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member offers appointments.<br>When `false`, indicates that the staff member does not offer appointments. |
| `alwaysAllowDoubleBooking` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member can be scheduled for overlapping services.<br>When `false`, indicates that the staff can only be scheduled for one service at a time in any given time-frame. |
| `independentContractor` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is an independent contractor.<br>When `false`, indicates that the staff member is not an independent contractor. |
| `imageUrl` | `string \| undefined` | Optional | The URL of the staff member’s image, if one has been uploaded. |
| `isMale` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member is male.<br>When `false`, indicates that the staff member is female. |
| `reservationTrn` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member offers Reservation.<br>When `false`, indicates that the staff member does not offer Reservation. |
| `sortOrder` | `number \| undefined` | Optional | If configured by the business owner, this field determines a staff member’s weight when sorting. Use this field to sort staff members on your interface. |
| `multiLocationPermission` | `boolean \| undefined` | Optional | When `true`, indicates that the staff member has Multi Location Permission.<br>When `false`, indicates that the staff member does not has Multi Location Permission. |
| `name` | `string \| undefined` | Optional | The staff member’s name. |
| `providerIDs` | `string[] \| undefined` | Optional | A list of ProviderIds for the staff. |
| `staffSettings` | [`StaffSetting \| undefined`](../../doc/models/staff-setting.md) | Optional | contains the information about the staff settings. |
| `rep` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is sales Rep 1 else `false`. |
| `rep2` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is sales Rep 2 else `false`. |
| `rep3` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is sales Rep 3 else `false`. |
| `rep4` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is sales Rep 4 else `false`. |
| `rep5` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is sales Rep 5 else `false`. |
| `rep6` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is sales Rep 6 else `false`. |
| `assistant` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is assistant.<br>When `false`, indicates that the staff is not assistant. |
| `assistant2` | `boolean \| undefined` | Optional | When `true`, indicates that the staff is assistant2.<br>When `false`, indicates that the staff is not assistant2. |
| `employmentStart` | `string \| undefined` | Optional | The start date of employment. |
| `employmentEnd` | `string \| undefined` | Optional | The end date of employment. |
| `empID` | `string \| undefined` | Optional | The custom staff ID assigned to the staff member. |
| `appointments` | [`Appointment1[] \| undefined`](../../doc/models/appointment-1.md) | Optional | A list of appointments for the staff. |
| `unavailabilities` | [`Unavailability1[] \| undefined`](../../doc/models/unavailability-1.md) | Optional | A list of unavailabilities for the staff. |
| `availabilities` | [`Availability1[] \| undefined`](../../doc/models/availability-1.md) | Optional | A list of availabilities for the staff. |
| `loginLocations` | [`Location1[] \| undefined`](../../doc/models/location-1.md) | Optional | A list of LoginLocations for the staff |

## Example (as JSON)

```json
{
  "Id": 94,
  "FirstName": "FirstName6",
  "LastName": "LastName4",
  "DisplayName": "DisplayName8",
  "Email": "Email6"
}
```

