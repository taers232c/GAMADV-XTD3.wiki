# Permission Matches
- [Python Regular Expressions](Python-Regular-Expressions)
- [Definitions](#definitions)

## Definitions
```
<Time> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute>:<Second>[.<MilliSeconds>](Z|(+|-(<Hour>:<Minute>))) |
        (+|-)<Number>(m|h|d|w|y) |
        never|
        now|today
<DriveFileACLRole> ::=
        commenter|
        contentmanager|fileorganizer|
        contributor|editor|writer|
        manager|organizer|owner|
        reader|viewer
<DriveFileACLType> ::= anyone|domain|group|user
```
In the `print/show filecounts/filelists/filetree` commands you can limit the files counted/displayed by specifying permissions
that the file must/must not have.

Permission matching is expensive on Team Drives as retrieving the permissions requires a separate API call per file.
```
<PermissionMatch> ::=
        permissionmatch|pm [not]
            [type <DriveFileACLType>] [role <DriveFileACLRole>]
            [allowfilediscovery|withlink <Boolean>]
            [emailaddress <RegularExpression>] [domain <RegularExpression>]
            [name|displayname <RegularExpression>]
            [expirationstart <Time>] [expirationend <Time>]
            [deleted <Boolean>]
        endmatch|em
<PermissionMatchMode> ::=
        permissionmatchmode|pmm or|and
<PermissionMatchAction> ::=
        permissionmatchaction|pma process|skip
```
You can define multiple permission matches; each match specifies a set of required fields/values. By default, a permission
matches if all of its fields/values match the required fields/values. You can negate the match with `not`.

* `permissionmatch` - Start of permission match definition.
* `not` - Negate the match.
* `type <DriveFileACLType>` - The type of the grantee.
* `role <DriveFileACLRole>` - The role granted by this permission.
* `allowfilediscovery|withlink <Boolean>` - Whether a link is required or whether the file can be discovered through search.
* `emailaddress <RegularExpression>` - For types user and group, the required email address.
* `domain <RegularExpression>` - For type domain, the required domain name. For types user and group, the required domain name in the email address.
* `name|displayname <RegularExpression>` - For types domain, user and group, the displayable name.
* `expirationstart <Time>` - For types user and group, will the permission expire on or after <Time>.
* `expirationend <Time>` - For types user and group, will the permission expire before or on <Time>.
* `deleted <Boolean>` - For types user and groups, has the user or droup been deleted.
* `endmatch` - End of permission match definition

* `permissionmatchmode or` - If any <PermissionMatch> matches, then there is a permissions match. This is the default.
* `permissionmatchmode and` - If all <PermissionMatch> match, then there is a permissions match.

* `permissionmatchaction process` - If the permissions match, count/display the file. This is the default.
* `permissionmatchaction skip` - If the permissions match, do not count/display the file.

### Examples
Process all files with permissions type anyone:
```
permissionmatch type anyone endmatch
```

Process all files except those with permissions type anyone:
```
permissionmatch type anyone endmatch
permissionmatchaction skip
```
Process all files with write access for group@domain.com or user@domain.com:
```
permissionmatch role writer type group emailaddress group@domain.com endmatch
permissionmatch role writer type user emailaddress user@domain.com endmatch
```
Process all files with write access for group@domain.com and user@domain.com:
```
permissionmatch role writer type group emailaddress group@domain.com endmatch
permissionmatch role writer type user emailaddress user@domain.com endmatch
permissionmatchmode and
```
Process all files where neither user1@domain.com or user2@domain.com have access:
```
permissionmatch type user emailaddress user1@domain.com endmatch
permissionmatch type user emailaddress user2@domain.com endmatch
permissionmatchaction skip
```
or you can use regular expressions
```
permissionmatch type user emailaddress "user[1|2]@domain.com" endmatch
permissionmatchaction skip
```
Process all files shared with group group@domain.com and not shared with user user@domain.com:
```
pm type group emailaddress group@domain.com em pm not type user user@domain.com em pmm and
```

Process all files shared with domain.com either directly or via a user or group.
```
pm domain domain.com em pm emailaddress ".*@domain.com" em
```
