# Users - Group Membership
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
<GroupRole> ::= owner|manager|member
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
It takes one API call to get the list of groups to which a user belongs and one API call per group to get the user's role.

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

### Examples
```
$ gam users testuser1,testuser2 show groups
User: testuser1@domain.com, Show maximum of 6 Groups (1/2)
  Group: testgroup1@domain.com, Role: OWNER (1/6)
  Group: testgroup2@domain.com, Role: MEMBER (2/6)
  Group: testgroup3@domain.com, Role: MEMBER (3/6)
  Group: testgroup@domain.net, Role: MEMBER (4/6)
  Group: testgroup@domain.com, Role: MEMBER (5/6)
  Group: testnet@domain.net, Role: MEMBER (6/6)
User: testuser2@domain.com, Show maximum of 3 Groups (2/2)
  Group: testgroup2@domain.com, Role: OWNER (1/3)
  Group: testgroup3@domain.com, Role: MEMBER (2/3)
  Group: testgroup@domain.com, Role: MEMBER (3/3)

$ gam users testuser1,testuser2 print groups
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,OWNER
testuser1@domain.com,testgroup2@domain.com,MEMBER
testuser1@domain.com,testgroup3@domain.com,MEMBER
testuser1@domain.com,testgroup@domain.net,MEMBER
testuser1@domain.com,testgroup@domain.com,MEMBER
testuser1@domain.com,testnet@domain.net,MEMBER
testuser2@domain.com,testgroup2@domain.com,OWNER
testuser2@domain.com,testgroup3@domain.com,MEMBER
testuser2@domain.com,testgroup@domain.com,MEMBER

$ gam users testuser1,testuser2 show groups roles owner
User: testuser1@domain.com, Show maximum of 6 Groups (1/2)
  Group: testgroup1@domain.com, Role: OWNER (1/6)
User: testuser2@domain.com, Show maximum of 3 Groups (2/2)
  Group: testgroup2@domain.com, Role: OWNER (1/3)

$ gam users testuser1,testuser2 print groups roles owner
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,OWNER
testuser2@domain.com,testgroup2@domain.com,OWNER

$ gam users testuser1,testuser2 show groups domain domain.net
User: testuser1@domain.com, Show maximum of 2 Groups (1/2)
  Group: testgroup@domain.net, Role: MEMBER (1/2)
  Group: testnet@domain.net, Role: MEMBER (2/2)
User: testuser2@domain.com, Show maximum of 0 Groups (2/2)

$ gam users testuser1,testuser2 print groups domain domain.net
User,Group,Role
testuser1@domain.com,testgroup@domain.net,MEMBER
testuser1@domain.com,testnet@domain.net,MEMBER
```