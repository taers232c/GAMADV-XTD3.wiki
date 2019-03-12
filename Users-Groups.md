# Users - Groups
- [Definitions](#definitions)
- [Collections of Users](Collections-of-Users)
- [Add users to groups](#add-users-to-groups)
- [Delete users from groups](#delete-users-from-groups)
- [Examples](#examples)

## Definitions
```
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<UniqueID> ::= uid:<String>
<GroupItem> ::= <EmailAddress>|<UniqueID>|<String>
<GroupList> ::= "<GroupItem>(,<GroupItem>)*"
<GroupEntity> ::= <GroupList> | <FileSelector> | <CSVkmdSelector> | <CSVDataSelector>
```
## Add users to groups
```
gam <UserTypeEntity> add group|groups [member|manager|owner] <GroupEntity>
```
Add each user in `<UserTypeEntity>` to all of the groups specified by `<GroupEntity>` with the given role; if no role is specified, the user will be added as a member.
## Delete users from groups
```
gam <UserTypeEntity> delete|del group|groups [<GroupEntity>]
```
Delete each user in `<UserTypeEntity>` from all of the groups specified by `<GroupEntity>`; if `<GroupEntity>` is not specified, the user will be deleted from all groups of which it is a member.
## Examples
Add users Tom and Jerry to the tech support group.
```
gam users tom@domain.com,jerry@domain.com add groups techsupport@domain.com
```

Delete user Billy from all groups of which he is a member.
```
gam user billy@domain.com delete groups
```
