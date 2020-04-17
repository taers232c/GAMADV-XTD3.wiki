# Domain Administrators - Shared/Team Drives
- [API documentation](#api-documentation)
- [Query documentation](#query-documentation)
- [Definitions](#definitions)
- [Introduction](#introduction)
- [Display Team Drive themes](#display-team-drive-themes)
- [Manage Team Drives](#manage-team-drives)
  - [Create a Team Drive](#create-a-team-drive)
  - [Update Team Drive settings](#update-team-drive-settings)
  - [Delete a Team Drive](#delete-a-team-drive)
  - [Change Team Drive visibility](#change-team-drive-visibility)
- [Display Team Drives](#display-team-drives)
- [Manage Team Drive access](#manage-team-drive-access)
- [Display Team Drive access for specific Team Drives](#display-team-drive-access-for-specific-Team-Drives)
- [Display Team Drive access for selected Team Drives](#display-team-drive-access-for-selected-team-drives)

## API documentation
* https://developers.google.com/drive/api/v3/reference/files
* https://developers.google.com/drive/api/v3/reference/teamdrives/list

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

<DrivePermissionsFieldName> ::=
        additionalroles|
        allowfilediscovery|
        deleted|
        displayname|name
        domain|
        emailaddress|
        expirationdate|
        expirationtime|
        id|
        permissiondetails|
        photolink|
        role|
        teamdrivepermissiondetails|
        type|
        withlink
<DrivePermissionsFieldNameList> ::= "<DrivePermissionsFieldName>(,<DrivePermissionsFieldName>)*"

<QueryTeamDrive> ::= <String> See: https://developers.google.com/drive/api/v3/search-parameters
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

<TeamDriveIDEntity> ::=
        <DriveFileItem>|(teamdriveid <DriveFileItem>)|(teamdriveid:<DriveFileItem>)
<TeamDriveNameEntity> ::=
        (teamdrive <TeamDriveName>)|(teamdrive:<TeamDriveName>)
<TeamDriveAdminQueryEntity> ::=
        (teamdriveadminquery <QueryTeamDrive>)|(teamdriveadminquery:<QueryTeamDrive>)

<TeamDriveEntityAdmin> ::=
        <TeamDriveIDEntity> |
        <TeamDriveNameEntity> |
        <TeamDriveAdminQueryEntity>

<TeamDriveRestrictionsFieldName> ::=
        adminmanagedrestrictions|
        copyrequireswriterpermission|
        domainusersonly|
        teammembersonly
```
## Introduction
A domain administrator with the Drive and Docs administrator privilege can search for Team Drives or update permissions for Team Drives
owned by their organization, regardless of the admin's membership in any given Team Drive.

Two forms of the commands are available:
* administrator named in oauth2.txt - domain administrator access implied
* administrator specified on the command line - use the `adminaccess` option to choose domain adminstrator access as opposed to member access

## Display Team Drive themes
```
gam show teamdrivethemes
```
## Manage Team Drives

## Create a Team Drive
### oauth2.txt administrator access
In these commands, the Google administrator named in oauth2.txt is used.

The user that creates a Team Drive is given the permission role organizer for the Team Drive,
```
gam create teamdrive <Name>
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

By default, the Google Administrator  and Team Drive id values are displayed on stdout.
* `csv [todrive <ToDriveAttribute>*]` - Write Google Administrator, Team Drive name and ID values to a CSV file.
* `returnidonly` - Display just the ID of the created Team Drive as output
When either of these options is chosen, no infomation about Team Drive restrictions or hiding will be displayed.

To retrieve the Team Drive ID with `returnidonly`:
```
Linux/MacOS
teamDriveId=`gam create teamdrive ... returnidonly`
Windows PowerShell
$teamDriveId = & gam create teamdrive ... returnidonly`
```

### Named administrator access
In these commands, you specify an administrator and then indicate that you want domain administrator access with the adminaccess option.

```
gam <UserTypeEntity> create teamdrive <Name> [adminaccess|asadmin]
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

These commands are used to set basic Team Drive settings.
### oauth2.txt administrator access
In these commands, the Google administrator named in oauth2.txt is used.
```
gam update teamdrive <TeamDriveEntity> [name <Name>]
        [(theme|themeid <String>)|
         ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
        (<TeamDriveRestrictionsFieldName> <Boolean>)*
```
### Named administrator access
In these commands, you specify an administrator and then indicate that you want domain administrator access with the adminaccess option.
```
gam <UserTypeEntity> update teamdrive <TeamDriveEntity> [adminaccess|asadmin] [name <Name>]
        [(theme|themeid <String>)|
         ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
        (<TeamDriveRestrictionsFieldName> <Boolean>)*
```
* `themeid` - a Team Drive themeId obtained from `show teamdrivethemes`
* `customtheme` - set the backgroundImageFile property described here:  https://developers.google.com/drive/v3/reference/teamdrives
* `color` - set the Team Drive color
* `<TeamDriveRestrictionsFieldName> <Boolean>` - Set Team Drive Restrictions

## Delete a Team Drive
```
gam delete teamdrive <TeamDriveEntity>
gam <UserTypeEntity> delete teamdrive <TeamDriveEntity>
```

## Change Team Drive visibility
```
gam hide teamdrive <TeamDriveEntity>
gam <UserTypeEntity> hide teamdrive <TeamDriveEntity>

gam  unhide teamdrive <TeamDriveEntity>
gam <UserTypeEntity> unhide teamdrive <TeamDriveEntity>
```
## Display Team Drives
These commands are used to get information about Team Drives themselves, not the files/folders on the Team Drives.

### oauth2.txt administrator access
In these commands, the Google administrator named in oauth2.txt is used.
```
gam info teamdrive <TeamDriveEntity>
        [fields <TeamDriveFieldNameList>] [formatjson]
gam show teamdriveinfo <TeamDriveEntity>
        [fields <TeamDriveFieldNameList>] [formatjson]
gam show teamdrives [teamdriveadminquery|query <QueryTeamDrive>]
        [matchname <RegularExpression>]
        [fields <TeamDriveFieldNameList>] [formatjson]
```
By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.
```
gam print teamdrives [todrive <ToDriveAttribute>*]
        [teamdriveadminquery|query <QueryTeamDrive>]
        [matchname <RegularExpression>]
        [fields <TeamDriveFieldNameList>] [formatjson] [quotechar <Character>]
```
By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

### Named administrator access
In these commands, you specify an administrator and then indicate that you want domain administrator access with the adminaccess option.
```
gam <UserTypeEntity> info teamdrive <TeamDriveEntity> adminaccess
        [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> show teamdriveinfo <TeamDriveEntity> adminaccess
        [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> show teamdrives
        [adminaccess|asadmin [teamdriveadminquery|query <QueryTeamDrive>]]
        [matchname <RegularExpression>] (role|roles <TeamDriveACLRoleList>)*
        [fields <TeamDriveFieldNameList>] [formatjson]
```
By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.
```
gam <UserTypeEntity> print teamdrives [todrive <ToDriveAttribute>*]
        [adminaccess|asadmin [teamdriveadminquery|query <QueryTeamDrive>]]
        [matchname <RegularExpression>] (role|roles <TeamDriveACLRoleList>)*
        [fields <TeamDriveFieldNameList>] [formatjson] [quotechar <Character>]
```
By default, Gam displays the information as columns of fields; the following option causes the ouput to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

### Examples
Print information about all Team Drives in the organization.
```
gam print teamdrives
gam user admin@domain.com print teamdrives adminaccess
```
Print information about all Team Drives in the organization with no organizers.
```
gam print teamdrives query "organizerCount = 0"
gam user admin@domain.com print teamdrives adminaccess teamdriveadminquery "organizerCount = 0"
```
Print information about Team Drives that have admin@domain.com as a member.
```
gam user admin@domain.com print teamdrives
```
## Manage Team Drive access
These commands are used to manage the ACLs on Team Drives themselves, not the files/folders on the Team Drives.
### oauth2.txt administrator access
In these commands, the Google administrator named in oauth2.txt is used.
### Process single ACLs.
```
gam add drivefileacl <TeamDriveEntityAdmin>
        anyone|(user <UserItem>)|(group <GroupItem>)|(domain <DomainName>)
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])]
        [expires|expiration <Time>] [sendemail] [emailmessage <String>]
        [showtitles] [nodetails]
gam update drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        (role <DriveFileACLRole>) [expires|expiration <Time>] [removeexpiration [<Boolean>]]
        [showtitles] [nodetails]
gam delete drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        [showtitles]
```
By default, when an ACL is added/updated, GAM outputs details of the ACL. The `nodetails` option
suppresses this output.

By default, the file ID is displayed in the output; to see the file name, use the 'showtitles`
option; this requires an additional API call per file.

### Process multiple ACLs.
```
gam add permissions <TeamDriveEntityAdmin> <DriveFilePermissionEntity>
        [expires|expiration <Time>] [sendemail] [emailmessage <String>]
        <PermissionMatch>* [<PermissionMatchAction>]
gam delete permissions <TeamDriveEntityAdmin> <DriveFilePermissionIDEntity>
        <PermissionMatch>* [<PermissionMatchAction>]
```
Permission matching only applies when the `(json [charset <Charset>] <JSONData>)|(json file <FileName> [charset <Charset>])`
variant of `<DriveFilePermissionEntity>` and `<DriveFilePermissionIDEntity>` is used.

When adding permissions from JSON data, there is a default match: `pm not role owner em` that disables ownership changes.
If you want to process all permissions, enter `pm em` to clear the default match.

When adding permissions from JSON data, permissions with `deleted` true are never processed.

When deleting permissions from JSON data, permissions with role `owner` true are never processed.

### Named administrator access
In these commands, you specify an administrator and then indicate that you want domain administrator access with the adminaccess option.
### Process single ACLs.
```
gam <UserTypeEntity> create|add drivefileacl <TeamDriveEntityAdmin>
        anyone|(user <UserItem>)|(group <GroupItem>)|(domain <DomainName>)
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])]
        [expires|expiration <Time>] [sendemail] [emailmessage <String>]
        [showtitles] [nodetails] adminaccess
gam <UserTypeEntity> update drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        (role <DriveFileACLRole>) [expires|expiration <Time>]
        [removeexpiration [<Boolean>]]
        [showtitles] [nodetails] adminaccess
gam <UserTypeEntity> delete drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        [showtitles] adminaccess
```
By default, when an ACL is added/updated, GAM outputs details of the ACL. The `nodetails` option
suppresses this output.

By default, the file ID is displayed in the output; to see the file name, use the 'showtitles`
option; this requires an additional API call per file.

### Process multiple ACLs.
```
gam <UserTypeEntity> create|add permissions <TeamDriveEntityAdmin> <DriveFilePermissionEntity>
        [expires|expiration <Time>] [sendemail] [emailmessage <String>] adminaccess
        <PermissionMatch>* [<PermissionMatchAction>]
gam <UserTypeEntity> delete permissions <TeamDriveEntityAdmin> <DriveFilePermissionIDEntity> adminaccess
        <PermissionMatch>* [<PermissionMatchAction>]
```
Permission matching only applies when the `(json [charset <Charset>] <JSONData>)|(json file <FileName> [charset <Charset>])`
variant of `<DriveFilePermissionEntity>` and `<DriveFilePermissionIDEntity>` is used.

When adding permissions from JSON data, there is a default match: `pm not role owner em` that disables ownership changes.
If you want to process all permissions, enter `pm em` to clear the default match.

When adding permissions from JSON data, permissions with `deleted` true are never processed.

When deleting permissions from JSON data, permissions with role `owner` true are never processed.

## Display Team Drive access for specific Team Drives
These commands are used to display the ACLs on Team Drives themselves, not the files/folders on the Team Drives.
### oauth2.txt administrator access
In these commands, the Google administrator named in oauth2.txt is used.
```
gam info drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        [showtitles] [formatjson]
gam show drivefileacls <DriveFileEntity>
        [oneitemperrow] [showtitles] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        <PermissionMatch>* [<PermissionMatchAction>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [formatjson]
gam print drivefileacls <DriveFileEntity> [todrive <ToDriveAttributes>*]
        [oneitemperrow] [showtitles] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        <PermissionMatch>* [<PermissionMatchAction>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [formatjson] [quotechar <Character>]
```
With `print drivefileacls` or `show drivefileacls formatjson`, the ACLs selected for display are all output on one row/line as a repeating item with the matching file id.
When `oneitemperrow` is specified, each ACL is output on a separate row/line with the matching file id. This simplifies processing the CSV file with subsequent Gam commands.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

### Named administrator access
In these commands, you specify an administrator and then indicate that you want domain administrator access with the adminaccess option.
```
gam <UserTypeEntity> info drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        [showtitles] [formatjson] adminaccess
gam <UserTypeEntity> show drivefileacls <TeamDriveEntityAdmin>
        [oneitemperrow] [showtitles] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [formatjson] adminaccess
gam <UserTypeEntity> print drivefileacls <TeamDriveEntityAdmin> [todrive <ToDriveAttributes>*]
        [oneitemperrow] [showtitles] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [formatjson] [quotechar <Character>] adminaccess
```
With `print drivefileacls` or `show drivefileacls formatjson`, the ACLs selected for display are all output on one row/line as a repeating item with the matching file id.
When `oneitemperrow` is specified, each ACL is output on a separate row/line with the matching file id. This simplifies processing the CSV file with subsequent Gam commands.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Display Team Drive access for selected Team Drives
### oauth2.txt administrator access
In these commands, the Google administrator named in oauth2.txt is used.
```
gam show teamdriveacls
        [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [user|group <EmailAddress> [checkgroups]] (role|roles <TeamDriveACLRoleList>)*
        [oneitemperrow] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        [formatjson] [quotechar <Character>]
gam print teamdriveacls [todrive <ToDriveAttribute>*]
        [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [user|group <EmailAddress> [checkgroups]] (role|roles <TeamDriveACLRoleList>)*
        [oneitemperrow] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        [formatjson] [quotechar <Character>]
```
By default, all Team Drives are displayed; use the following options to select a subset of Team Drives:
* `matchname <RegularExpression>` - Retrieve Team Drives with names that match a pattern.
* `user|group <EmailAddress> [checkgroups]` - Display ACLs for the specified `<EmailAddress>` only; if there is no ACL for `<EmailAddress>` and `checkgroups` is specified, display any ACLs for groups that have `<EmailAddress>` as a member.
* `role|roles <TeamDriveACLRoleList>` - Display ACLs for the specified roles only.

When `oneitemperrow` is specified, each ACL is output on a separate row/line with the matching Team Drive id and name. This simplifies processing the CSV file with subsequent Gam commands.

### Named administrator access
In these commands, you specify an administrator and then indicate that you want domain administrator access with the adminaccess option.
```
gam <UserTypeEntity> show teamdriveacls
        teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [user|group <EmailAddress> [checkgroups]] (role|roles <TeamDriveACLRoleList>)*
        [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        [formatjson] [quotechar <Character>] adminaccess
gam <UserTypeEntity> print teamdriveacls [todrive <ToDriveAttribute>*]
        [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [user|group <EmailAddress> [checkgroups]] (role|roles <TeamDriveACLRoleList>)*
        [oneitemperrow] [<DrivePermissionsFieldName>*|(fields <DrivePermissionsFieldNameList>)]
        [formatjson] [quotechar <Character>] adminaccess
```
By default, all Team Drives are displayed; use the following options to select a subset of Team Drives:
* `matchname <RegularExpression>` - Retrieve Team Drives with names that match a pattern.
* `user|group <EmailAddress> [checkgroups]` - Display ACLs for the specified `<EmailAddress>` only; if there is no ACL for `<EmailAddress>` and `checkgroups` is specified, display any ACLs for groups that have `<EmailAddress>` as a member.
* `role|roles <TeamDriveACLRoleList>` - Display ACLs for the specified roles only.

When `oneitemperrow` is specified, each ACL is output on a separate row/line with the matching Team Drive id and name. This simplifies processing the CSV file with subsequent Gam commands.

### Examples
Print ACLs for all Team Drives in the organization created after November 1, 2017.
```
gam print teamdriveacls teamdriveadminquery "createdTime > '2017-11-01T00:00:00'"
```
Print ACLs for all Team Drives in the organization with foo@bar.com as an organizer.
```
gam print teamdriveacls user foo@bar.com role organizer
```
Print ACLs for all Team Drives in the organization with foo@bar.com or groups that contain foo@bar.com as a reader.
```
gam print teamdriveacls user foo@bar.com role reader checkgroups
```
