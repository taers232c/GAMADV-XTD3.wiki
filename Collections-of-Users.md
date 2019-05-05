# Collections of Users
- [Python Regular Expressions](Python-Regular-Expressions)
- [Definitions](#definitions)
- [User Type Entity](#user-type-entity)
- [Examples using CSV files](#examples-using-csv-files)
- [Examples using multiple queries or Org Units](#examples-using-multiple-queries-or-org-units)
- [Extended Example](#extended-example)

## Definitions
[Basic Items](Basic-Items)

[List Items](List-Items)

```
<UserGoogleDoc> ::=
        <EmailAddress> <DriveFileIDEntity>|<DriveFileNameEntity>|
        (<TeamDriveNameEntity> <TeamDriveFileNameEntity>)
<UserGoogleSheet> ::=
        <EmailAddress> <DriveFileIDEntity>|<DriveFileNameEntity>|
        (<TeamDriveNameEntity> <TeamDriveFileNameEntity>) <SheetName>

<UserTypeEntity> ::=
        (all users)|
        (user <UserItem>)|
        (users <UserList>)|
        (domains|domains_ns|domains_susp <DomainNameListList>)|
        (group|group_ns|group_susp <GroupItem>)|
        (groups|groups_ns|groups_susp <GroupList>)|
        (group_users|group_users_ns|group_users_susp <GroupList>
                [members] [managers] [owners]
                [primarydomain] [domains <DomainNameList>] [recursive] end)|
        (ou|ou_ns|ou_susp <OrgUnitItem>)|
        (ou_and_children|ou_and_children_ns|ou_and_children_susp <OrgUnitItem>)|
        (ous|ous_ns|ous_susp <OrgUnitList>)|
        (ous_and_children|ous_and_children_ns|ous_and_children_susp <OrgUnitList>)|
        (courseparticipants <CourseIDList>)|
        (students <CourseIDList>)|
        (teachers <CourseIDList>)|
        (license|licenses|licence|licences <SKUIDList>)|
        (file <FileName>|(gdoc <UserGoogleDoc>)
                [charset <Charset>] [delimiter <Character>])|
        (datafile users|groups|groups_ns|groups_susp|ous|ous_ns|ous_susp|
                ous_and_children|ous_and_children_ns|ous_and_children_susp|
                courseparticipants|students|teachers
                <FileName>|(gdoc <UserGoogleDoc>) [charset <Charset>] [delimiter <Character>])|
        (query <QueryUser>)|
        (queries <QueryUserList>)|
        (csvfile
                ((<FileName>(:<FieldName>)+)|(gsheet(:<FieldName>)+ <UserGoogleSheet>)
                        [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>])
                [fields <FieldNameList>]
                (matchfield|skipfield <FieldName> <RegularExpression>)*
                [delimiter <Character>])|
        (csvkmd users|groups|groups_ns_|groups_susp|ous|ous_ns|ous_susp|
                ous_and_children|ous_and_children_ns|ous_and_children_susp|
                courseparticipants|students|teachers
                (<FileName>|(gsheet <UserGoogleSheet>)
                        [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>])
                [fields <FieldNameList>]
                (keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>]
                        [delimiter <Character>])+
                (subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>]
                        [delimiter <Character>])*
                (matchfield|skipfield <FieldName> <RegularExpression>)*
                (datafield <FieldName>(:<FieldName)* [delimiter <Character>])*)|
        (csvdata <FieldName>(:<FieldName>*))

```
## User Type Entity

Use these options to select users for GAM commands.

###  All non-suspended Users
* `all users`

###  A single User
* `user <UserItem>`

### A list of Users
* `users <UserList>`

### Users in the domains `<DomainNameList>`
* `domains|domains_ns|domains_susp <DomainNameList>`
    * `domains` - All users
    * `domains_ns` - Non-suspended users
    * `domains_susp` - Suspended users

### Users directly in the group `<GroupItem>`
* `group|group_ns|group_susp <GroupItem>`
    * `group` - All user members
    * `group_ns` - Non-suspended user members
    * `group_susp` - Suspended user members

### Users directly in the groups `<GroupList>`
* `groups|groups_ns|groups_susp <GroupList>`
    * `groups` - All user members
    * `groups_ns` - Non-suspended user members
    * `groups_susp` - Suspended user members

### Selected Users from Groups
* `group_users|group_users_ns|group_users_susp <GroupList> [members] [managers] [owners] [primarydomain] [domains <DomainNameList>] [recursive] end`
    * `group_users` - All user members
    * `group_users_ns` - Non-suspended user members
    * `group_users_susp` - Suspended user members
    * `[members] [managers] [owners]` - The desired roles; if roles are not specified, all roles are included
    * `primarydomain` - Select Users from the primary domain
    * `domains <DomainNameList>` - Select Users from the list of domains
    * `recursive` - Select Users from all subgroups
    * `end` - Terminate the selection

### Users directly in the Organization Unit `<OrgUnitItem>`
* `ou|ou_ns|ou_susp <OrgUnitItem>`
    * `ou` - All users
    * `ou_ns` - Non-Suspended users
    * `ou_susp` - Suspended users

### Users in the Organization Unit `<OrgUnitItem>` and all of its sub Organization Units
* `ou_and_children|ou_and_children_ns|ou_and_children_susp <OrgUnitItem>`
    * `ou_and_children` - All  users
    * `ou_and_children_ns` - Non-suspended users
    * `ou_and_children_susp` - Suspended users

### Users directly in the Organization Units `<OrgUnitList>`
* `ous|ous_ns|ous_susp <OrgUnitList>` - Users directly in the Organization Units `<OrgUnitList>`
    * `ous` - All users
    * `ous_ns` - Non-suspended users
    * `ous_susp` - Suspended users

`<OrgUnitList>` may require special quoting based on whether the OUs contain spaces, commas or single quotes.

For quoting rules, see: [List Items](List-Items)

### Users in the Organization Units `<OrgUnitList>` and all of their sub Organization Units
* `ous_and_children|ous_and_children_ns|ous_and_children_susp <OrgUnitList>` - Users in the Organization Units `<OrgUnitList>` and all of their sub Organization Units
    * `ous_and_children` - All users
    * `ous_and_children_ns` - Non-suspended users
    * `ous_and_children_susp` - Suspended users

`<OrgUnitList>` may require special quoting based on whether the OUs contain spaces, commas or single quotes.

For quoting rules, see: [List Items](List-Items)

### All of the non-suspended students and teachers in the courses specified in `<CourseIDList>`
* `courseparticipants <CourseIDList>`

### All of the  non-suspended students in the courses specified in `<CourseIDList>`
* `students <CourseIDList>`

### All of the  non-suspended teachers in the courses specified in `<CourseIDList>`
* `teachers <CourseIDList>`

### All Users with any of the licenses specified in `<SKUIDList>`
* `license|licenses|licence|licences <SKUIDList>`

### Users in a flat file/Google Doc
* `file <FileName>|(gdoc <UserGoogleDoc>) [charset <Charset>] [delimiter <Character>]`
    * `<FileName>` - A flat file containing a single Userper row
    * `gdoc <UserGoogleDoc>` - A Google Doc containing a single Userper row
    * `delimiter <Character>` - There are multiple Users per row separated by `<Character>`; if not specified, there is single user per row

### Users from groups/OUs/courses in a flat file/Google Doc
* `datafile users|groups|groups_ns|groups_susp|ous|ous_ns|ous_susp|ous_and_children|ous_and_children_ns|ous_and_children_susp|courseparticipants|students|teachers <FileName>|(gdoc <UserGoogleDoc>) [charset <Charset>]`
    * `users|groups|groups_ns|groups_susp|ous|ous_ns|ous_susp|ous_and_children|ous_and_children_ns|ous_and_children_susp|courseparticipants|students|teachers` - The type of item in the file
    * `<FileName>` - A flat file containing rows of the type of item specified
    * `gdoc <UserGoogleDoc>` - A Google Doc containing rows of the type of item specified
    * `delimiter <Character>` - There are multiple items per row separated by `<Character>`; if not specified, there is single item per row

### Users that match a query
* `query <QueryUser>`

See https://developers.google.com/admin-sdk/directory/v1/guides/search-users

### Users that match any query in a list of queries
* `queries <QueryUserList>`

See https://developers.google.com/admin-sdk/directory/v1/guides/search-users

`<QueryUserList>` may require special quoting based on whether the queries contain spaces, commas or single quotes

For quoting rules, see: [List Items](List-Items)

### Selected users in a CSV file/Google Sheet
* `csvfile ((<FileName>(:<FieldName>)+)|(gsheet(:<FieldName>)+ <UserGoogleSheet>) [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>]) [fields <FieldNameList>]
        (matchfield|skipfield <FieldName> <RegularExpression>)* [delimiter <Character>]`
    * `<FileName>(:<FieldName>)+` - A CSV file and the one or more columns that contain Users
    * `gsheet(:<FieldName>)+ <UserGoogleSheet>` - A Google Sheet and the one or more columns that contain Users
    * `columndelimiter <Character>` - Columns are  separated by `<Character>`; if not specified, the value of `csv_input_column_delimiter` from `gam.cfg` will be used
    * `quotechar <Character>` - The column quote characer is `<Character>`; if not specified, the value of `csv_input_quote_char` from `gam.cfg` will be used
    * `fields <FieldNameList>` - The column headings of a CSV file that does not contain column headings
    * `(matchfield|skipfield <FieldName> <RegularExpression>)*` - The criteria to select rows from the CSV file; can be used multiple times; if not specified, all rows are selected
    * `delimiter <Character>` - There are multiple Users per column separated by `<Character>`; if not specified, there is single user per column

### Users directly in or from groups/OUs/courses in a CSV file/Google Sheet
* `csvkmd users|groups|groups_ns_|groups_susp|ous|ous_ns|ous_susp|ous_and_children|ous_and_children_ns|ous_and_children_susp|courseparticipants|students|teachers
        (<FileName>|(gsheet <UserGoogleSheet>) [charset <Charset>]
        [columndelimiter <Character>] [quotechar <Character>]) [fields <FieldNameList>]
        (keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>])+
        (matchfield|skipfield <FieldName> <RegularExpression>)*
        (datafield <FieldName>(:<FieldName)* [delimiter <Character>])*`
    * `users|groups|groups_ns_|groups_susp|ous|ous_ns|ous_susp|ous_and_children|ous_and_children_ns|ous_and_children_susp|courseparticipants|students|teachers` - The type of item in the file
    * `<FileName>` - A CSV file containing rows with columns of the type of item specified
    * `gsheet <UserGoogleSheet>` - A Google Sheet containing rows with columns of the type of item specified
    * `columndelimiter <Character>` - Columns are  separated by `<Character>`; if not specified, the value of `csv_input_column_delimiter` from `gam.cfg` will be used
    * `quotechar <Character>` - The column quote characer is `<Character>`; if not specified, the value of `csv_input_quote_char` from `gam.cfg` will be used
    * `fields <FieldNameList>` - The column headings of a CSV file that does not contain column headings
    * `(keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>])+`
        * `keyfield <FieldName>` - The column containing key values
        * `[keypattern <RegularExpression>] [keyvalue <String>]` - Allows transforming the value(s) in the `keyfield` column. If only `keyvalue <String>` is specified, all instances of `<FieldName>` in `keyvalue <String>` will be replaced by the item value. If `keypattern <RegularExpression>` is specified, the item value is matched against `<RegularExpression>` and the matched segments are substituted into `keyvalue <String>`
        * `delimiter <Character>` - There are multiple values per keyfield column separated by `<Character>`; if not specified, there is single value per keyfield column
    * `(subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>])*`
        * `subkeyfield <FieldName>` - The column containing subkey values
        * `[keypattern <RegularExpression>] [keyvalue <String>]` - Allows transforming the value(s) in the `subkeyfield` column. If only `keyvalue <String>` is specified, all instances of `<FieldName>` in `keyvalue <String>` will be replaced by the item value. If `keypattern <RegularExpression>` is specified, the item value is matched against `<RegularExpression>` and the matched segments are substituted into `keyvalue <String>`
        * `delimiter <Character>` - There are multiple values per subkeyfield column separated by `<Character>`; if not specified, there is single value per subkeyfield column
    * `(matchfield|skipfield <FieldName> <RegularExpression>)*` - The criteria to select rows from the CSV file; can be used multiple times; if not specified, all rows are selected
    * `(datafield <FieldName>(:<FieldName)* [delimiter <Character>])*`
        * `datafield <FieldName>(:<FieldName)*` - The column(s) containing data values
        * `delimiter <Character>` - There are multiple values per datafield column separated by `<Character>`; if not specified, there is single value per datafield column

### Users from data fields identified in a `csvkmd` argument
* `csvdata <FieldName>(:<FieldName>*)`

## Examples using CSV files

You want to print the membership of a collection of parent groups at your school based on graduation year.

Example 1, CSV File Group.csv, exactly the data you want, `keypattern` and `keyvalue` are not required.
```
Group
2017-parents@domain.com
2018-parents@domain.com
...
```
For each row, the value from the Group column is used as the group name.

`gam csvkmd groups Group.csv keyfield Group print users`

Example 2, CSV File GradYear.csv, you have to convert GradYear to group name `GradYear-parents@domain.com`, `keyvalue` is required.
```
GradYear
2017
2018
...
```
For each row, the value from the GradYear column replaces the keyField name in the `keyvalue` argument and that value is used as the group name.

`gam csvkmd group GradYear.csv keyfield GradYear keyvalue GradYear-parents@domain.com print users`

Example 3, CSV File GradYear.csv, you have to convert GradYear to group name `LastTwoDigitsOfGradYear-parents@domain.com`, `keypattern` and `keyvalue` are required.
```
GradYear
2017
2018
...
```
For each row, the value from the GradYear column is matched against the `keypattern` and the matched segments are substituted into the `keyvalue` argument and that value is used as the group name.

`gam csvkmd group GradYear.csv keyfield GradYear keypattern '20(..)' keyvalue '\1-parents@domain.com' print users`

## Examples using multiple queries or Org Units

Example 1, print users based on multiple queries.

`gam queries "orgTitle=Specialist,orgTitle=Technician" print users allfields`
`gam queries "\"orgName='Sales Org' orgTitle=Manager\",\"orgName='Marketing Org'\"" print users allfields`

Example 2, print information about users in two Org Units that contain spaces in their names.

`gam ous "'/Students/Middle School/2018','/Students/Middle School/2019'" print users allfields`

## Extended Example

This is the GetUserNonOwnerDrivePermissions.py script.
```
#!/usr/bin/env python2
"""
# Purpose: For a Google Drive User, delete all drive file ACLs except those indicating the user as owner
# Note: This script requires Advanced GAM:
#	https://github.com/taers232c/GAMADV-X, https://github.com/taers232c/GAMADV-XTD, https://github.com/taers232c/GAMADV-XTD3
# Customize: Set FILE_NAME and ALT_FILE_NAME based on your environment.
# Usage:
# 1: Use print filelist to get selected ACLs
#    Syntax: gam <UserTypeEntity> print filelist [anyowner|(showownedby any|me|others)]
#			[query <QueryDriveFile>] [fullquery <QueryDriveFile>] [select <DriveFileEntity>|orphans] [depth <Number>] [showparent]
#    For a full description of print filelist, see: [Users - Drive - Files](Users-Drive-Files)
#    Example: gam redirect csv ./filelistperms.csv user testuser@domain.com print filelist id title permissions
# 2: From that list of ACLs, output a CSV file with headers "Owner,driveFileId,driveFileTitle,permissionIds"
#    that lists the driveFileIds and permissionIds for all ACLs except those indicating the user as owner
#    (n.b., driveFileTitle is not used in the next step, it is included for documentation purposes)
#  $ python GetUserNonOwnerDrivePermissions.py filelistperms.csv deleteperms.csv
# 3: Inspect deleteperms.csv, verify that it makes sense and then proceed
# 4: Delete the ACLs
#  $ gam csvkmd users deleteperms.csv keyfield Owner subkeyfield driveFileId datafield permissionIds delimiter "," delete permissions csvsubkey driveFileId csvdata permissionIds
"""

import csv
import re
import sys

# For GAM, GAMADV-X or GAMADVX-TD/GAMADVX-TD3 with drive_v3_native_names = false
FILE_NAME = 'title'
ALT_FILE_NAME = 'name'
# For GAMADVX-TD/GAMADVX-TD3 with drive_v3_native_names = true
#FILE_NAME = 'name'
#ALT_FILE_NAME = 'title'

PERMISSIONS_N_TYPE = re.compile(r"permissions.(\d+).type")

if (len(sys.argv) > 2) and (sys.argv[2] != '-'):
  outputFile = open(sys.argv[2], 'wb')
else:
  outputFile = sys.stdout
outputCSV = csv.DictWriter(outputFile, ['Owner', 'driveFileId', 'driveFileTitle', 'permissionIds'], lineterminator='\n')
outputCSV.writeheader()

if (len(sys.argv) > 1) and (sys.argv[1] != '-'):
  inputFile = open(sys.argv[1], 'rbU')
else:
  inputFile = sys.stdin

for row in csv.DictReader(inputFile):
  permissionIds = []
  for k, v in row.iteritems():
    mg = PERMISSIONS_N_TYPE.match(k)
    if mg and v:
      permissions_N = mg.group(1)
      if v != 'user' or row['permissions.{0}.role'.format(permissions_N)] != 'owner' or row.get('permissions.{0}.emailAddress'.format(permissions_N), '') != row['Owner']:
        permissionIds.append(row['permissions.{0}.id'.format(permissions_N)])
  if permissionIds:
    outputCSV.writerow({'Owner': row['Owner'],
                        'driveFileId': row['id'],
                        'driveFileTitle': row.get(FILE_NAME, row.get(ALT_FILE_NAME, 'Unknown')),
                        'permissionIds': ','.join(permissionIds)})

if inputFile != sys.stdin:
  inputFile.close()
if outputFile != sys.stdout:
  outputFile.close()
```
