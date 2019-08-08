# Users - Groups
- [Definitions](#definitions)
- [Collections of Users](Collections-of-Users)
- [Add users to groups](#add-users-to-groups)
- [Delete users from groups](#delete-users-from-groups)
- [Display users group membership](#display-users-group-membership)

## Definitions
```
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<UniqueID> ::= uid:<String>
<GroupItem> ::= <EmailAddress>|<UniqueID>|<String>
<GroupList> ::= "<GroupItem>(,<GroupItem>)*"
<GroupEntity> ::= <GroupList> | <FileSelector> | <CSVkmdSelector> | <CSVDataSelector>
<GroupRole> :;= owner|manager|member
<GroupRoleList> ::= "<GroupRole>(,<GroupRole>)*"
```
## Add users to groups
```
gam <UserTypeEntity> add group|groups [member|manager|owner] <GroupEntity>
```
Add each user in `<UserTypeEntity>` to all of the groups specified by `<GroupEntity>` with the given role; if no role is specified, the user will be added as a member.
### Example
Add users Tom and Jerry to the tech support group.
```
gam users tom@domain.com,jerry@domain.com add groups techsupport@domain.com
```

## Delete users from groups
```
gam <UserTypeEntity> delete|del group|groups [<GroupEntity>]
```
Delete each user in `<UserTypeEntity>` from all of the groups specified by `<GroupEntity>`; if `<GroupEntity>` is not specified, the user will be deleted from all groups of which it is a member.
## Example
Delete user Billy from all groups of which he is a member.
```
gam user billy@domain.com delete groups
```

## Display users group membership
Display data in CSV format.
```
gam <UserTypeEntity> print groups [roles <GroupRoleList>] [domain <DomainName>] [todrive <ToDriveAttributes>*]
```
Display data as an indented list.
```
gam <UserTypeEntity> show groups [roles <GroupRoleList>] [domain <DomainName>]
```
By default, all groups to which a member belongs are displayed, these options allow selection of subsets of groups:
* `roles <GroupRoleList>` - Limit display to those groups for which the user has a specific role
* `domain <DomainName>` - Limit display to groups in the domain `<DomainName>`
