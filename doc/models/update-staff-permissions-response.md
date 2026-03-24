
# Update Staff Permissions Response

## Structure

`UpdateStaffPermissionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGroup` | [`StaffPermissionGroup \| undefined`](../../doc/models/staff-permission-group.md) | Optional | - |

## Example (as JSON)

```json
{
  "UserGroup": {
    "PermissionGroupName": "PermissionGroupName8",
    "IpRestricted": false,
    "AllowedPermissions": [
      "ViewAppointmentSchedule",
      "ManageClassNotes"
    ],
    "DeniedPermissions": [
      "CashDrawerReportAnyDate",
      "DailyCloseoutReport"
    ]
  }
}
```

