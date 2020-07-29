# Users - Shared/Team Drives
- [API documentation](#api-documentation)
- [Query documentation](#query-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Display Team Drive themes](#display-team-drive-themes)
- [Manage Team Drives](#manage-team-drives)
  - [Create a Team Drive](#create-a-team-drive)
  - [Update Team Drive settings](#update-team-drive-settings)
  - [Delete a Team Drive](#delete-a-team-drive)
  - [Change Team Drive visibility](#change-team-drive-visibility)
- [Display Team Drives](#display-team-drives)
- [Manage Team Drive access](#manage-team-drive-access)
- [Display Team Drive access](#display-team-drive-access)
- [Delete empty folders on a Team Drive](#delete-empty-folders-on-a-team-drive)
- [Empty the trash on a Team Drive](#empty-the-trash-on-a-team-drive)
- [Commands not applicable to Team Drives](#commands-not-applicable-to-team-drives)

## API documentation
* https://developers.google.com/drive/v3/reference/files
* https://developers.google.com/drive/v3/web/manage-teamdrives#managing_team_drives_for_domain_administrators

## Query documentation
* https://developers.google.com/drive/api/v3/search-shareddrives

## Definitions
```
<DriveFileACLRole> ::=
        commenter|contentmanager|editor|fileorganizer|organizer|owner|reader|writer
<DriveFileACLType> ::= anyone|domain|group|user
<DriveFilePermission> ::=
        anyone|anyonewithlink|
        user:<EmailAddress>|group:<EmailAddress>|
        domain:<DomainName>|domainwithlink:<DomainName>;<DriveFileACLRole>
<DriveFilePermissionID> ::=
        anyone|anyonewithlink|id:<String>
<DriveFilePermissionIDorEmail> ::=
        <DriveFilePermissionID>|<EmailAddress>
<DriveFilePermissionList> ::=
        "<DriveFilePermission>(,<DriveFilePermission)*"
<DriveFilePermissionIDList> ::=
        "<DriveFilePermissionID>(,<DriveFilePermissionID>)*"
<DriveFilePermissionEntity> ::=
         <DriveFilePermissionList> |
         (json [charset <Charset>] <JSONData>)|(json file <FileName> [charset <Charset>]) |
         <FileSelector> |
         <CSVFileSelector> |
         <CSVkmdSelector> |
         <CSVDataSelector>
<DriveFilePermissionIDEntity> ::=
         <DriveFilePermissionIDList> |
         (json [charset <Charset>] <JSONData>)|(json file <FileName> [charset <Charset>]) |
         <FileSelector> |
         <CSVFileSelector> |
         <CSVkmdSelector> |
         <CSVDataSelector>

<TeamDriveACLRole> ::= commenter|contentmanager|fileorganizer|organizer|reader|writer
<TeamDriveACLRoleList> ::= "<TeamDriveACLRole>(,<TeamDriveACLRole>)*"
<TeamDriveID> ::= <String>
<TeamDriveName> ::= <String>
<TeamDriveEntity> ::=
        <TeamDriveID>|
        (teamdriveid <TeamDriveID>)|(teamdriveid:<TeamDriveID>)|
        (teamdrive <TeamDriveName>)|(teamdrive:<TeamDriveName>)

<TeamDriveFieldName> ::=
        backgroundimagefile|
        backgroundimagelink|
        capabilities|
        colorrgb|
        createdtime|
        id|
        name|
        themeid
<TeamDriveFieldNameList> ::= "<TeamDriveFieldName>(,<TeamDriveFieldName>)*"

<TeamDriveIDEntity> ::= (teamdriveid <DriveFileItem>) | (teamdriveid:<DriveFileItem>)
<TeamDriveNameEntity> ::= (teamdrive <TeamDriveName>) | (teamdrive:<TeamDriveName>)
<TeamDriveFileNameEntity> ::= (teamdrivefilename <DriveFileName>) | (teamdrivefilename:<DriveFileName>)
<TeamDriveFileQueryEntity> ::= (teamdrivequery <QueryDriveFile>) | (teamdrivequery:<QueryDriveFile>)
<TeamDriveFileQueryShortcut> ::=
	all_files | all_folders | all_google_files | all_non_google_files | all_items

<TeamDriveFileEntity> ::=
	<TeamDriveIDEntity> [<TeamDriveFileQueryShortcut>] |
	<TeamDriveNameEntity> [<TeamDriveFileQueryShortcut>] |
	<TeamDriveFileNameEntity> |
        <TeamDriveFileQueryEntity> |
	<FileSelector> | <CSVkmdSelector> | <CSVSubkeySelector>) | <CSVDataSelector>)

<TeamDriveRestrictionsSubfieldName> ::=
        adminmanagedrestrictions|
        copyrequireswriterpermission|
        domainusersonly|
        drivemembersonly|teammembersonly
```
## Display Team Drive themes
```
gam <UserTypeEntity> show teamdrivethemes
```
## Manage Team Drives

## Create a Team Drive
The user that creates a Team Drive is given the permission role organizer for the Team Drive,
```
gam <UserTypeEntity> create teamdrive <Name>
        [(theme|themeid <String>)|
         ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
        (<TeamDriveRestrictionsSubfieldName> <Boolean>)*
        [hide <Boolean>]
        [csv [todrive <ToDriveAttribute>*]] [returnidonly]
```
* `themeid` - a Team Drive themeId obtained from `show teamdrivethemes`
* `customtheme` - set the backgroundImageFile property described here:  https://developers.google.com/drive/v3/reference/teamdrives
* `color` - set the Team Drive color
* `<TeamDriveRestrictionsSubfieldName> <Boolean>` - Set Team Drive Restrictions
* `hide <Boolean>` - Set Team Drive visibility

By default, the user and Team Drive id values are displayed on stdout.
* `csv [todrive <ToDriveAttribute>*]` - Write user, Team Drive name and ID values to a CSV file.
* `returnidonly` - Display just the ID of the created Team Drive as output
When either of these options is chosen, no infomation about Team Drive restrictions or hiding will be displayed.

To retrieve the Team Drive ID with `returnidonly`:
```
Linux/MacOS
teamDriveId=`gam user user@domain.com create teamdrive ... returnidonly`
Windows PowerShell
$teamDriveId = & gam user user@domain.com create teamdrive ... returnidonly`
```

## Update Team Drive settings

This command is used to set basic Team Drive settings.
```
gam <UserTypeEntity> update teamdrive <TeamDriveEntity> [adminaccess|asadmin] [name <Name>]
        [(theme|themeid <String>)|
         ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
        (<TeamDriveRestrictionsSubfieldName> <Boolean>)*
```
* `themeid` - a Team Drive themeId obtained from `show teamdrivethemes`
* `customtheme` - set the backgroundImageFile property described here:  https://developers.google.com/drive/v3/reference/teamdrives
* `color` - set the Team Drive color
* `<TeamDriveRestrictionsSubfieldName> <Boolean>` - Set Team Drive Restrictions
* `hide <Boolean>` - Set Team Drive visibility

## Delete a Team Drive
```
gam <UserTypeEntity> delete teamdrive <TeamDriveEntity>
```

## Change Team Drive visibility
```
gam <UserTypeEntity> hide teamdrive <TeamDriveEntity>
gam <UserTypeEntity> unhide teamdrive <TeamDriveEntity>
```
## Display Team Drives
```
gam <UserTypeEntity> show teamdriveinfo <TeamDriveEntity>
gam <UserTypeEntity> info teamdrive <TeamDriveEntity>
        [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> show teamdriveinfo <TeamDriveEntity>
        [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> show teamdrives
        [matchname <RegularExpression>] (role|roles <TeamDriveACLRoleList>)*
        [fields <TeamDriveFieldNameList>] [formatjson]
```
By default, Gam displays all Teams Drives accessible by the user.
* `matchname <RegularExpression>` - Display Team Drives with names that match a pattern.
* `(role|roles <TeamDriveACLRoleList>)* - Display Team Drives where the user has one of the specified roles.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.
```
gam <UserTypeEntity> print teamdrives [todrive <ToDriveAttribute>*]
        [matchname <RegularExpression>] (role|roles <TeamDriveACLRoleList>)*
        [fields <TeamDriveFieldNameList>] [formatjson [quotechar <Character>]]
```
By default, Gam displays all Teams Drives accessible by the user.
* `matchname <RegularExpression>` - Display Team Drives with names that match a pattern.
* `(role|roles <TeamDriveACLRoleList>)* - Display Team Drives where the user has one of the specified roles.

The Google Drive API does not list roles for Team Drives so GAM generates a role from the capabilities:
* `commenter - canComment: True, canEdit: False`
* `fileOrganizer - canAddChildren: True, canManageMembers: False`
* `organizer - canManageMembers: True`
* `reader - canCopy': True, canComment: False`
* `writer - canEdit: True, canManageMembers: False`

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Manage Team Drive access
These commands must be issued by a user with Team Drive permission role organizer.
### Process single ACLs.
```
gam <UserTypeEntity> add drivefileacl <DriveFileEntity>
        anyone|(user <UserItem>)|(group <GroupItem>)|(domain <DomainName>)
	(role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])]
        [expires|expiration <Time>] [sendemail] [emailmessage <String>] [showtitles]
gam <UserTypeEntity> update drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail>
	(role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])]
        [expires|expiration <Time>] [removeexpiration [<Boolean>]] [showtitles]
gam <UserTypeEntity> delete drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail>
        [showtitles]
```
By default, when an ACL is added/updated, GAM outputs details of the ACL. The `nodetails` option
suppresses this output.

By default, the file ID is displayed in the output; to see the file name, use the 'showtitles`
option; this requires an additional API call per file.

### Process multiple ACLs.
```
gam <UserTypeEntity> add permissions <DriveFileEntity> <DriveFilePermissionEntity>
        [expires|expiration <Time>] [sendemail] [emailmessage <String>]
        <PermissionMatch>* [<PermissionMatchAction>]
gam <UserTypeEntity> delete permissions <DriveFileEntity> <DriveFilePermissionIDEntity>
        <PermissionMatch>* [<PermissionMatchAction>]
```
Permission matching only applies when the `(json [charset <Charset>] <JSONData>)|(json file <FileName> [charset <Charset>])`
variant of `<DriveFilePermissionEntity>` and `<DriveFilePermissionIDEntity>` is used.

When adding permissions from JSON data, there is a default match: `pm not role owner em` that disables ownership changes.
If you want to process all permissions, enter `pm em` to clear the default match.

When adding permissions from JSON data, permissions with `deleted` true are never processed.

When deleting permissions from JSON data, permissions with role `owner` true are never processed.

## Display Team Drive access
These commands must be issued by a user with Team Drive permission role organizer.
```
gam <UserTypeEntity> show drivefileacl <DriveFileEntity>
        [oneitemperrow] [showtitles] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        <PermissionMatch>* [<PermissionMatchAction>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [formatjson] [adminaccess|asadmin]
gam <UserTypeEntity> print drivefileacls <DriveFileEntity> [todrive <ToDriveAttribute>*]
        [oneitemperrow] [showtitles] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        <PermissionMatch>* [<PermissionMatchAction>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [formatjson [quotechar <Character>]] [adminaccess|asadmin]
        
gam <UserTypeEntity> show teamdriveacls
        [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [user|group <EmailAddress> [checkgroups]] (role|roles <TeamDriveACLRoleList>)*
        [oneitemperrow] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        [formatjson [quotechar <Character>]]
gam <UserTypeEntity> print teamdriveacls [todrive <ToDriveAttribute>*]
        [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [user|group <EmailAddress> [checkgroups]] (role|roles <TeamDriveACLRoleList>)*
        [oneitemperrow] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        [formatjson [quotechar <Character>]]
```
By default, all Team Drives are displayed; use the following options to select a subset of Team Drives:
* `matchname <RegularExpression>` - Retrieve Team Drives with names that match a pattern.
* `user|group <EmailAddress> [checkgroups]` - Display ACLs for the specified `<EmailAddress>` only; if there is no ACL for `<EmailAddress>` and `checkgroups` is specified, display any ACLs for groups that have `<EmailAddress>` as a member.
* `role|roles <TeamDriveACLRoleList>` - Display ACLs for the specified roles only.

When `oneitemperrow` is specified, each ACL is output on a separate row/line with the matching Team Drive id and name. This simplifies processing the CSV file with subsequent Gam commands.

## Delete empty folders on a Team Drive
This command must be issued by a user with Team Drive permission role organizer.
```
gam <UserTypeEntity> delete emptydrivefolders <TeamDriveEntity>
```
## Empty the trash on a Team Drive
This command must be issued by a user with Team Drive permission role organizer.
```
gam <UserTypeEntity> empty drivetrash <TeamDriveEntity>
```
## Commands not applicable to Team Drives
```
    gam <UserTypeEntity> transfer drive <UserItem> [keepuser]
    gam <UserTypeEntity> transfer ownership <DriveFileEntity> <UserItem> [includetrashed] (orderby <DriveOrderByFieldName> [ascending|descending])* [preview] [filepath] [todrive <ToDriveAttribute>*]
    gam <UserTypeEntity> claim ownership <DriveFileEntity> [skipids <DriveFileEntity>] [skipusers <UserTypeEntity>] [subdomains <DomainNameEntity>] [includetrashed] [restricted [<Boolean>]] [writerscantshare [<Boolean>]] [preview] [filepath] [todrive <ToDriveAttribute>*]
    gam <UserTypeEntity> collect orphans (orderby <DriveOrderByFieldName> [ascending|descending])*
        [targetuserfoldername <DriveFileName>] [preview] [todrive <ToDriveAttribute>*]
```
