Membership filters for the group membership of the current user for a specific field.


1-“SPWeb.AllUsers”  :  this value is used to identify the tasks assigned to users (not groups)
 > = Field contains users and not groups

2-“SPGroup” :  using this parameter  you must add the group ID like that:

<Membership Type=”SPGroup”  ID=”7″>

This parameter will return list of tasks assigned to members of this group.

> Where the field contains the specified group

3-“SPWeb.Groups” :  The tasks assigned to the group site collection appear but not the tasks assigned to specific groups site.

> Where the field is assigned to the group site collection????

4-“CurrentUserGroups ”  :  The tasks assigned to the current user groups will appear but not tasks assigned directly to the user.

> Field contains groups that the current user has

5-“SPWeb.Users”  :  Tasks assigned to users who have received rights to the site directly (not through a group).

> Field contains assignmen to the user by the user and not by group

-----------------------------------

## SQL Test Queries - Membership #001

> Get all rows where the querying user is member of a group specified in the `AssignedTo` field

1. "`SELECT * FROM List1 WHERE AssignedTo`", `[camlsql.membership('CurrentUserGroups')]`

```
TBB
```

## SQL Test Queries - Membership #002

> Get all rows where the querying user is member of a group specified in the `AssignedTo` field

1. "`SELECT * FROM List1 WHERE AssignedTo`", `[camlsql.membership('CurrentUserGroups')]`

```
TBB
```
