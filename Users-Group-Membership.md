# Users - Group Membership
- [Definitions](#definitions)
- [Collections of Users](Collections-of-Users)
- [Add users to groups](#add-users-to-groups)
- [Delete users from groups](#delete-users-from-groups)
- [Synchronoze users group membership](#synchronoze-users-group-membership)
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
Add each user in `<UserTypeEntity>` to all of the groups specified by `([<GroupRole>] <GroupEntity>)+`.
If `<GroupRole>` is not specified, `member` is assumed.
```
gam <UserTypeEntity> add group|groups ([<GroupRole>] <GroupEntity>)+
```

### Basic Example
```
$ gam user testuser1@domain.com add groups owner testgroup1@domain.com manager testgroup2@domain.com member testgroup3@domain.com,testgroup4@domain.com
User: testuser1@domain.com, Add to 4 Groups
  Group: testgroup1@domain.com, Owner: testuser1@domain.com, Added (1/4)
  Group: testgroup2@domain.com, Manager: testuser1@domain.com, Added (2/4)
  Group: testgroup3@domain.com, Member: testuser1@domain.com, Added (3/4)
  Group: testgroup4@domain.com, Member: testuser1@domain.com, Added (4/4)

```
### Advanced Example
Use a CSV file to specify users, groups and roles.
```
$ more UserGroupRole.csv
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,owner
testuser1@domain.com,testgroup2@domain.com,manager
testuser1@domain.com,testgroup3@domain.com,member
testuser1@domain.com,testgroup4@domain.com,member
testuser2@domain.com,testgroup1@domain.com,member
testuser2@domain.com,testgroup2@domain.com,manager
testuser3@domain.com,testgroup1@domain.com,member
testuser3@domain.com,testgroup2@domain.com,owner
$ gam csvkmd users UserGroupRole.csv keyfield User subkeyfield Role datafield Group add groups csvdata Group
User: testuser1@domain.com, Add to 1 Group as OWNER (1/3)
  Group: testgroup1@domain.com, Owner: testuser1@domain.com, Added
User: testuser1@domain.com, Add to 1 Group as MANAGER (1/3)
  Group: testgroup2@domain.com, Manager: testuser1@domain.com, Added
User: testuser1@domain.com, Add to 2 Groups as MEMBER (1/3)
  Group: testgroup3@domain.com, Member: testuser1@domain.com, Added (1/2)
  Group: testgroup4@domain.com, Member: testuser1@domain.com, Added (2/2)
User: testuser2@domain.com, Add to 1 Group as MEMBER (2/3)
  Group: testgroup1@domain.com, Member: testuser2@domain.com, Added
User: testuser2@domain.com, Add to 1 Group as MANAGER (2/3)
  Group: testgroup2@domain.com, Manager: testuser2@domain.com, Added
User: testuser3@domain.com, Add to 1 Group as MEMBER (3/3)
  Group: testgroup1@domain.com, Member: testuser3@domain.com, Added
User: testuser3@domain.com, Add to 1 Group as OWNER (3/3)
  Group: testgroup2@domain.com, Owner: testuser3@domain.com, Added
```

## Delete users from groups
Delete each user in `<UserTypeEntity>` from all of the groups specified by `<GroupEntity>`.
If `<GroupEntity>` is not specified, the user will be deleted from all groups of which it is a member.
```
gam <UserTypeEntity> delete|del group|groups [<GroupEntity>]
```
### Basic Example
```
$ gam user testuser1@domain.com delete groups
User: testuser1@domain.com, Delete from 4 Groups
  Group: testgroup1@domain.com, Member: testuser1@domain.com, Deleted (1/4)
  Group: testgroup2@domain.com, Member: testuser1@domain.com, Deleted (2/4)
  Group: testgroup3@domain.com, Member: testuser1@domain.com, Deleted (3/4)
  Group: testgroup4@domain.com, Member: testuser1@domain.com, Deleted (4/4)
```
### Advanced Example
Use a CSV file to specify users and groups.
```
$ more UserGroupRole.csv
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,owner
testuser1@domain.com,testgroup2@domain.com,manager
testuser1@domain.com,testgroup3@domain.com,member
testuser1@domain.com,testgroup4@domain.com,member
testuser2@domain.com,testgroup1@domain.com,member
testuser2@domain.com,testgroup2@domain.com,manager
testuser3@domain.com,testgroup1@domain.com,member
testuser3@domain.com,testgroup2@domain.com,owner
$ gam csvkmd users UserGroupRole.csv keyfield User datafield Group delete groups csvdata Group
User: testuser1@domain.com, Delete from 4 Groups (1/3)
  Group: testgroup1@domain.com, Member: testuser1@domain.com, Deleted (1/4)
  Group: testgroup2@domain.com, Member: testuser1@domain.com, Deleted (2/4)
  Group: testgroup3@domain.com, Member: testuser1@domain.com, Deleted (3/4)
  Group: testgroup4@domain.com, Member: testuser1@domain.com, Deleted (4/4)
User: testuser2@domain.com, Delete from 2 Groups (2/3)
  Group: testgroup1@domain.com, Member: testuser2@domain.com, Deleted (1/2)
  Group: testgroup2@domain.com, Member: testuser2@domain.com, Deleted (2/2)
User: testuser3@domain.com, Delete from 2 Groups (3/3)
  Group: testgroup1@domain.com, Member: testuser3@domain.com, Deleted (1/2)
  Group: testgroup2@domain.com, Member: testuser3@domain.com, Deleted (2/2)
```
## Synchronoze users group membership
For each user in `<UserTypeEntity>` get their current group membership and do adds and deletes as necessary to match `([<GroupRole>] <GroupEntity>)+`.
If `<GroupRole>` is not specified, `member` is assumed.
```
gam <UserTypeEntity> sync group|groups ([<GroupRole>] <GroupEntity>)+
```
### Basic Example
```
# Current membership                                                                                                                                                                                                                                                                                                           
$ gam user testuser1@domain.com print groups
User,Group,Role
testuser1@domain.com,testgroup2@domain.com,MEMBER
testuser1@domain.com,testgroup3@domain.com,MEMBER
testuser1@domain.com,testgroup4@domain.com,MEMBER
testuser1@domain.com,testgroup5@domain.com,MEMBER
# Desired membership                                                                                                                                                                                                                                                                                                           
$ gam user testuser1@domain.com sync groups owner testgroup1@domain.com manager testgroup2@domain.com member testgroup3@domain.com,testgroup4@domain.com
User: testuser1@domain.com, Remove from 1 Group
  Group: testgroup5@domain.com, Member: testuser1@domain.com, Removed
User: testuser1@domain.com, Add to 1 Group
  Group: testgroup1@domain.com, Owner: testuser1@domain.com, Added
User: testuser1@domain.com, Update in 1 Group
  Group: testgroup2@domain.com, Manager: testuser1@domain.com, Updated
# Result                                                                                                                                                                                                                                                                                                                       
$ gam user testuser1@domain.com print groups
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,OWNER
testuser1@domain.com,testgroup2@domain.com,MANAGER
testuser1@domain.com,testgroup3@domain.com,MEMBER
testuser1@domain.com,testgroup4@domain.com,MEMBER
```
### Advanced Example
```
# Current membership
$ gam csvkmd users UserGroupRole.csv keyfield User print groups
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,OWNER
testuser1@domain.com,testgroup2@domain.com,MANAGER
testuser1@domain.com,testgroup3@domain.com,MEMBER
testuser1@domain.com,testgroup4@domain.com,MEMBER
testuser1@domain.com,testgroup5@domain.com,MEMBER
testuser2@domain.com,testgroup1@domain.com,MEMBER
testuser2@domain.com,testgroup2@domain.com,MEMBER
testuser3@domain.com,testgroup1@domain.com,MEMBER
# Desired membership
$ more UserGroupRole.csv
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,owner
testuser1@domain.com,testgroup2@domain.com,manager
testuser1@domain.com,testgroup3@domain.com,member
testuser1@domain.com,testgroup4@domain.com,member
testuser2@domain.com,testgroup1@domain.com,member
testuser2@domain.com,testgroup2@domain.com,manager
testuser3@domain.com,testgroup1@domain.com,member
testuser3@domain.com,testgroup2@domain.com,owner
# Perform sync
$ gam csvkmd users UserGroupRole.csv keyfield User subkeyfield Role datafield Group sync groups csvdata Group
User: testuser1@domain.com, Remove from 1 Group (1/3)
  Group: testgroup5@domain.com, Member: testuser1@domain.com, Removed
User: testuser2@domain.com, Update in 1 Group (2/3)
  Group: testgroup2@domain.com, Manager: testuser2@domain.com, Updated
User: testuser3@domain.com, Add to 1 Group (3/3)
  Group: testgroup2@domain.com, Owner: testuser3@domain.com, Added
# Result
$ gam csvkmd users UserGroupRole.csv keyfield User print groups
User,Group,Role
testuser1@domain.com,testgroup1@domain.com,OWNER
testuser1@domain.com,testgroup2@domain.com,MANAGER
testuser1@domain.com,testgroup3@domain.com,MEMBER
testuser1@domain.com,testgroup4@domain.com,MEMBER
testuser2@domain.com,testgroup1@domain.com,MEMBER
testuser2@domain.com,testgroup2@domain.com,MANAGER
testuser3@domain.com,testgroup1@domain.com,MEMBER
testuser3@domain.com,testgroup2@domain.com,OWNER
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