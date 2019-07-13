### 4.89.01

Added the ability to select fields in `gam print/show drivefileacls` and `gam print/show teamdriveacls`.

### 4.89.00

Fixed bug `gam print sheetrange` that caused a trap.

### 4.88.13

Update code to match changes in Vault API concerning change from Team Drive to Shared Drive.

### 4.88.12

Added options `region any|europe|us` and `showconfidentialmodecontent <Boolean>` to `gam create vaultexport|export matter`.
The `region any|europe|us` option requires G Suite Enterprise or G Suite Business licenses.

### 4.88.11

Recoded `gam create/update course`.

### 4.88.10

Added `countsonly` option to `gam calendar <CalendarEntity> print/show events` and
`gam <UserTypeEntity> print/show events <UserCalendarEntity>`.
This will cause Gam to print the number of events selected but no event details.

### 4.88.09

Fixed bug in atom library that caused `gam create\update contact` to generate an error when Unicode characters
were present in the data.

### 4.88.08

Updated `gam sendemail` to allow from addresses with display names.
```
gam sendemail user@domain.com from "Google Admin<admin@domain.com>" subject test message test
```
### 4.88.07

Following Jay's lead, simplify DNS handling in `gam update verification`.

### 4.88.06

Handle `sharingRateLimitExceeded` error when manipulating Drive File ACLs.

### 4.88.05

Fixed bug in `gam create/update user` that caused a trap when the `notify` option was used.

### 4.88.04

Fixed bug in atom library that caused `gam update contactphoto` to hang in infinite loop.

### 4.88.03

Fixed bug that caused trap in `gam print filelist countsonly'.

Added option to the `copyfrom` option used with `gam create/update course` that modifies how
coursework is copied.
* `copytopics` - Copy course topics
If topics are not copied, references to them will be deleted from class work that is copied.

To use this option you must update your Client and Service Account authentication:
* `gam oauth create` - Enable the scope `Classroom API - Course Topics`
* `gam user user@domain.com check serviceaccount`

Added command to print course topics.
```
gam print course-topics [todrive <ToDriveAttributes>*]
        (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        [topicids <CourseTopicIDEntity>]
        [formatjson] [quotechar <Character>]
        [timefilter updatetime] [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>]
```
To use this command you must update your Client authentication:
* `gam oauth create` - Enable the scope `Classroom API - Course Topics`.

### 4.88.02

Added `replace <Tag> <UserReplacement>` to 'gam create\update user` to allow additional data to be
substituted into the subject and message if `notify <EmailAddress>` is specified.

Previously, the `gam import message` command instructed the API to check the message for spam;
the `nevercheckspam` option disabled this check. Checking the message for spam seems unnecessary,
so now the default is to disable the check; use the `checkspam` option to enable the check.

Added options to the `copyfrom` option used with `gam create/update course` that modify how
coursework is copied.
* `markpublishedasdraft` - Mark all published coursework as draft
* `removeduedate` - Remove due dates from coursework.
Improved handling of coursework fields that can't be copied; in particular, forms can't be copied.

Fixed bug in `gam show filecounts` that caused a trap.

### 4.88.01

When `todrive` is used, the command used to generate the CSV file is written to the file description.
Any arguments in the command that included spaces are now enclosed in quotes so that the description
can be used to reexecute the command.

### 4.88.00

When deleting duplicate email addresses within a contact, if any of the deleted duplicate
email addresses was marked `primary`, then the single saved email address will be marked `primary`.

### 4.86.12

Added commands to delete duplicate email addresses within a contact.
If the same email address appears multiple times within a contact, all but the first will be deleted.
By default, the email type `work|home|other|<String>` is ignored, all duplicates, regardless of type,
will be deleted. If `matchtype` is true, only duplicate email addresses with the same type will be deleted.

If none of `<ContactEntity>`, `<ContactSelection>`, <UserContactSelection>` are specified, all contacts are checked for duplicates.
```
gam dedup contacts [<ContactEntity>|<ContactSelection>] [matchType [<Boolean>]]
gam <UserTypeEntity> dedup contacts [<ContactEntity>|<UserContactSelection>] [matchType [<Boolean>]]
```
Added command to add a draft message to a user's mailbox.
```
gam <UserTypeEntity> draft message (<SMTPDateHeader> <Time>)* (<SMTPHeader> <String>)*
        (header <String> <String>)*
        (textmessage|message <String>)|(textfile|file <FileName> [charset <CharSet>])
        (htmlmessage <String>)|(htmlfile <FileName> [charset <CharSet>])
        (replace <Tag> <UserReplacement>)* (attach <FileName> [charset <CharSet>])*
```
### 4.86.11

Added additional network error handling.

Added user oriented variant of `gam sendemail` command. In this variant, the message is
sent from each user in `<UserTypeEntity>`.
```
gam <UserTypeEntity> sendemail [recipient <EmailAddressEntity>] [replyto <EmailAddress>]
        [cc <EmailAddressEntity>] [bcc <EmailAddressEntity>] [singlemessage [<Boolean>]]
        [subject <String>] [message|body <String>|(file <FileName> [charset <CharSet>])]
        (replace <Tag> <String>)* [html [<Boolean>]] (attach <FileName> [charset <CharSet>])*
        [newuser <EmailAddress> firstname|givenname <String> lastname|familyname <string> password <Password>]
```
### 4.86.10

Following Jay's lead, moved the ChromeOS device Auto Update Expiration date table out of the
code and into a file: cros-aue-dates.json.

### 4.86.09

Fixed bug in `gam report meet` that caused a trap.

Display `mobile.securityPatchLevel` as a date/time.

### 4.86.08

Added code to handle `limitExceeded` error when creating aliases.

Added `notregex:<RegularExpression>` to `<FieldValueFilter>` so that `csv_output_row_filter`
can select rows where a field doesn't match `<RegularExpression>`. For example, print all users
that do not have an organization cost center value "Tech Support".
```
gam config csv_output_row_filter 'organizations.*costCenter:notregex:"Tech Support"' print users fields name,ou,organization
```
### 4.86.07

Handle error generated by `gam print courses/course-participants` caused by Google returning deleted courses when listing courses.

Handle trap in `gam transfer drive`.

### 4.86.06

Improved `gam update group sync` when the following form of the command is used:
```
gam update group csvkmd GroupMembers.csv keyfield group subkeyfield role datafield email sync csvdata email
```
Corrected Linux/Mac OS install script to properly set 'no_browser true` based on user input.

### 4.86.05

Added `showownedby <UserItem>` option to `gam print groups` and `gam print/show group-members` to limit
display to those groups owned by `<UserItem>`. For example:
```
gam print groups showownedby support@domain.com
```
Courtesy of Jay, updated the Auto Update Expiration date table for ChromeOS devices.

### 4.86.04

Fixed bug that caused a trap when `csv_output_row_filter` was used.

### 4.86.03

Code cleanup for `oauth2client` library calls; following Jay's suggestion, enabled OAuth 2.0 PKCE (https://www.oauth.com/oauth2-servers/pkce)
to protect tokens during authentication.

### 4.86.02

Added code to handle the following error: `setting tls_maximum_version requires Python 3.7 and OpenSSL 1.1 or newer`
If you get this error, you will be instructed to execute the following command:
gam config tls_max_version "" tls_min_version "" save

### 4.86.01

Fixed bug in `gam report <ActivityApplicationName>` that caused a trap.

### 4.86.00

Following Jay's lead, reformatted output of `gam report <ActivityApplicationName>` to make it more usable.

### 4.85.02

Fixed bug in `gam report customer` where a trap was thrown if `date` was not specified.

Enhanced `gam update group` to support more powerful membership update capabilities.
Suppose you have a CSV file (GroupMembers.csv) with headers: group,role,email
Each row contains a group email address, member role (OWNER, MEMBER, MANAGER) and a member email address.
The following command will synchronize the group membership for all groups and roles.
```
gam update group csvkmd GroupMembers.csv keyfield group subkeyfield role datafield email sync csvdata email
```
### 4.85.01

Fixed bug where use of `csvkmd` inside of a `gam csv` command threw a spurious error: "ERROR: CSV data already saved".

### 4.85.00

Due to an earlier Google limitation, GAM had to authorize Client access in two steps. That limitation has been eliminated and now GAM can authorize
Client access in one step. This change requires a one-time update of the client access file oauth2.txt. If you are running any Advanced GAM version before
`4.85.00`, perform the following command:
```
gam oauth update
```
If you have multiple sections in `gam.cfg` that reference different oauth2.txt files, perform an update on each section:
```
gam select aaa oauth update
gam select bbb oauth update
...
```
If you do not perform `gam oauth update`, it will be executed automatically on the first command entered.

Added `countsonly` option to `gam print filelist`. This produces the same output columns as
`gam print filecounts` but can be combined with the greater file selection options of `gam print filelist`.

Added `norecursion` option to `gam print filelist`; this is used with the `select <DriveFileEntityListTree>`
to prevent resursion into folders; only information about the selected folder is displayed.

Code cleanup of all `gam print commands`.

Courtesy of Jay, added the `guessaue` option to `gam info/print cros`. This option causes Gam to look up
the Auto Update Expiration date for ChromeOS devices. Two additional fields are output: `guessedAUEDate`
and `guessedAUEModel`. You should compare `model` and `guessedAUEModel` to verify that the proper date has been
determined.
See: https://support.google.com/chrome/a/answer/6220366

### 4.83.14

Due to a recent change to the Google Cloud console, it's no longer necessary to enable Domain-wide delegation
for service accounts when creating a project; those steps have been removed from `gam create project`.

### 4.83.13

Fixed Python 3 issue that caused a trap when `ziptostdout` was used with `gam download vaultexport|export`
or `targetname -` was used with `gam get drivefile`.

### 4.83.12

Fixed bug that caused a trap in `gam show messages` when `showattachements` was used.

### 4.83.11

Added `targetname <FileName>` to `gam download vaultexport|export` so that downloaded Zip file has a predictable name.

### 4.83.10

Removed check in `gam update license` that required old and new SKUs to have the same product number.

### 4.83.09

The `gam sendemail`, `gam import message` and `gam insert message` commands all allow specifying attachments.
You can now optionally specify the character set for text attachments: `attach <FileName> [charset <CharSet>]`.
For example, on a PC you might say: `attach C:\Data\Attachment.txt charset latin1`.

### 4.83.08

Handle Google API change where `teamMembersOnly` was renamed to `driveMembersOnly`.
Gam will accept either keyword and map to `driveMembersOnly`.

### 4.83.07

Fixed code that generated unusable random passwords when `random password` option was used
with `gam create/update user`.

### 4.83.06

Handle errors when `todrive_user` doesn't have access to Google Drive or Gmail.

### 4.83.05

Added `norecursion` option to `gam print filelist`; this is used with the `select <DriveFileEntityListTree>`
to prevent resursion into folders; only information about the selected folder is displayed.

Added `matchfield attendeesstatus [<AttendeeAttendance>] [<AttendeeStatus>] <EmailAddressEntity>` option to
`<EventMatchProperty>`. All of the attendees in `<EmailAddressEntity>` must be present and must have the specified values.
    * `<AttendeeAttendance>` - Default is `required`
    * `<AttendanceStatus>` - Default is `needsaction`

### 4.83.04

Improve handling of Authentication Token Errors.

### 4.83.03

Fixed code that caused a trap in `gam print/show teamdrives` when `fields` was specified.
Google changed the Drive API without notice.

### 4.83.02

Fixed bug in `gam print courses` that caused Aliases column to be included twice.

### 4.83.01

Added address fields to `<BuildingAttribute>`.
```
<BuildingAttribute> ::=
        (address|addresslines <String>)|
        (city|locality <String>)|
        (country|regioncode <String>)|
        (description <String>)|
        (floors <FloorNameList>)|
        (id <String>)|
        (language|languageCode <Language>)|
        (latitude <Float>)|
        (longitude <Float>)|
        (name <String>)
        (state|administrativearea <String>)|
        (sublocality <String>)|
        (zipcode|postalcode <String>)
```
### 4.83.00

Added `query <String>` option to `gam print/show resources`.

Fixed bug in `redirect stderr` that would cause a trap in Windows.

Fixed bug in `redirect stdout` when used with `redirect csv` that caused messages
about `todrive` results to be deleted.

Fixed bug where `matchfield attendees` or `matchfield attendeespattern` was used to select
events and a trap was thrown when an attendee had no email address.

### 4.82.12

Modified the behavior of the `from` and `to` options in `gam create filter`. Previously,
if you entered `gam user user@domain.com create filter from foo.com ...`, Gam would
treat `foo.com` as an email address and, as there is no `@`, it would add `domain.com`
from `gam.cfg` yielding `foo.com@domain.com`. This prevents you from creating correct filters.
Now, Gam just passes whatever comes after `from` and `to` directly to the API unchanged.

### 4.82.11

`<UniqueID>` has been added to `<UserCalendarAddEntity>` and `<UserCalendarEntity>` to allow
specification of user calendars by their user, group or resource ID.

Previously (changeover date uncertain), when the Drive API was used to access a Team Drive,
it returned "Team Drive" as the name of all Team Drives; Gam would make an additional API call to get
the actual name. Now, the Drive API returns the name "Drive" for all Team Drives; Gam now
recognizes the new name and makes the additional API call to get the actual name.

### 4.82.10

Fixed bug in `gam update calattendees` where an attendee's optional status was not properly set.

### 4.82.09

Code cleanup.

Fixed bugs in encoding and processing csv_output_row_filter.

### 4.82.08

Handle `insufficientFilePermissions - The user does not have sufficient permissions for this file.` error
in `gam delete teamdrive`.

Handle `conflict - Conflicting requests.` error when adding/removing members to/from a group.

Added option `checkrc` to `gam version`; this will print the current and latest versions of Gam and:
* set the return code to 0 if the current version is the latest version
* set the retrun code to 1 if the current version is not the latest

Added additional option to `<CrOSTypeEntity>` that allows reading a CSV file to obtain
items that will generate deviceIds or device serial numbers.
```
csvdatafile cros|cros_sn|cros_ous|cros_ous_and_children
        ((<FileName>(:<FieldName>)+)|(gsheet(:<FieldName>)+ <UserGoogleSheet>)
                [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>])
        [fields <FieldNameList>]
        (matchfield|skipfield <FieldName> <RegularExpression>)*
        [delimiter <Character>]
```
Added additional option to `<UserTypeEntity>` that allows reading a CSV file to obtain
items that will generate user email addresses.
```
csvdatafile users|groups|groups_ns|groups_susp|ous|ous_ns|ous_susp|
        ous_and_children|ous_and_children_ns|ous_and_children_susp|
        courseparticipants|students|teachers
        ((<FileName>(:<FieldName>)+)|(gsheet(:<FieldName>)+ <UserGoogleSheet>)
                [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>])
        [fields <FieldNameList>]
        (matchfield|skipfield <FieldName> <RegularExpression>)*
        [delimiter <Character>]
```
### 4.82.07

Fixed bug in `gam create/use/update/delete/show/print projects` when `<EmailAddress>` was not specified.

### 4.82.06

Fixed bug where `gam create project` command caused a trap.

### 4.82.05

Fixed bug where `gam get contactphoto` command caused a trap.

### 4.82.04

Fixed bug where `gam printjob` command caused a trap.

### 4.82.03

Fixed bug where `gam update photo` generated the following error:
ERROR: Object of type 'bytes' is not JSON serializable

### 4.82.02

Mobile devices may have embedded newlines, encode them to avoid problems on output.

Fixed bug in `gam info teamdrive` where trap was thrown if the `hidden` field was not present.

### 4.82.01

Enhanced `gam <UserTypeEntity> update calattendees` to provide more options.
* [Users - Calendars - Events](Users-Calendars-Events) Update calendar event attendees

Added commands to hide and unhide Team Drives.
```
gam <UserTypeEntity> hide teamdrive <TeamDriveEntity>
gam <UserTypeEntity> unhide teamdrive <TeamDriveEntity>
```
Fixed code in `gam create user` to avoid this error:
`DeprecationWarning: the method passlib.handlers.sha2_crypt.sha512_ crypt.encrypt() is deprecated as of Passlib 1.7, and will be removed in Passlib 2.0, use .hash() instead.`

### 4.82.00

Added `domains|domains_ns|domains_susp <DomainNameListList>` to `<UserTypeEntity>`. For users with multiple
domains under one Customer ID, this allows selection of users from specific domains.
* `domains <DomainNameListList>` - All users
* `domains_ns <DomainNameListList>` - Non-suspended users
* `domains_susp <DomainNameListList>` - Suspended users
  
Added `attendeestatus [optional] [accepted|declined|needsaction|tentative] <EmailAddress>`
to `gam calendar create/update event` to allow adding an attendee with the specified status.

Added `jsonattendees [charset <Charset>] <JSONData>` and `jsonattendees file <FileName> [charset <Charset>]` arguments
to `gam calendar create/update event` to allow JSON data to be used to set event attendees.

Fixed bug in `gam report <ActivityApplictionName>` where using `start <Time>` but not `end <Time>`
caused an error: `ERROR: end None must be greater than/equal to start YYYY-MM-DDTHH:MM:SS`

Fixed bug in `gam report admin|mobile` where event names were not properly passed to the API.

Made significant code changes related to Unicode strings, there should be no visible effects.

### 4.70.06

Fixed bug in `gam print groups` where use of `namematchpattern` or `descriptionmatchpattern` caused a trap.

### 4.70.05

For consistency, replaced `otherusers` option with `nousers` option in `gam print/show calendars`.
* `noprimary` - Do not display the users's primary calendar
* `nogroups` - Do not display group calendars, email address ends in "@group.calendar.google.com"
* `noresources` - Do not display resource calendars, email address ends in "@resource.calendar.google.com"
* `nosystem` - Do not display system calendars, email address ends in "@group.v.calendar.google.com"
* `nousers` - Do not display users calendars, email address ends in `domain` value from `gam.cfg`.

### 4.70.04

Added `noprimary`, `nogroups`, `noresources`, `nosystem` and `otherusers` options to `gam print/show calendars`.
* `noprimary` - Do not display the users's primary calendar
* `nogroups` - Do not display group calendars, email address ends in "@group.calendar.google.com"
* `noresources` - Do not display resource calendars, email address ends in "@resource.calendar.google.com"
* `nosystem` - Do not display system calendars, email address ends in "@group.v.calendar.google.com"
* `otherusers` - Limits the selection to other user's calendars, equivalent to: `noprimary nogroups noresources nosystem`

For example, to list the calendars shared to a user by other users:
```
gam user user@domain.com show calendars otherusers
```
Added `querytime.* <Time>` option to `gam print filelist/filecounts` to allow times, usually relative,
to be substituted into the `query <QueryDriveFile>` option.
The `querytime.* <Time>` value replaces the string `#querytime.*#` in any queries.
The characters following `querytime` can be any combination of lowercase letters and numbers. This is most useful in scripts
where you can specify a relative date without having to change the script.

For example, to list all files/folders that have been modified in the last year:
```
gam user user@domain.com print filelist query "modifiedTime >= '#querytimelastyear#'" querytimelastyear -1y
```
Added `maxfiles <Integer>` option to `gam print filelist` to limit the number of files listed.
This would typically be used with `orderby` to get the oldest/newest files.

For example, to list the file with the most recent modification date:
```
gam user user@domain.com print filelist orderby modifiedtime descending maxfile 1
```
### 4.70.03

Added command to show a group and its parent groups in CSV format.
```
gam print grouptree <GroupEntity> [todrive <ToDriveAttribute>*]
```
### 4.70.02

Added command to show an indented list of a group and its parent groups.
```
gam show grouptree <GroupEntity>
```
### 4.70.01

The following commands have been deleted as their respective APIs have been deprecated:
```
gam <UserTypeEntity> show gplusprofile
gam <UserTypeEntity> print gplusprofile [todrive <ToDriveAttribute>*]
gam update notification|notifications [(id all)|(id <NotificationID>)*] unread|read|unreadonly
gam delete notification|notifications [(id all)|(id <NotificationID>)*] [unreadonly|unread|read]
gam info notification|notifications [unread|read|unreadonly]
```
Improved column title sorting in `gam print` commands where there are more than 10 fields of the form: `field.N.subfield`.
N will be sorted as a number, not as text, so fields will appear in the proper order. This only applies to fields
at the top level.

### 4.70.00

Starting from initial code by Jay Lee, added support for the Alert Center API.
* [Alert Center](Alert-Center)

To use these commands you must update your gam project and service account authorization.
```
gam update project
gam user user@domain.com check serviceaccount
```
### 4.65.91

Fixed bug where field names including a `_` character were flagged as incorrect in some cases.

### 4.65.90

Clean up error message when trying to download a file from a suspended user.

### 4.65.89

Added editing of JSON data in `gam create/update group` and `gam create/update user` to eliminate read-only attributes.

### 4.65.88

Added `json [charset <Charset>] <JSONData>` and `json file <FileName> [charset <Charset>]` arguments
to `gam create/update group` and `gam create/update user` to allow JSON data to be used to set group and user attributes.

Code and documentation cleanup.

### 4.65.87

Updated `gam forward` to not require a domain in `<EmailAddress>`; the value of `domain` in `gam.cfg` will be used if required.
```
gam <UserTypeEntity> forward <TrueValues> keep|leaveininbox|archive|delete|trash|markread <EmailAddress>
```
### 4.65.86

In `gam create/update group`, all permission role abbreviations were eliminated as they were not consistent.
* `members` - Use `all_members`
* `managers` - Use `owners_and_managers` or `managers_only` as required
* `owners` - Use `owners_and_managers` or `owners_only` as required

### 4.65.85

Code cleanup in `gam create/update/info group` due to corrections in Google APIs.

Fixed bug in `gam update group create/delete/sync/update/clear` where members of the form `uid:<string>` were not properly processed.

Changed the column order in `gam print group-members` to match basic GAM:
* old: id, role, group, email, type, status
* new: group, type, role, id, status, email

### 4.65.84

Fixed bug in `gam sendmail` where `from` argument was ignored when `newuser` argument was used.

### 4.65.83

Fixed bug in `gam report` where `maxactivities` argument was flagged as Invalid Argument.

### 4.65.82

Code and documentation cleanup.

### 4.65.81

Skipped.

### 4.65.80

Updated all commands that deal with group settings:
* https://support.google.com/a/answer/9191148
* https://drive.google.com/file/d/1-ux3z6-hcjsPbhAj_EIwS7cd_emkE-NC/view

During the transition period between March 25 2019 and May 6 2019, the new group settings are available read-only;
this will allow you to evaluate how the new merged settings will work in your environment.
Use the following command to see how the old and new settings relate:
```
gam info group testgroup1 noaliases nogroups nousers
```

Added `nodeprecated` option to `gam info/print groups` to suppress display of the variables that will become
deprecated in May when the new settings become effective.

Added `basic` option to `gam info/print groups` to select these fields for display:
`email,id,name,description,directMembersCount,aliases,nonEditableAliases,adminCreated`.

The order of the columns in the CSV file produced by `gam print groups` has been changed to aid in evaluating the new merged settings.
If you have scripts that expect the fields to be in a particular order, test to see if you have to make changes.

The variable, `print_native_names`, has been deleted from `gam.cfg`; it controlled the field names used in `gam print groups/orgs`.
Now, `gam print groups/org` will always use the native Directory API field names. If you have scripts that process the output
of these two commands, verify that they are using the native field names.

Groups:
* No longer used - `Email,ID,Name,Description,DirectMembersCount,Aliases,NonEditableAliases,Admin_Created`
* Native - `email,id,name,description,directMembersCount,aliases,nonEditableAliases,adminCreated`
Orgs:
* No longer used - `Path,ID,Parent,ParentID,Name,Description,InheritanceBlocked`
* Native - `orgUnitPath,orgUnitId,parentOrgUnitPath,parentOrgUnitId,name,description,blockInheritance`

Added `user_service_account_access_only` to `gam.cfg`. It will typically be used by consultants that do not have client access
to client domains, but only service account access to manage user content: files, messages, calendars. The default value
is false which is appropriate for almost all Gam users.

### 4.65.79

Added `createifnotfound` option to `gam update groups update [member|manager|owner]`. If, when attempting to update
the role of a group member, the group member is not found, this option causes Gam to add the member with the specified role.
```
gam update groups <GroupEntity> update [member|manager|owner] [usersonly|groupsonly] [notsuspended|suspended]
        [delivery allmail|daily|digest|none|disabled] [preview] [createifnotfound] <UserTypeEntity>
```
### 4.65.78

Reverted change introduced in 4.65.77 that indicated that `gam update drivefile` can not use the `parentid/parentname` options to change
the parents for a file/folder. This is incorrect, those options are valid; however there was a bug, now fixed, that prevented the update from succeeding.
Remember, when using this option, all existing parents are replaced by the new parent.
I apologize for the confusion.

### 4.65.77

Updated code and documentation to reflect that `gam update drivefile` must use the `addparents/removeparents` options
to change a file's parents; the `parentid/parentname` options are not valid.

### 4.65.76

Added actual API field names to `<ResourceFieldName>`:
```
        featureinstances|
        resourcecategory|
        resourcedescription|
        resourceemail|
        resourceid|
        resourcename|
        resourcetype|
```
### 4.65.75

Fix coding in `gam show filetree` that caused a trap.

### 4.65.74

Added commands to show domains and domain aliases as an indented list of keys and values.
```
gam show domains [formatjson]
gam show domainaliases|aliasdomains [formatjson]
```
Code cleanup to standardize handling of `formatjson` and `quotechar <Character>` options.

Added `skipids <DriveFileEntity>` option to `gam transfer drive` to handle special cases where you want to prevent selected files from being transferred.

### 4.65.73

Added command `gam print filetree` to allow that data to be output as a CSV file.

### 4.65.72

Following a suggestion submitted by Pawel Szubert to Jay, added `popimap` option to `gam deprovision user`
that disables POP and IMAP access for a deprovisioned user.

### 4.65.71

Added `aggregatebydate [Boolean]` option to `gam report user` to allow data aggregation for multiple users.
* [Reports](Reports) User reports

### 4.65.70

Added `ziptostdout` option to `gam download vaultexport`; this allows the following command structure:
```
gam download vaultexport <MatterItem> <ExportItem> ziptostdout | some program that consumes the Zip file
```
This will only be successful if there is one main Zip file in the export.

### 4.65.69

Added `exportsheetaspdf <String>` to `gam get drivefile` to allow downloading Google Sheets into PDF files.
 * [Users - Drive - Files](Users-Drive-Files) Download files

### 4.65.68

Added `minimumfilesize <Integer>` to `gam print/show filecounts` and `gam show filetree` to allow selection of files with binary content of size >= `<Integer>`.

### 4.65.67

Added `minimumfilesize <Integer>` to `gam print filelist` to allow selection of files with binary content of size >= `<Integer>`.

### 4.65.66

Improvements to `gam report` commands that allow greater ability to select reports and specify dates.
* [Reports](Reports)

### 4.65.65

Added date column for `gam report customer`.

Fixed bug in `gam copy drivefile` that caused the error: `ERROR: 403: fieldNotWritable -The resource body includes fields which are not directly writable.`

### 4.65.64

Handle additional errors in `gam show fileinfo` and `gam print filelist`.

### 4.65.63

Added `sendnotifications <Boolean>` option to `gam transfer calendars|seccals` for backwards compatibility with Basic GAM.

### 4.65.62

Enhanced `<Tag> <Replace>` processing to allow selection of user field `keyword`.

* [Tag Replace](Tag-Replace)

### 4.65.61

Added `todrive_nobrowser` and `todrive_noemail` to `gam.cfg` to provide more control over whether
a browser is opened and/or an email is sent when a `print` command uses the `todrive` option.
Updated `<ToDriveAttribute>` to allow overriding the `gam.cfg` values.
```
<ToDriveAttribute> ::=
        (tduser <EmailAddress>)|
        (tdtitle <String>)|
        (tddescription <String>)|
        (tdsheet <String>)|
        (tdparent id:<DriveFolderID>|<DriveFolderName>)|(tdfileid <DriveFileID>)
        (tdtimestamp [<Boolean>] [tddaysoffset <Number>] [tdhoursoffset <Number])|
        (tdlocalcopy [<Boolean>])|
        (tdnobrowser [<Boolean>])|
        (tdnoemail [<Boolean>])
```
In prior versions of Gam, if `gam.cfg/no_browser` was false or `tdnobrowser` was not specified, a browser would be opened
and no email would be sent. If either of these values was true, no browser would be opened and an email was sent. You
got one or the other actions; now you can now control these actions independently.

IMPORTANT! When you upgrade to this version, issue the following command to set the desired actions:
```
gam select default config todrive_nobrowser <Boolean> todrive_noemail <Boolean> save verify
```
Added `targetuserfolderid <DriveFolderID>` to `gam collect orphans` to allow specifying the folder for orphans by ID.
* [Users - Drive - Orphans](Users-Drive-Orphans)

Fixed bug in `gam print filelist` where `showownedby others` and no `fullquery/query` caused a trap.

Added commands to print calendar settings by calendar; this will be most useful for resource calendars.
* [Calendars](Calendars)

Expanded options in `gam move drivefile` when moving the sub files/folders within the top folder, but not the top folder itself.
Previously, the following option specified this mode of operation.
* `mergewithparent [<Boolean>]` - If `<Boolean>` is True or not specified, the top folder is deleted after its sub files/folders are moved
Now, you can have the same mode of operation but retain the top folder.
* `mergewithparentretain [<Boolean>]` - If `<Boolean>` is True or not specified, the top folder is retained after its sub files/folders are moved

### 4.65.60

Removed return code `NO_DATA_TO_PROCESS_RC = 40` introduced in 4.65.56 as it negatively affects job scripts.

### 4.65.59

Added additional `matchfield` options to `<EventMatchProperty>`.
```
        (matchfield status <RegularExpression>)|
        (matchfield transparency <RegularExpression>)|
        (matchfield visibility <RegularExpression>)
```
* [Calendars - Events](Calendars-Events) Event selection
* [Users - Calendars - Events](Users-Calendars-Events) Event selection

Update code to recognize additional forms of `<DriveFileURL>`; the last two forms were not recognized.
```
<DriveFileURL> ::=
        https://docs.google.com/a/<DomainName>/document/d/<DriveFileID>/<String>
        https://drive.google.com/open?id=<DriveFileID>
        https://www.googleapis.com/drive/v2/files/<DriveFileID>
        https://www.googleapis.com/drive/v2/folders/<DriveFileID>
```
### 4.65.58

Added `calendar` option to `gam info/show/print resources'; this displays the calendar settings of the calendar associated with the resource.

Added the name of the printer to the output of `gam printer showacls/printacls`. For `printacls`, the column name is `printerName`.

### 4.65.57

Fixed bug in `gam print events` where the argument `fields attendees.responsestatus` caused an invalid argument error.

Changed processing in `gam info/delete/update drivefileacl` to not use email address from oauth2.txt in conversion of
an email address to a permission ID.

### 4.65.56

Added a new return code `NO_DATA_TO_PROCESS_RC = 40` that is set when a `gam csv <FileName> gam ...` command
is executed and `<FileName>` contains a header row but no data rows.

Added a new option `updateoufromgroup` to `gam update user` that allows updaing a user's OU based on their group membership.
This would typically be used when an external service creates a Google user and assigns it to a group but does not place it in an OU.
* [Users](Users) - Update a user's OU based on group membership

### 4.65.55

Skipped.

### 4.65.54

Set the GAM return code to (`NO_ENTITIES_FOUND = 60`) when `gam print filelist` finds no files to print.

### 4.65.53

Fixed bug in `gam print/show events` that caused an exception when the `matchfield` option was specified.

Added `matchfield attendeespattern <RegularExpression>` to `gam print/show events` to allow selection of events
by pattern matching against the attendee list.
For example, to print all events with any attendee with "staff" in their email address:
```
gam user user@domain.com print events primary matchfield attendeespattern "staff"
```
### 4.65.52

Fixed bug in `gam print users countsonly` that reported inaccurate counts.

Fixed bug in `gam print group-members` where group members with no status, typically non-domain addresses, caused an exception.

### 4.65.51

Fixed bug in `get drivefile` that caused an exception.

### 4.65.50

Added abreviations for options `drivefilename` and `anydrivefilename`.
* `name` = `drivefilename`
* `anyname` = `anydrivefilename`

These are equivalent:
```
gam user user@domain.com show fileinfo drivefilename "My File Name"
gam user user@domain.com show fileinfo name "My File Name"
```
### 4.65.49

Fixed a bug in `gam move drivefile` where source files were being copied unnecessarily
rather than simply being moved.

Improve error handling in `gam copy/move drivefile`.

## 4.65.48

Added `mincroscounts`, `maxcroscounts`, `minusercounts` and `maxusercounts` to `gam print orgs`.
OUs will only be displayed if the number of ChromeOS devices and/or users falls within the min/max values.
Additional columns are generated to display the number and status of ChromeOS devices and users in each OU.

Examples:
* Show all OUs with at least one user.
```
gam print orgs minusercount 1
```
* Show all OUs with no users.
```
gam print orgs maxusercount 0
```
* [Organizational Units](Organizational-Units) - Print organizational units

### 4.65.47

You can now use a user's Google Doc to supply data to Gam commands by specifying two items:
```
<UserGoogleDoc> ::=
        <EmailAddress> <DriveFileIDEntity>|<DriveFileNameEntity>|(<TeamDriveNameEntity> <TeamDriveFileNameEntity>)
```
* `gdoc <UserGoogleDoc>` - Google Doc

You can now use a user's Google Sheet to supply data to Gam commands by specifying three items:
```
<UserGoogleSheet> ::=
        <EmailAddress> <DriveFileIDEntity>|<DriveFileNameEntity>|(<TeamDriveNameEntity> <TeamDriveFileNameEntity>)  <SheetName>
```
* `gsheet(:<FieldName>)+ <UserGoogleSheet>` - Google Sheet and field names
* `gsheet <UserGoogleSheet>` - Google sheet

* [Collections of ChromeOS Devices](Collections-of-ChromeOS-Devices)
* [Collections of Users](Collections-of-Users)
* [Collections of Items](Collections-of-Items)
* [Bulk Processing](Bulk-Processing)

Examples

Execute a Gam command on user@domain.com's Google Sheet UserSheet sheet NewUsers.
```
gam redirect stdout - multiprocess csv gsheet user@domain.com drivefilename UserSheet NewUsers gam info user ~primaryEmail name nogroups nolicenses
```
Add users to a group from a Google Sheet.
```
gam update group group@domain.com add members csvfile gsheet:primaryEmail user@domain.com drivefilename UserSheet NewUsers
```
Add users to a group from a Google Doc.
```
gam update group group@domain.com add members file gdoc user@domain.com drivefilename UserDoc
```
Execute a batch of commands from a Google Doc.
```
gam batch gdoc admin@domain.com drivefilename BatchSyncGroupsFromOUs
```
### 4.65.46

At Jay's suggestion changed `gam get drivefile` to allow the option `targetname -` which will output the downloaded file to stdout;
this option will be most useful in conjunction with the `csvsheet <String>` option that downloads a specific sheet from a Google Sheets file.

For example, the following command downloads sheet NewUsers from Google Sheet UserSheet and then executes a gam command on that CSV file.
```
gam user user@domain.com get drivefile drivefilename UserSheet csvsheet NewUsers targetname - | gam redirect stdout - multiprocess csv - gam info user ~primaryEmail name nogroups nolicenses
```
It is equivalent to the following two commands:
```
gam user user@domain.com get drivefile drivefilename UserSheet csvsheet NewUsers targetname Users
gam redirect stdout - multiprocess csv Users.csv gam info user ~primaryEmail name nogroups nolicenses
```
* In the first command, the extension `.csv` is automatically added to the `targetname Users` file
* The `redirect stdout - multiprocess` option produces clean output from the multiple processes

### 4.65.45

Enhanced `gam delete/update projects` commands to allow more project selection options.
* [Authorization](Authorization)

### 4.65.44

Added the ability to display all message headers in `gam print/show messages/threads`; use the `headers all` option.
```
gam <UserTypeEntity> show messages|threads (((query <QueryGmail>) (matchlabel <LabelName>) [or|and])* [quick|notquick] [max_to_show|max_to_process <Number>] [includespamtrash])|(ids <MessageIDEntity>)
        [countsonly] [headers all|<SMTPHeaderList>] [showlabels] [showbody] [showsize] [showsnippet] [showattachments [attachmentnamepattern <RegularExpression>]]
gam <UserTypeEntity> print messages|threads (((query <QueryGmail>) (matchlabel <LabelName>) [or|and])* [quick|notquick] [max_to_print|max_to_process <Number>] [includespamtrash])|(ids <MessageIDEntity>)
        [countsonly] [headers all|<SMTPHeaderList>] [showlabels] [showbody] [showsize] [showsnippet] [convertcrnl] [delimiter <Character>] [todrive <ToDriveAttribute>*]
```
### 4.65.43

Added `csvsheet <String>` argument to `gam get drivefile` to allow downloading a specific sheet
from a Google Sheets file in CSV format.
* [Users - Drive - Files](Users-Drive-Files) See Download files

Added `gam print projects` command.
* [Authorization](Authorization)

### 4.65.42

Correct onscreen instructions for `gam create/use project` to match Google admin console screens.

### 4.65.41

Added `sync` option to `gam update org/orgs`. A synchronize operation gets the current members in the `<OrgUnitItem>/<OrgUnitEntity>`
and a list of users from `<UserTypeEntity>/<CrOSTypeEntity>`:
* Members in the `OU` but not in `<UserTypeEntity>/<CrOSTypeEntity>` will be moved to `OU` / or the `OU` specified in `removetoou <OrgUnitItem>`
* Members in `<UserTypeEntity>/<CrOSTypeEntity>` but not in the `OU` are moved to the `OU`
* Members in the `OU` and in `<UserTypeEntity>/<CrOSTypeEntity>` are unaffected
Remember: think before you sync.
```
gam update org|ou <OrgUnitItem> sync <CrOSTypeEntity> [removetoou <OrgUnitItem>] [quickcrosmove [<Boolean>]]
gam update org|ou <OrgUnitItem> sync <UserTypeEntity> [removetoou <OrgUnitItem>]
gam update orgs|ous <OrgUnitEntity> sync <CrOSTypeEntity> [removetoou <OrgUnitItem>] [quickcrosmove [<Boolean>]]
gam update orgs|ous <OrgUnitEntity> sync <UserTypeEntity> [removetoou <OrgUnitItem>]
```
Starting from code supplied by Gavin Lam, added a command to allow Gam to use previously defined projects.
Added additional commands to delete and display projects.
* [Authorization](Authorization)

### 4.65.40

Modified `gam printer create/delete` to handle creating/deleting public scope ACL.
```
gam printer|printers <PrinterIDEntity> create print public
gam printer|printers <PrinterIDEntity> delete public
```
### 4.65.39

Improve error handling for `gam info contact/gal`.

### 4.65.38

Added `peoplelookup` and `peoplelookupuser <EmailAddress>` options to `gam print group-members`. When one of these options
is specified, GAM will use the People API to retrieve names for user members not in the domain. Names are not retrieved
in all cases and success is dependent on what user is used to perform the retrievals.
* `peoplelookup` - Use the administrator named in oauth2.txt to perform the retrievals
* `peoplelookupuser <EmailAddress>` - Use <EmailAddress> to perform the retrievals

To enable this feature you must perform the following commands:
```
gam update project
gam oauth create - Enable the People API
```
### 4.65.37

Simplified specifying Team Drive restrictions.
```
<TeamDriveRestrictionsSubfieldName> ::=
        adminmanagedrestrictions|
        copyrequireswriterpermission|
        domainusersonly|
        teammembersonly
```
* Previously, you had to enter: `restrictions.<TeamDriveRestrictionsSubfieldName>`
* That is still supported but now you can enter: `<TeamDriveRestrictionsSubfieldName>`
* The following are equivalent:
```
gam user user@domain.com update teamdrive <TeamDriveID> restrictions.domainusersonly false
gam user user@domain.com update teamdrive <TeamDriveID> domainusersonly false
```
### 4.65.36

Fixed bug in `gam print group-members` where member name was not being printed when requested.

Added domain administrator access for updating basic Team Drive settings.
```
gam update teamdrive <TeamDriveEntity> [name <Name>]
        [(theme|themeid <String>) | ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
        [<TeamDriveRestrictionsSubfieldName> <Boolean>]
gam <UserTypeEntity> update teamdrive <TeamDriveEntity> [adminaccess|asadmin] [name <Name>]
        [(theme|themeid <String>) | ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
        [<TeamDriveRestrictionsSubfieldName> <Boolean>]
```
### 4.65.35

Updated `gam report users` to support new `orgUnitID` argument in Reports API.
```
gam report users|user [todrive <ToDriveAttribute>*] [date <Date>] [nodatechange | (fulldatarequired all|<ReportsAppList>)]
        [(user all|<UserItem>)|(orgunit|org|ou <OrgUnitPath>)|(select <UserTypeEntity>)] (filtertime.* <Time>)* [filter|filters <String>] [fields|parameters <String>]
        [maxactivities <Number>] [maxresults <Number>]
```
Select the users for whom information is desired.
* `user all` - All users, the default
* `user <UserItem>` - An individual user
* `orgunit|org|ou <OrgUnitPath>` - All users in the specified OU
* `select <UserTypeEntity>` - A selected collection of users, e.g., `select group staff@domain.com`

### 4.65.34

Added `updatenotes <String>` option to `gam update cros` to allow updating of the `notes` field while retaining the existing value.
If you specify the `updatenotes <String>` option and it contains the string `#notes#`, the existing notes value will replace `#notes#`.
This requires an additional API to get the existing value.
For example, if you have a CSV file, UpdateCrOS.csv with two columns: deviceId,notes
this command will add a new line of notes to the front of the existing notes:
```
gam csv UpdateCrOS.csv gam update cros ~deviceId updatenotes "~~notes~~\n#notes#"
```
### 4.65.33

Handle `Gateway Timeout` errors.

### 4.65.32

Added `mergewithparent [<Boolean>]` option to `gam copy/move drivefile` to allow copying/moving
the contents of a folder but not the folder itself.
* [Users - Drive - Copy/Move](Users-Drive-Copy-Move)

### 4.65.31

Fixed bug in `gam show group-members` where a group member without a status caused a trap.

### 4.65.30

Added `fullpath` option to `gam print filelist`. Currently, if you use the `query/select` and `filepath` options,
GAMADV-XTD only displays file path information back to the selected file or folder. With the `fullpath` option,
GAMADV-XTD will display information as far back to the root (My Drive or Team Drive) as possible.
 * [Users - Drive - Files](Users-Drive-Files)

### 4.65.29

Google has introduced Drive Activity API v2; it adds time and action filtering and has reorganized the format of the data.
Drive Activity API v1 will be deprecated in December 2019. GAMADV-XTD supports both versions of the API.
* https://developers.google.com/drive/activity/v2/migrating
* https://developers.google.com/drive/activity/v2/reference/rest/v2/activity/query
* [Users - Drive - Activity/Settings](Users-Drive-Activity-Settings)

Code cleanup.

### 4.65.28

Changed code in `gam undelete user` to drop requirement that OUs with spaces require two levels of quoting.
For example, you only need double quotes surrounding an OU with spaces in the name.
```
gam undelete user user@domain.com org "/Path/To OU with Spaces"
```
### 4.65.27

Fixed bug in `gam clear contacts` where contacts that matched `emailclearpattern <RegularExpression>` lost their
contact group information.

### 4.65.26

Fixed bug in `gam transfer calendars` that caused a trap when the `append` option was used.

### 4.65.25

Made `forwards` a synonym for `forward` in the following commands:
```
gam <UserTypeEntity> show forward|forwards
gam <UserTypeEntity> print forward|forwards [enabledonly] [todrive <ToDriveAttribute>*]
```
### 4.65.24

Added the ability to negate the result of a permission match, this allows for more complex match criteria.
For example, `pm type group emailaddress group@domain.com em pm not type user user@domain.com em pmm and`
will select those files shared with group group@domain.com and not shared with user user@domain.com.

Previously, when a permission match was used with print filelist, all permission fields were displayed; this caused
a large number of fields to be displayed. Now, only the fields used in the match are displayed. If you want all permission
fields displayed, add `permissions` to the fields list or you can specify permissions subfields to be displayed in addition to
the match fields.

### 4.65.23

Handle API errors in `gam print filelist/filecounts` when query `"'xxxyyyxx' in parents"` is used and `xxxyyyzzz` is not a valid file ID.

### 4.65.22

Extended permission matching to `gam show filetree`.

Code cleanup.

### 4.65.21

Code cleanup.

Added additional error handling to `gam update drivefile` when modifying
options `restricted/viewerscancopycontent/copyrequireswriterpermission`.

### 4.65.20

Handle additional ownership change error in gam transfer drive.

### 4.65.19

Added abbreviations for the permission match keywords.
* [Users - Drive - Files](Users-Drive-Files) see Permission matches

### 4.65.18

Added `tddescription <String>` and `tdsheet <String>` to `<ToDriveAttribute>` to allow setting an uploaded
CSV file description and sheet name.
* [Todrive](Todrive)

Added options to `print filelist/filecounts` that allow selection of files based on their permissions.
For example, to see all of a user's files that are shared with anyone:
```
gam user user@domain.com print filelist id title permissionmatch type anyone
```
* [Users - Drive - Files](Users-Drive-Files) see Permission matches

### 4.65.17

Backed out the `gam <UserTypeEntity> language <Language>` language change in 4.65.11.
There seem to be three language settings for Google: Gmail, all other Google products and a User's language abilities.
* Gmail: `gam <UserTypeEntity> language <Language>`
* Other Google products: I don't see API support for this.
* User's language abilities: `gam update user <UserTypeEntity> language <LanguageList>`

### 4.65.16

Further extended the `gam print/show filecounts` commands to include the Team Drive name in the output in addition to the
Team Drive ID when the select <TeamDriveEntity> option is used.

### 4.65.15

Handle additional ownership change error in `gam transfer drive`.

### 4.65.14

Code cleanup.

Extended the `gam print/show filecounts` commands to include the Team Drive ID in the output
when the `select <TeamDriveEntity>` option is used. This lets you get file counts for all of
a user's Team Drives. With that output you can identify empty Team Drives.
```
gam redirect csv ./TeamDrives.csv user user@domain.com print teamdrives role organizer fields id,name
gam redirect csv ./TeamDriveFileCounts.csv multiprocess csv ./TeamDrives.csv gam user ~User print filecounts select teamdriveid ~id
```
### 4.65.13

Code cleanup.

Added additional error checking to `gam create teamdrive` to handle errors when building multiple Team Drives for a user.

### 4.65.12

Added options to `gam transfer calendar` that allow updating of calendar settings as part of the transfer.
* [Users - Calendars - Access](Users-Calendars-Access)

### 4.65.11

Added `show_api_calls_retry_data` to `gam.cfg`. When true, Gam will display API calls retry data at the end of ececution.
This data can be used to determine if rate limiting measures should be used.

Fixed problem on Windows where a Gam command using service account access running for over an hour would throw a trap.

Previously, the command `gam <UserTypeEntity> language <Language>` used the Email Settings API; it no longer seems to function.
It has been recoded to use the Directory API and is equivalent to `gam update user <UserTypeEntity> language <Language>`.

### 4.65.10

Added basic rate limiting of Google API calls. Google has several quota limits, one of them is the number
of API calls per 100 seconds. Two variables have been added to `gam.cfg` to implement rate limiting.
* `api_calls_rate_check` - Should rate of Google API calls per 100 seconds be checked; default: False
* `api_calls_rate_limit` - Limit on number of Google API calls per 100 seconds; default: 1000; range: 100 - Unlimited

The limits applicable to your account are found on the Developers Console, IAM & admin Quotas page.

### 4.65.09

Added additional error handling to several calendar commands.

### 4.65.08

Added options to <UserCalendarAddEntity> and <UserCalendarEntity> to allow selection of calendars from courses.
All gam <UserTypeEntity> commands that reference calendars, calendar lists, calendar ACLs and calendar events can
use these options.

* [Users - Calendars](Users-Calendars)
* [Users - Calendars - List](Users-Calendars-List)
* [Users - Calendars - Access](Users-Calendars-Access)
* [Users - Calendars - Events](Users-Calendars-Events)

### 4.65.07

Added `fields <EventFieldNameList>` option to `gam info/show/print events` to allow selection of specific event fields to display.

* [Calendars - Events](Calendars-Events)
* [Users - Calendars - Events](Users-Calendars-Events)

Enhanced `<Tag> <Replace>` processing to allow greater selection of user fields.

* [Tag Replace](Tag-Replace)

### 4.65.06

Added command to display Google license counts in "keyword: value" form.
```
gam show licenses [(products|product <ProductIDList>)|allproducts|(skus|sku <SKUIDList>)|allskus|gsuite]
```
Added `countsonly` option to `gam print licenses` to allow display of Google license counts in CSV form.
```
gam print licenses [todrive <ToDriveAttributes>*] [(products|product <ProductIDList>)|(skus|sku <SKUIDList>)|allskus|gsuite] [countsonly]
```
Both commands have additional options for selecting which products/SKUs to display.
* `allskus` - Select all Google product SKUs
* `gsuite` - Select GSuite products: Google-Apps and 101031

### 4.65.05

Handle trap caused by invalid date returned by Google Drive API.

### 4.65.04

Fixed an error on Windows that occurred when `redirect csv filename.csv multiprocess` was specified but filename.csv was locked by another process.

Added the ability to select invdividual file label fields in `gam show fileinfo/gam print filelist`.
The fields can be specifed with the full name or the just the portion to the right of `labels.`.
This is for backwards compatibility with GAMADV-X; the actual field names are shown.
```
<DriveLabelsSubfieldName> ::=
        labels.modified|        # modifiedByMe
        labels.restricted|      # copyRequiresWriterPermission
        labels.starred|         # starred
        labels.trashed|         # trashed
        labels.viewed           # viewedByMe
```
### 4.65.03

Currently, when you add a delegate for a user, the delegate is enabled to access the user's mail. Google is changing the Gmail API
so that the delegate is also enabled to access the user's contacts. Existing contacts must be updated to acquire this additional access.
```
gam <UserTypeEntity> update delegate|delegates [<UserEntity>]
```
If `<UserEntity>` is omitted, all of a user's accepted delegates are updated.

The Gmail API appears to require an additional Service Account scope to access delegates.
Do this command; sustitute a valid email address for user@domain.com.
```
gam user user@domain.com check serviceaccount
```
You might see the following scopes fail:
```
  Scope: https://www.googleapis.com/auth/gmail.modify                , Checked: FAIL (10/18)
```
Follow the directions to authorize the Service Account scopes.

### 4.65.02

Added options to `gam print courses/course-announcements/course-work/course-submissions` to allow selection of items
created/updated/scheduled within a particular time frame.
```
        [timefilter creationtime|updatetime|scheduledtime] [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>]
```
* `timefilter creationtime|updatetime|scheduledtime` - specifies the field to monitor: `creationtime` and `updatetime` are defined for all four course items;
  `scheduledtime` is defined for `course-announcements` and `course-work`.
* `start|starttime <Date>|<Time>` - specifies the start of the time frame; if not specified, the time frame will be open ended at the start.
* `end|endtime <Date>|<Time>` - specifies the end of the time frame; if not specified, the time frame will be open ended at the end.
For the filter to apply, `timefilter` and at least one of `start|starttime` and `end|endtime` must be specified.

### 4.65.01

The Admin Settings API was turned off on 2018/10/31; here are the changes.
* `gam info domain` and `gam info instance` will no longer display these values:
```
    Maximum Users, Current Users, Domain Edition, Customer PIN
    SSO Enabled, SSO Signon Page, SSO Logout Page, SSO Password Page, SSO Whitelist IPs, SSO Use Domain Specific Issuer
    SSO Key Algorithm, SSO Key Format, SSO Key Modulus, SSO Key Exponent, SSO Key yValue, Full SSO Key
```
The following commands are no longer valid:
```
gam info instance logo <FileName>
gam info domain logo <FileName>
gam update instance sso_settings [enabled <Boolean>] [sign_on_uri <URI>] [sign_out_uri <URI>] [password_uri <URI>] [whitelist <CIDRnetmask>] [use_domain_specific_issuer <Boolean>]
gam update instance sso_key <FileName>
gam update instance logo <FileName>
```

Added options to `gam create sendas` to allow sendas addresses outside of your domain.
* See: https://developers.google.com/gmail/api/v1/reference/users/settings/sendAs#resource
```
gam <UserTypeEntity> [create|add] sendas <EmailAddress> <String> [signature|sig <String>|(file <FileName> [charset <CharSet>]) (replace <Tag> <UserReplacement>)*]
        [html [<Boolean>]] [replyto <EmailAddress>] [default] [treatasalias <Boolean>]
        [smtpmsa.host <SMTPHostName> smtpmsa.port 25|465|587 smtpmsa.username <UserName> smtpmsa.password <Password> [smtpmsa.securitymode none|ssl|starttls]]
```

### 4.65.00

Added `delete_cleared_contacts_with_no_emails` option to `gam clear contacts`.
A contact may contain no email addresses after matching email addresses are cleared. If you do not want to keep contacts with no
email addresses after clearing, use the `delete_cleared_contacts_with_no_emails` option and they will be deleted.
Contacts with no email addresses before clearing will not be affected.

User contacts may be assigned to Contact Groups or may be unassigned and appear under `Other Contacts`. The Contacts API
allows selection of contacts by Contact Group; in Gam you specify `selectcontactgroup <ContactGroupItem>`. However, the API
does not allow selection of contacts from the Other Contacts section. If you specify `selectothercontacts`, then GAM will select only the contacts from "Other Contacts".
```
<UserContactSelection> ::=
        [query <QueryContact>] [(selectcontactgroup <ContactGroupItem>)|selectothercontacts] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
```

### 4.61.25

Fixed bug in `gam print/show sites` that caused a trap.

### 4.61.24

Fixed bug in `gam print/show messages` that caused a trap.

### 4.61.23

Updated `gam print groupmembers` to get delivery options for members; you must explicitly specify `delivery` in the fields option.
(Both `delivery` and `delivery_settings` are recognized as the field name.)
This is currently expensive, it takes a separate API call per member per group to get this data; use sparingly.
If the members list API starts to return the delivery option data, then GAM will use that and not make the per member API calls.
For example:
```
gam print groupmembers group testgroup fields role,group,email,type,status,delivery
```

Added command `gam clear contacts` to help clear old email addresses out of domain shared contacts and user contacts.
Typically, you would select contacts by `emailmatchpattern <RegularExpression>` (and optionally `emailmatchtype work|home|other|<String>`),
then the matching email addresses will be deleted from the contact's email list. Email addresses that don't match will be unaffected.
You can specify `emailclearpattern <RegularExpression>` (and optionally `emailcleartype work|home|other|<String>`) if you want to
clear email addresses other than the ones used to match the contacts or if you specify `<ContactEntity>`.
```
<ContactSelection> ::=
        [query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
gam clear contacts <ContactEntity>|<ContactSelection> [emailclearpattern <RegularExpression>] [emailcleartype work|home|other|<String>]
<UserContactSelection> ::=
        [query <QueryContact>] [selectcontactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
gam <UserTypeEntity> clear contacts <ContactEntity>|<UserContactSelection> [emailclearpattern <RegularExpression>] [emailcleartype work|home|other|<String>]
```
For example, you want to eliminate any contact email addresses that use your company's old domain name.
First, do `show contacts emailmatchpattern "<RegularExpression>"` to verify that you're getting the right contacts.
Then do `clear contacts emailmatchpattern "<RegularExpression>"` to clear the email addresses.
```
gam user user@domain.com show contacts emailmatchpattern ".*@olddomain.com" fields email
gam user user@domain.com clear contacts emailmatchpattern ".*@olddomain.com"
```

### 4.61.22

Added `delivery` option to `gam update group create/sync/update`; this allows you to set the delivery option for group members.
```
gam update group|groups <GroupEntity> create|add [owner|manager|member] [usersonly|groupsonly] [notsuspended|suspended]
        [delivery allmail|abridged|daily|digest|none|nomail|disabled] [preview] <UserTypeEntity>
gam update group|groups <GroupEntity> sync [owner|manager|member] [usersonly|groupsonly] [addonly|removeonly] [notsuspended|suspended]
        [delivery allmail|abridged|daily|digest|none|nomail|disabled] [preview] <UserTypeEntity>
gam update group|groups <GroupEntity> update [owner|manager|member] [usersonly|groupsonly] [notsuspended|suspended]
        [delivery allmail|abridged|daily|digest|none|nomail|disabled] [preview] <UserTypeEntity>
```
At the moment, the Google API does not provide delivery information when you list the members of a group, you must
make a API call per member to get delivery information. The following commands will display delivery information.
```
gam <UserTypeEntity> info member|group-members <GroupEntity>
gam info member|group-members <UserTypeEntity> <GroupEntity>
```

### 4.61.21

Added `adminaccess` option to `gam create classroominvitation`. By default, classroom invitations are issued by
the owner of the course, the `adminaccess` option causes the invitations to be issued by the admin named in `oauth2.txt`.
```
gam <UserTypeEntity> create classroominvitation courses <CourseEntity> [role owner|student|teacher]
        [adminaccess|asadmin] [csvformat] [todrive <ToDriveAttributes>*] [formatjson] [quotechar <Character>]
```
### 4.61.20

Added support for new ChromeOS fields: `cpuStatusReports`, `diskVolumeReports` and `systemRamFreeReports`. These fields
are supported in `gam info cros` and `gam print cros`.

### 4.61.19

Fixed bug in `gam create/update user` where use of the `crypt|sha|sha1|sha-1|md5|nohash` options caused a trap.

Added error check in `gam create/update group` to confirm that `customreplyto <EmailAddress>` is specified when
`replyto reply_to_custom` is specified.

### 4.61.18

Fixed parsing bug in `gam print cros` command.

### 4.61.17

Changed the `gam create/update course copyfrom` option to use Service Accounts for authorization
rather than the special teacher oauth2.txt files.

You must authorize additional Service Account scopes to use `gam create/update course copyfrom` with the
Service Account authorizations.
Do this command; sustitute a valid email address for user@domain.com.
```
gam user user@domain.com check serviceaccount
```
You might see the following scopes fail:
```
    Scope: https://www.googleapis.com/auth/classroom.announcements     , Checked: FAIL (6/17)
    Scope: https://www.googleapis.com/auth/classroom.coursework.students, Checked: FAIL (7/17)
    Scope: https://www.googleapis.com/auth/classroom.rosters           , Checked: FAIL (8/17)
```
Follow the directions to authorize the Service Account scopes.

The following commands have been deleted as they are no longer required. 
```
gam <UserTypeEntity> create classroomoauth2
gam <UserTypeEntity> delete classroomoauth2
gam <UserTypeEntity> info classroomoauth2
```
All files named `classroom-<OwnerID>-oauth2.txt` in the directory specified by `config_dir` in `gam.cfg` can be deleted.

### 4.61.16

Updated `gam create classroominvitation` to send invitations as the owner of the course rather than as
the Google admin in oauth2.txt.

### 4.61.15

Fixed bug in `gam move drivefile` that threw an exception.

### 4.61.14

Simplify `gam <UserTypeEntity> add/delete groups`; handle additional errors.

### 4.61.13

Improved handling of Quota Exceeded errors when updating group membership.
Gam processes the members in batches and pauses between batches in order to avoid exceeding Google's quota limits. The size of the batch
is set in `gam.cfg/batch_size` and the pause in `gam.cfg/inter_watch_wait`. For each batch, if the quota rate limit is exceeded, Gam increases `inter_batch_wait` by .25 seconds.
You can set these values on the command line:
```
gam config batch_size 20 inter_batch_wait 1 update group testgroup@domain.com add/clear/delete/sync members ...
```

Added command to clear(remove) students or teachers from a course. For teachers, the owner teacher will not be removed.
```
gam course <CourseID> clear teachers|students
gam courses <CourseEntity> clear teachers|students
```

Added support for Google Classroom invitations:
```
gam <UserTypeEntity> create classroominvitation courses <CourseEntity> [role owner|student|teacher]
        [csvformat] [todrive <ToDriveAttributes>*] [formatjson] [quotechar <Character>]
gam <UserTypeEntity> accept classroominvitation (ids <ClassroomInvitationIDEntity>)|([courses <CourseEntity>] [role all|owner|student|teacher])
gam <UserTypeEntity> delete classroominvitation (ids <ClassroomInvitationIDEntity>)|([courses <CourseEntity>] [role all|owner|student|teacher])
gam <UserTypeEntity> show classroominvitations [role all|owner|student|teacher]
        [formatjson]
gam <UserTypeEntity> print classroominvitations [todrive <ToDriveAttributes>*] [role all|owner|student|teacher]
        [formatjson] [quotechar <Character>]

gam show classroominvitations (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [role all|owner|student|teacher] [formatjson]
gam print classroominvitations [todrive <ToDriveAttributes>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [role all|owner|student|teacher] [formatjson] [quotechar <Character>]
```
You must authorize an additional Service Account scope to use these commands.
Do this command; sustitute a valid email address for user@domain.com.
```
gam user user@domain.com check serviceaccount
```
You should see the following scope fail:
```
Scope: https://www.googleapis.com/auth/classroom.rosters           , Checked: FAIL (6/15)
```
Follow the directions to authorize the Service Account scopes.

### 4.61.12

Added `preview` option to `gam update group create/delete/sync/update/clear`; if specified, the changes will be previewed but not executed.
```
gam update group|groups <GroupEntity> create|add [owner|manager|member] [usersonly|groupsonly] [notsuspended|suspended] [preview] <UserTypeEntity>
gam update group|groups <GroupEntity> delete|remove [owner|manager|member] [usersonly|groupsonly] [notsuspended|suspended] [preview] <UserTypeEntity>
gam update group|groups <GroupEntity> sync [owner|manager|member] [usersonly|groupsonly] [addonly|removeonly] [notsuspended|suspended] [preview] <UserTypeEntity>
gam update group|groups <GroupEntity> update [owner|manager|member] [usersonly|groupsonly] [notsuspended|suspended] [preview] <UserTypeEntity>
gam update group|groups <GroupEntity> clear [member] [manager] [owner] [notsuspended|suspended] [preview]
```
### 4.61.11

Fixed bug in `gam update group clear members` that caused a trap.

### 4.61.10

The Google Drive API v3 has deprecated the drive file field `viewersCanCopyContent`; it is now called `copyRequiresWriterPermission`.
The description of the `copyRequiresWriterPermission` field in the API documentation is:
* "Whether the options to copy, print, or download this file, should be disabled for readers and commenters."

GAM still recognizes the `viewersCanCopyContent` field name; n.b., the sense of the two field names is reversed:
* `viewersCanCopyContent False` = `copyRequiresWriterPermission True`
* `viewersCanCopyContent True` = `copyRequiresWriterPermission False`

GAM properly sets the value of `copyRequiresWriterPermission` regardless of the option used on the command line.

### 4.61.09

Handle rare HTTP retry error.

Fixed bug in `gam copy drivefile` that caused the following error:
"ERROR: 403: fieldNotWritable - The resource body includes fields which are not directly writable."

### 4.61.08

Added `cc <EmailAddressEntity>`, `bcc <EmailAddressEntity>` and  `singlemessage <Boolean>` options to` gam sendemail`.
```
gam sendemail <EmailAddressEntity> [from <UserItem>] [replyto <EmailAddress>]
        [cc <EmailAddressEntity>] [bcc <EmailAddressEntity>] [singlemessage [<Boolean>]]
        [subject <String>] [message <String>|(file <FileName> [charset <CharSet>])]
        (replace <Tag> <String>)* [html [<Boolean>]] (attach <FileName>)*
        [newuser <UserItem> firstname|givenname <String> lastname|familyname <string> password <Password>]
```
By default, a separate email is sent to each recipient; this isolates the recipient email addresses.
If any of these options are specified, a single email will be sent to all of the recipients:
* `cc <EmailAddressEntity>`
* `bcc <EmailAddressEntity>`
* `singlemessage True`

Code cleanup of exception handling.

Added checking to avoid an API bug when trying to upload a zero-length file with `gam create/update drivefile`.

### 4.61.07

Added error checking so that `gam <UserTypeEntity> delete backupcodes` and `gam <UserTypeEntity> deprovision`
do not throw a trap for a suspended user.

### 4.61.06

Fixed a bug in `gam <UserTypeEntity> delete contacts` that caused a trap for a suspended user.

### 4.61.05

Add ability to add attachments in `gam sendemail`.
```
gam sendemail <EmailAddressEntity> [from <UserItem>] [replyto <EmailAddress>] [subject <String>] [message <String>|(file <FileName> [charset <CharSet>])]
        (replace <Tag> <String>)* [html [<Boolean>]] (attach <FileName>)*
        [newuser <UserItem> firstname|givenname <String> lastname|familyname <string> password <Password>]
```
Google is adding a new role for team drive files, see: https://gsuiteupdates.googleblog.com/2018/09/new-content-manager-role-in-team-drives.html
Added fileorganizer role for team drive file permissions.
```
<DriveFileACLRole> ::= commenter|editor|fileorganizer|organizer|owner|reader|writer
<TeamDriveACLRole> ::= commenter|fileorganizer|organizer|reader|writer
```
### 4.61.04

Previously, Gam issued an error if the `start <Time>` in gam report was earlier that 180 days before today as Google would issue an error if it was.
Now, Google adjusts the start time to the earliest acceptable value so the check by Gam is unnecessary.

### 4.61.03

Fixed bug in `gam <UserTypeEntity> print filelist select orphans` that gave an invalid error message.

Added `formatjson` option to `gam info/print mobile`; added `quotechar <Character>` option to `gam print mobile`.

### 4.61.02

Google allows mixed-case aliases and requires the exact case when deleting an alias; allow mixed case aliases
and delete a mixed-case alias regardless of case specified on the command line.

### 4.61.01

Fixed bug in `gam <UserTypeEntity> print users` where `allfields|full|basic` options were ignored.

### 4.61.00

Fixed bug in `gam print filelist` where the `anyowner` option was ignored.

Updated `gam sendemail` to allow empty subjects and messages.

Enhanced all guardian commands to support a syntax similar to other commands.
* [Classroom - Guardians](Classroom-Guardians)
* Added a command to clear all guardian invitations and accepted guardians for a student.
* Added a command to sync guardians where the new set of guardians is specified in the command line
and Gam deletes any pending guardian invitations and accepted guardians that are not in the new set and sends
invitations to the members in the new set that don't have a pending invitation or have not accepted.
* Multiple guardians can be specified in create, cancel, delete and sync.
* Added formatjson option to gam show/print guardians; added quotechar <Character> option to gam print guardians.
```
gam <UserTypeEntity> create|add guardian|guardianinvite|inviteguardian <GuardianEntity>
gam <UserTypeEnfity> cancel guardianinvitation|guardianinvitations <GuardianInvitationIDEntity>
gam <UserTypeEntity> delete guardian|guardians <GuardianEntity> [accepted|invitations|all]
gam <UserTypeEntity> clear guardian|guardians [accepted|invitations|all]
gam <UserTypeEntity> sync guardian|guardians <GuardianEntity>
gam <UserTypeEntity> show guardian|guardians [accepted|invitations|all] [states <GuardianInvitationStateList>] [invitedguardian <EmailAddress>]
        [showstudentemails] [formatjson]
gam <UserTypeEntity> print guardian|guardians [todrive <ToDriveAttribute>*] [accepted|invitations|all] [states <GuardianInvitationStateList>] [invitedguardian <EmailAddress>]
        [showstudentemails] [formatjson] [quotechar <Character>]
```
For example, your school SIS produces a CSV file, StudentGuardians.csv, each evening with two columns: Student,Guardian.
There is no indication as to what changes have been made from the night before. The following command will perform the necessary changes.
```
gam csvkmd users StudentGuardians.csv keyfield Student datafield Guardian sync guardians csvdata Guardian
```
Added `issuspended <Boolean>` option to `gam print users` to allow display of subsets of users based on their status.
```
gam print users [todrive <ToDriveAttribute>*]
        ([domain <DomainName>] [(query <QueryUser>)|(queries <QueryUserList>)] [deleted_only|only_deleted])
        [orderby <UserOrderByFieldName> [ascending|descending]]
        [groups] [license|licenses|licence|licences] [emailpart|emailparts|username] [schemas|custom all|<SchemaNameList>]
        [userview] [basic|full|allfields | <UserFieldName>* | fields <UserFieldNameList>]
        [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
        [issuspended <Boolean>]
```
Added `notsuspended|suspended` option to `gam info groups` to allow display of subsets of group members based on their status.
```
gam info group|groups <GroupEntity> [members] [managers] [owners] [nousers|notsuspended|suspended] [quick]
        [noaliases] [groups] <GroupFieldName>* [fields <GroupFieldNameList>] [formatjson]
```
Added `querytime.* <Time>` option to `gam print cros/crosactivity/mobile` to allow times,
usually relative, to be substituted into the `query <QueryCrOS>` and `queries <QueryCrOSList>` options.
The `querytime.* <Time>` value replaces the string `#querytime.*#` in any queries.
The characters following `quicktime` can be any combination of lowercase letters and numbers.
```
gam print cros [todrive <ToDriveAttribute>*]
        [(query <QueryCrOS>)|(queries <QueryCrOSList>)|(select <CrOSTypeEntity>)] [limittoou <OrgUnitItem>]
        (querytime.* <Time>)*
        [orderby <CrOSOrderByFieldName> [ascending|descending]] [nolists|recentusers|timeranges|devicefiles] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>] [sortheaders] [formatjson] [quotechar <Character>]
gam print crosactivity [todrive <ToDriveAttribute>*]
        [(query <QueryCrOS>)|(queries <QueryCrOSList>)|(select <CrOSTypeEntity>)] [limittoou <OrgUnitItem>]
        (querytime.* <Time>)*
        [orderby <CrOSOrderByFieldName> [ascending|descending]] [recentusers] [timeranges] [both] [devicefiles] [all] [listlimit <Number>] [start <Date>] [end <Date>]
        [delimiter <Character>] [formatjson] [quotechar <Character>]
```
For example, to print information about CrOS devices synced more than 30 days ago:
```
gam print cros query "sync:..#querytime1#" querytime1 -30d
```
For example, to print information about CrOS devices synced in the last 30 days:
```
gam print cros query "sync:#querytime1#.." querytime1 -30d
```
For example, to print information about CrOS devices synced between 45 days ago and 30 days ago:
```
gam print cros query "sync:#querytime1#..#querytime2#" querytime1 -45d querytime2 -30d
```
Added `filtertime.* <Time>` option to `gam report` to allow times, usually relative, to be substituted into the `filter <String>` option.
The `filtertime.*` value replaces the string `#filtertime.*#` in the `filter <String>`.
The characters following `filtertime` can be any combination of lowercase letters and numbers.
```
gam report users|user [todrive <ToDriveAttribute>*] [date <Date>] [nodatechange | (fulldatarequired all|<ReportsAppList>)]
        [(user all|<UserItem>)|(select <UserTypeEntity>)] [filtertime.* <Time>] [filter|filters <String>] [fields|parameters <String>]
        [maxactivities <Number>] [maxresults <Number>]
gam report admin|calendar|calendars|drive|docs|doc|gplus|groups|group|logins|login|mobile|rules|tokens|token [todrive <ToDriveAttribute>*] [maxresults <Number>] [maxactivities <Number>]
        [([start <Time>] [end <Time>])|yesterday] [(user all|<UserItem>)|(select <UserTypeEntity>)]
        [event <String>] [filtertime.* <Time>] [filter|filters <String>] [ip <String>] [countsonly] [summary]
```
For example, this command reports on the users that haven't logged in in the last 5 years.
```
gam report users parameters accounts:last_login_time filters "accounts:last_login_time<#filtertime#" filtertime -5y
```
For example, this command reports on the users that haven't logged in in the last 30 to 60 days.
```
gam report users parameters accounts:last_login_time filters "accounts:last_login_time<#filtertime1# accounts:last_login_time>#filtertime2#" filtertime1 -30d filtertime2 -60d
```
For example, this command reports on the users that haven't ever logged in.
```
gam report users parameters accounts:last_login_time filters "accounts:last_login_time==#filtertime#" filtertime never
```
### 4.60.29

Fixed bug in `gam print filelist` where `showownedby` defaulted to `any` rather than `me` when the `select` option was used.

### 4.60.28

Improve error message in `gam course delete teacher`.

Fix errors in `gam create/update course` when `copyfrom` and `workstates` were combined.

### 4.60.27

Code/documentation cleanup for `gam print cros/crosactivity`. Make explicit that when then these forms of the commands are used:
```
    gam <CrOSTypeEntity> print cros [todrive <ToDriveAttribute>*]
    gam <CrOSTypeEntity> print crosactivity [todrive <ToDriveAttribute>*]
```
these options are not allowed:
```
    [(query <QueryCrOS>)|(queries <QueryCrOSList>)|(select <CrOSTypeEntity>)] [limittoou <OrgUnitItem>]
```
Added `show_gettings_got_nl` variable to `gam.cfg` to standardize the output of the "Got nnn ..." messages when getting lists of items.
Previously, some "Got nnn ..." messages were written on separate lines and other "Got nnn ..." messages overwrote the previous message on the same line.
* `gam.cfg/show_gettings_got_nl = true` - "Got nnn ..." messages are written on separate lines
* `gam.cfg/show_gettings_got_bl = false` - "Got nnn ..." messages overwrite the previous message on the same line
The default value is false.

### 4.60.26

Code/documentation cleanup for `gam print users`. Make explicit that when then this form of the command is used:

```gam <UserTypeEntity> print users```

these options are not allowed:

```
([domain <DomainName>] [(query <QueryUser>)|(queries <QueryUserList>)] [deleted_only|only_deleted])|[select <UserTypeEntity>]
```
### 4.60.25

Fixed bug where user contacts and sites were not using correct SSL cacerts.pem.

### 4.60.24

Fixed bug in `gam move drivefile` that threw exception.

### 4.60.23

Support `gam.cfg/no_verify_ssl = true` for user contacts and sites to avoid this error:
`Temporary error: 3 - Connection error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:661)`

Handle socket.error messages in non-ASCII character sets.

### 4.60.22

In gam move drivefile, handle error when the owner of the file being moved is not a member of the destination Team Drive.

### 4.60.21

In `gam move drivefile`, when moving directly from root (My Drive) to another location, do not attempt to delete root after the move.

In `gam move drivefile`, do not attempt to move files in the trash to a Team Drive.

### 4.60.20

Enhanced `Tag Replace` processing to handle instances of the form `{RT}...{Tag1}...{Tag2}...{/RT}` (multiple tags).
The instance will be eliminated if there are no replacement values for all `TagN` or if the replacement values are all empty strings.
Previously, only the form `{RT}...{Tag1}...{/RT}` (one tag) was supported.

Added new form `{RTL}...{RT}...{Tag1}...{/RT}{RT}...{Tag2}...{/RT}{/RTL}` to allow elimination of entire lines when no replacement values are supplied.
With this template: `{RTL}Phone:{RT} Office: {officephone}{/RT}{RT} Mobile: {mobilephone}{/RT}{/RTL}`
* replace officephone '' replace mobilephone '' - Entire line is eliminated
* replace officephone '123' replace mobilephone '' - Produces "Phone: Office: 123"
* replace officephone '' replace mobilephone '456' - Produces "Phone: Mobile: 456"
* replace officephone '123' replace mobilephone '456' - Produces "Phone: Office: 123 Mobile: 456"

### 4.60.19

Attempt to handle "ERROR: 503: transientError - Transient failure.".

The `purge events` and `empty calendartrash` commands introduced in 4.60.10 can't handle recurring events; they will be ignored by these commands.

### 4.60.18

Added additional formatting options for signatures and vacation reply messages.
* `compact` - Escape carriage returns as \r and newlines as \n in original HTML; this format produces output that can be used as input to Gam
* `format` - Strip HTML keywords leaving basic printable information
* `html` - Show original HTML; this is the default option; the output is human readable but cannot be used an input to Gam
The previous default was `compact`, I changed it to `html` to match standard Gam.
```
# gam <UserTypeEntity> info sendas <EmailAddressEntity> [compact|format|html]
# gam <UserTypeEntity> show sendas [compact|format|html]
# gam <UserTypeEntity> show signature|sig [compact|format|html] [primary]
# gam <UserTypeEntity> show vacation [compact|format|html] [enabledonly]
```
Previously, `gam print/show vacation` would not show details for a user's vacation settings if the responder was off; the details
are now displayed in all cases. Use the `enabledonly` option to display vacation settings for only those users with the responder on.

### 4.60.17

Added `sendnotifications <Boolean>` option to all commands that create or update calendar ACL; the default value is true.
Wnen true, notifications are sent to the members referenced in the `<CalendarACLScopeEntity>`. When false, the notifications are suppressed.
```
gam calendar|calendars <CalendarEntity> create|add acls|calendaracls <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam calendar|calendars <CalendarEntity> update acls|calendaracls <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam calendar|calendars <CalendarEntity> create|add <CalendarACLRole> ([user] <EmailAddress>)|(group <EmailAddress>)|(domain [<DomainName>])|default [sendnotifications <Boolean>]
gam calendar|calendars <CalendarEntity> update <CalendarACLRole> ([user] <EmailAddress>)|(group <EmailAddress>)|(domain [<DomainName>])|default [sendnotifications <Boolean>]
gam resource <ResourceID> create|add acls|calendaracls <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam resource <ResourceID> update acls|calendaracls <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam resources <ResourceEntity> create|add acls|calendaracls <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam resources <ResourceEntity> update acls|calendaracls <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam <UserTypeEntity> create|add calendaracls <CalendarManageEntity> <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
gam <UserTypeEntity> update calendaracls <CalendarManageEntity> <CalendarACLRole> <CalendarACLScopeEntity> [sendnotifications <Boolean>]
```
Extended `gam show labels` to display message/thread counts when the `showcounts` option is used with `display basename|fullname`.
Previously, `showcounts` was only effective when used with `display allfields`.

### 4.60.16

Updated `gam whatis <EmailItem> [noinfo]` to show the primary email address whenever `<EmailItem>` is an alias.
```
$ gam whatis testuser noinfo
User: testuser@domain.com
$ gam whatis testuseralias noinfo
User Alias: testuseralias@domain.com, User: testuser@domain.com
$ gam whatis testgroup noinfo
Group: testgroup@domain.com
$ gam whatis testgroupalias noinfo
Group Alias: testgroupalias@domain.com, Group: testgroup@domain.com
```
### 4.60.15

Added units of `years` to `<Date>`, `<DateTime>` and `<Time>`; a year is 365 days. Added `never` to `<Date>`, `<DateTime>` and `<Time>`.
* `<Date>` - `never` is 1970-01-01
* `<DateTime>` - `never` is 1970-01-00 00:00
* `<Time>` - `never` is 1970-01-01T00:00:00Z
```
<Date> ::=
        <Year>-<Month>-<Day> |
        (+|-)<Number>(d|w|y) |
        never|
        today
<DateTime> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute> |
        (+|-)<Number>(m|h|d|w|y) |
        never|
        now|today
<Time> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute>:<Second>[.<MilliSeconds>](Z|(+|-(<Hour>:<Minute>))) |
        (+|-)<Number>(m|h|d|w|y) |
        never|
        now|today
```
Added `filtertime <Time>` option to `gam report` to allow times, usually relative, to be substituted into the `filter <String>` option.
If both `filtertime` and `filter` are specified, the `filtertime` value replaces the string `#filtertime#` in the `filter <String>`.
```
gam report users|user [todrive <ToDriveAttribute>*] [date <Date>] [nodatechange | (fulldatarequired all|<ReportsAppList>)]
        [(user all|<UserItem>)|(select <UserTypeEntity>)] [filtertime <Time>] [filter|filters <String>] [fields|parameters <String>]
        [maxactivities <Number>] [maxresults <Number>]
gam report admin|calendar|calendars|drive|docs|doc|gplus|groups|group|logins|login|mobile|rules|tokens|token [todrive <ToDriveAttribute>*] [maxresults <Number>] [maxactivities <Number>]
        [([start <Time>] [end <Time>])|yesterday] [(user all|<UserItem>)|(select <UserTypeEntity>)]
        [event <String>] [filtertime <Time>] [filter|filters <String>] [ip <String>] [countsonly] [summary]
```
For example, this command reports on the users that haven't logged in in the last 5 years:
```
gam report users parameters accounts:last_login_time filters "accounts:last_login_time<#filtertime#" filtertime -5y
```
For example, this command reports on the users that haven't ever logged in.
```
gam report users parameters accounts:last_login_time filters "accounts:last_login_time==#filtertime#" filtertime never
```
### 4.60.14

Added option `matchsetting` to `gam print groups` to allow filtering of groups based on attribute values.
* `matchsetting <GroupAttribute>` - The group must have the specified attribute
* `matchsetting not <GroupAttribute>` - The group must not have the specified attribute

* You can specify multiple `matchsetting` options, all of them must match for the group to be displayed.
* You can specify multiple `matchsetting` options for the same `<GroupAttribute>`, it is a match if the group has any of the `<GroupAttribute>` values.
* You can specify multiple `matchsetting not` options for the same `<GroupAttribute>`, it is a match if the group has none of the `<GroupAttribute>` values.
```
gam print groups [todrive <ToDriveAttribute>*] ([domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[select <GroupEntity>]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>] [descriptionmatchpattern <RegularExpression>] (matchsetting <GroupAttribute>)*
        [maxresults <Number>] [allfields|([settings] <GroupFieldName>* [fields <GroupFieldNameList>])]
        [members|memberscount] [managers|managerscount] [owners|ownerscount] [countsonly]
        [convertcrnl] [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
```
### 4.60.13

Delegates are now handled by the Gmail API rather than a soon to be deprecated Email Settings API.
This simplifies the code but Google took something away in the change; delegate names are no longer
returned with the delegate email address. The `shownames` option has been added to cause Gam to retrieve the
delegate name; this involves an extra API call per delegate email address.

Added the `csv` option to `show delegates` for backwards compatibility with standard Gam; this displays the
same data as `print delegates` without the header row.
```
gam <UserTypeEntity> show delegates|delegate [shownames] [csv]
gam <UserTypeEntity> print delegates|delegate [todrive <ToDriveAttribute>*] [shownames]
```

Revoved the `<UserAttribute> admin <Boolean>` that allowed Gam to promote/demote users as super administrators.
* `create user admin False` - This will be silently ignored
* `create user admin True` - This will generate an error
* `update user admin False` - This will generate an error
* `update user admin True` - This will generate an error

### 4.60.12

For backwards compatibility with standard GAM, when updating a Gmail label with `merge`, the old label will be deleted
unless the `keepoldlabel` option is specified.
```
gam <UserTypeEntity> update label|labels [search <RegularExpression>] [replace <LabelReplacement>] [merge [keepoldlabel]]
```
### 4.60.11

Fixed error in `gam update labels` where labels with spaces in their name or nested labels were not properly formatted for the API.
This resulted in Gam believing that no messages had the existing label, thus, when the existing label was deleted, the messages
wound up in All Mail.

Previously, when a label was merged with another label, the old label was deleted; this may not always be desired or even correct.
If you want the old label to be deleted, use the `deleteoldlabel` option.
```
gam <UserTypeEntity> update label|labels [search <RegularExpression>] [replace <LabelReplacement>] [merge [deleteoldlabel]]
```
### 4.60.10

When events are deleted from a calendar, they are moved to the calendar's trash and are only permanently deleted (purged) after 30 days.
A user signed in to Google Calendar can empty the calendar trash but there is no direct API support for this operation. Following a suggestion
here (https://stackoverflow.com/questions/41043053/how-to-empty-calendar-trash-via-google-services) commands have been added to permanently delete
calendar events. This is achieved by creating a temporary calendar, deleting the events, moving the deleted events to the temporary calendar
and then deleting the temporary calendar.
```
gam calendar|calendars <CalendarEntity> purge events <EventEntity> [doit] [notifyattendees]
gam <UserTypeEntity> purge events <CalendarManageEntity> <EventEntity> [doit] [notifyattendees]
```
Commands have been added to empty the calendar trash. This is achieved by creating a temporary calendar,
moving the deleted events to the temporary calendar and then deleting the temporary calendar.
```
gam calendar|calendars <CalendarEntity> empty calendartrash
gam <UserTypeEntity> empty calendartrash <CalendarEntity>
```
### 4.60.09

Fixed a bug in `gam print/show filelist` that would cause a trap when `gam.cfg/show_gettings = False`.

### 4.60.08

Corrected a bug in `gam download vaultexport` where the contents of a downloaded Zip file were extracted into the current
working directory rather than the default directory `gam.cfg/drive_dir` or the value specified by `targetfolder <FilePath>`.

### 4.60.07

Improve handling of files with multiple parents in `gam transfer drive`.

### 4.60.06

Worked around constraint that Google API batch requests can't take UTF characters in request_ids; this caused traps when adding Users/ChromeOS devices to OUs.

### 4.60.05

Fixed a backward compatibility bug where `id|eventid <EventId>` was not recognized as an `<EventEntity>`.
```
<EventEntity> ::=
        (id|eventid <EventId>)|(event|events <EventIdList> | <FileSelector> | <CSVFileSelector> | <CSVkmdSelector> | <CSVSubkeySelector> | <CSVDataSelector>)|
        (<EventSelectProperties>+ <EventMatchProperties>*)
```
Fixed a bug where gam get drivefile could not download from a Team Drive.

### 4.60.04

Handle `invalid_grant: Invalid JWT: No valid verifier found for issuer.` as a non-fatal error for service account access.

### 4.60.03

Fixed an issue in `gam transfer drive` where a role was not properly transferred from one non-owner to another non-owner.

Confirguration:
* Harry owns a file Test
* Tom has read access to Test
* Dick has no access to Test

Command:
* gam user tom transfer drive dick

Result:
* Dick did not get read access to Test

### 4.60.02

Fixed bug where `notsuspended` option was not properly processed in `gam add/sync member`, this led to an incorrect error message.

### 4.60.01

Changed `gam create vaultexport` to not show the newly created item details by default; this is what `gam create vaulthold/vaultmatter` do.
You can display the details of `gam create vaultexport/vaultexport/vaultmatter` and `update vaulthold` with the `showdetails` option.
```
gam create vaultexport|export matter <MatterItem> [name <String>] corpus drive|mail|groups|hangouts_chat
        (accounts <EmailAddressList>) | (orgunit|org|ou <OrgUnitPath>) | (teamdrives <TeamDriveIDList>) | (rooms <RoomList>) | everyone
        [scope <all_data|held_data|unprocessed_data>]
        [terms <String>] [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>] [timezone <TimeZone>]
        [excludedrafts <Boolean>] [format mbox|pst]
        [includerooms <Boolean>]
        [includeteamdrives <Boolean>] [driveversiondate <Date>|<Time>]
        [includeaccessinfo <Boolean>]
        [showdetails]
```
Added the `terms <String>`, `includerooms <Boolean>` and `includeteamdrives <Boolean>` options to `gam create/update vaulthold` to simplify building queries.
```
gam create vaulthold|hold matter <MatterItem> [name <String>] corpus drive|mail|groups|hangouts_chat
        [(accounts|groups|users <EmailItemList>) | (orgunit|org|ou <OrgUnit>)]
        [query <QueryVaultCorpus>]
        [terms <String>] [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>]
        [includerooms <Boolean>]
        [includeteamdrives <Boolean>]
        [showdetails]
gam update vaulthold|hold <HoldItem> matter <MatterItem>
        [([addaccounts|addgroups|addusers <EmailItemList>] [removeaccounts|removegroups|removeusers <EmailItemList>]) | (orgunit|org|ou <OrgUnit>)]
        [query <QueryVaultCorpus>]
        [terms <String>] [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>]
        [includerooms <Boolean>]
        [includeteamdrives <Boolean>]
        [showdetails]
```
Added the `sendemails <Boolean>` and `ccme <Boolean>` options to `gam create vaultmatter`.
```
gam create|add vaultmatter|matter [name <String>] [description <string>]
        [collaborator|collaborators <EmailItemList>] [sendemails <Boolean>] [ccme <Boolean>]
        [showdetails]
```
[Vault](Vault)

### 4.60.00

Based on the initial work of Jay Lee, the following Vault export commands have been added.

To use these commands you must perform the following commands:
```
gam update project
gam oauth create
```
```
gam create vaultexport|export matter <MatterItem>] [name <String>] corpus <drive|mail|groups|hangouts_chat>
        (accounts <EmailAddressList>) | (orgunit|org|ou <OrgUnitPath>) | (teamdrives <TeamDriveIDList>) | (rooms <RoomList>) | everyone
        [scope <all_data|held_data|unprocessed_data>]
        [terms <String>] [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>] [timezone <TimeZone>]
        [includerooms <Boolean>]
        [excludedrafts <Boolean>] [format mbox|pst]
        [driveversiondate <Date>|<Time>] [includeteamdrives <Boolean>] [includeaccessinfo <Boolean>]
        [nodetails]
gam delete vaultexport|export <ExportItem> matter <MatterItem>
gam delete vaultexport|export <MatterItem> <ExportItem>
gam download vaultexport|export <ExportItem> matter <MatterItem> [noverify] [noextract] [targetfolder <FilePath>]
gam download vaultexport|export <MatterItem> <ExportItem> [noverify] [noextract] [targetfolder <FilePath>]
gam info vaultexport|export <ExportItem> matter <MatterItem>
gam info vaultexport|export <MatterItem> <ExportItem>
gam show vaultexports|exports [matter|matters <MatterItemList>] [shownames]
gam print vaultexports|exports [todrive <ToDriveAttribute>*] [matter|matters <MatterItemList>] [shownames]
```
[Vault](Vault)

### 4.57.27

Added `option filenamematchpattern <RegularExpression>` to `gam print/show filecounts, gam print filelist and gam show filetree`
to give more powerful selection of file names than `query <QueryDriveFile>`. In particular, this is useful when
the `select <DriveFileEntityListTree>` option is used and `query <QueryDriveFile>` is not applicable.
For example, to list all files whose name ends in ".exe" that are in the folder named "Folder Name" and its sub-folders:
```
     gam user user@domain.com print filelist select drivefilename "Folder Name" filenamematchpattern ".*\.exe"
```
If you only want files whose name ends in ".exe" that are directly in the folder named "Folder Name":
```
     gam user user@domain.com print filelist select drivefilename "Folder Name" depth 0 filenamematchpattern ".*\.exe"
```

### 4.57.26

Handle situation where Google API is returning users without an Organizational Unit.

### 4.57.25

Update scopes to reflect Google's deprecation of https://www.googleapis.com/auth/plus.login.

### 4.57.24

Added `option skipfield <FieldName> <RegularExpression>` to options that specify CSV files: `csv, csvfile, csvkmd, croscsvfile and loop`.
When processing the CSV file, if `<FieldName>` is present and matches `<RegularExpression>`, the row will be skipped. You can specify
multiple skipfields, if any of them match the row will be skipped. You can specify both `matchfield <FieldName> <RegularExpression>`
and `skipfield <FieldName> <RegularExpression>` options on the same command line; the row will be skipped if any of the `matchfields`
don't match or if any of the `skipfields` do match.

The `transfer drive` command cannot process files/folders owned by a user outside of your domain, an error message is displayed for
each file/folder for which this is the case.

### 4.57.23

Fixed bugs in `gam transfer drive` that caused traps.

### 4.57.22

Changed `countonly` option of `gam print users` to print a CSV file with headers `domain,count` that gives the number of users
in each domain from the account, `<UserTypeEntity>` or any queries.
```
gam [<UserTypeEntity>] print users [todrive <ToDriveAttribute>*]
        ([domain <DomainName>] [(query <QueryUser>)|(queries <QueryUserList>)] [deleted_only|only_deleted])|[select <UserTypeEntity>]
        [formatjson] [quotechar <Character>] [countonly]
```
### 4.57.21

Added `backgroundcolor <LabelColorHex>` and `textcolor <LabelColorHex>` options to `gam create label/update labelsettings`.
```
<LabelColorHex> ::=
        #000000|#076239|#0b804b|#149e60|#16a766|#1a764d|#1c4587|#285bac|
        #2a9c68|#3c78d8|#3dc789|#41236d|#434343|#43d692|#44b984|#4a86e8|
        #653e9b|#666666|#68dfa9|#6d9eeb|#822111|#83334c|#89d3b2|#8e63ce|
        #999999|#a0eac9|#a46a21|#a479e2|#a4c2f4|#aa8831|#ac2b16|#b65775|
        #b694e8|#b9e4d0|#c6f3de|#c9daf8|#cc3a21|#cccccc|#cf8933|#d0bcf1|
        #d5ae49|#e07798|#e4d7f5|#e66550|#eaa041|#efa093|#efefef|#f2c960|
        #f3f3f3|#f691b3|#f6c5be|#f7a7c0|#fad165|#fb4c2f|#fbc8d9|#fcda83|
        #fcdee8|#fce8b3|#fef1d1|#ffad47|#ffbc6b|#ffd6a2|#ffe6c7|#ffffff
gam <UserTypeEntity> [create|add] label|labels <String> [messagelistvisibility hide|show] [labellistvisibility hide|show|showifunread] [buildpath [<Boolean>]]
        [backgroundcolor <LabelColorHex>] [textcolor <LabelColorHex>]
gam <UserTypeEntity> update labelsettings <LabelName> [name <String>] [messagelistvisibility hide|show] [labellistvisibility hide|show|showifunread]
        [backgroundcolor <LabelColorHex>] [textcolor <LabelColorHex>]
```
Added `countonly` option to `gam print users` to allow getting a count of the number of users that match selected criteria.
```
gam print users countonly [domain <DomainName>] [(query <QueryUser>)|(queries <QueryUserList>)] [deleted_only|only_deleted]
```
### 4.57.20

Added commands to show the owner of a file when only the file ID or name is known. The command uses the Reports API audit activity
and may not find the owner if the file has not been accessed in 180 days.
```
gam show ownership <DriveFileID>|(drivefilename <DriveFileName>) [formatjson]
gam print ownership <DriveFileID>|(drivefilename <DriveFileName>) [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
```
[Find File Owner](Find-File-Owner)

### 4.57.19

Fixed a bug in `gam create/update course` where `copyfrom` was specified and only one of `announcementstates` and `workstates` was specified; a trap was thrown.

Fixed a bug where setting file descriptions with newlines (\n) or carriage returns (\r) improperly set them to the two character sequence '\ n' or '\ r'.

### 4.57.18

Fixed a bug where file descriptions containing carriage returns (\r) but not newlines (\n) were not properly displayed.

Added `html [<Boolean>]` option to `gam sendemail` and `gam create/update user` to allow specifying whether the email message is plain text or HTML.

Fixed a bug in `gam sendemail` and `gam create/update user` where the `message file <FileName> charset <CharSet>` option didn't properly handle `<CharSet>` leading to a trap.

### 4.57.17

Fixed bug whan handling error in `gam create course`.

### 4.57.16

Added `copyfrom <GroupItem>` to `gam create/update group` to allow copying of group attributes from one group to another.
The following attributes are not copied: name, description, email, admincreated, aliases, noneditablealiases.
Any `<GroupAttribute>` specified will override the copied attributes.
```
gam create|add group <EmailAddress> [copyfrom <GroupItem>] <GroupAttribute>*
gam update group|groups <GroupEntity> [admincreated <Boolean>] [email <EmailAddress>] [copyfrom <GroupItem>] <GroupAttribute>*
```
Added `copyfrom <CourseID> [announcementstates <CourseAnnouncementStateList>] [workstates <CourseWorkStateList>] [members none|all|students|teachers]`
to `gam create/update course` to allow copying of course announcements, work and members from one course to another.

In order for GAM to be able to copy course announcements and work, it must have a special oauth2.txt file for the the course owner.
The `gam create/update course` commands will create the special oauth2.txt when executed by starting a browser to get authentication.
If this is not convenient, you can manually build the files before creating/updating the course.
These files will be created in the directory specified by config_dir in gam.cfg; they will be named classroom-<OwnerID>-oauth2.txt.
```
gam <UserTypeEntity> create classroomoauth2
gam <UserTypeEntity> delete classroomoauth2
gam <UserTypeEntity> info classroomoauth2

gam create|add course [id|alias <CourseAlias>] <CourseAttribute>*
        [copyfrom <CourseID> [announcementstates <CourseAnnouncementStateList>] [workstates <CourseWorkStateList>] [members none|all|students|teachers]]
gam update course <CourseID> <CourseAttribute>+
        [copyfrom <CourseID> [announcementstates <CourseAnnouncementStateList>] [workstates <CourseWorkStateList>] [members none|all|students|teachers]]
gam update courses <CourseEntity> <CourseAttribute>+
        [copyfrom <CourseID> [announcementstates <CourseAnnouncementStateList>] [workstates <CourseWorkStateList>] [members none|all|students|teachers]]
```
### 4.57.15

In `gam get drivefile` you can now include the strings `#email#`, `#user#` and `#username#` in `targetfolder <FilePath>` and `targetname <FileName>`
which will be replaced by the the user's full emailaddress or just the name portion.

### 4.57.14

Improved error message given when a duplicate teacher/student is added to a class.

The options `name <String>` and `teacher <UserItem>` are now required when creating a class.
Previously, `name` defaulted to "Unknown Course" and `teacher` defaulted to the admin user named in oauth2.txt.

Classes can only be deleted when they are in the ARCHIVED state; previously, to delete a class, you had to issue two gam commands:
```
gam update course <CourseID> state archived
gam delete course <CourseID>
```
Now you can optionally specify that the class should be archived as an option when deleting the class.
```
gam delete course <CourseID> [archived]
```
### 4.57.13

Fixed bug in `gam print filepaths` where extraneous data was output before header row.

### 4.57.12

Handle domainCannotUseApis error in all commands that get group members.

### 4.57.11

Fixed bug in `gam create vaultmatter collaborators <EmailItemList>` that caused a trap.

### 4.57.10

Fixed error in `gam print events formatjson` where extraneous columns were included.

### 4.57.09

Added `json [charset <Charset>] <JSONData>` option to `<ContactAttribute>`; this will allow creating/updating complex contacts.
If `charset <Charset>` is not specified, the value of `charset` from `gam.cfg` is assumed.

For example, to copy contacts from one user to another you could do the following:
```
gam redirect csv ./User1ContactGroups.csv user user1@domain.com print contactgroups full formatjson quotechar "'"
gam csv ./User1ContactGroups.csv gam user user2@domain.com create contactgroup json ~JSON
gam redirect csv ./User1Contacts.csv user user1@domain.com print contacts full formatjson quotechar "'"
gam csv ./User1Contacts.csv gam user user2@domain.com create contact json ~JSON
```
### 4.57.08

Added `showprogress` option to `gam get drivefile` which will show file download progress as a percentage.

### 4.57.07

Updated `gam info/show drivefileacl` to show deleted field.

### 4.57.06

Update cachetools, googleapiclient, httplib2, pyasn1, pyasn1_modules libraries.

### 4.57.05

If you copy a folder into its existing parent folder without specifying `newfilename <DriveFileName>` and `duplicatefolders merge` is set (the default),
the copied folder will be named `Copy of <ExistingName>`.

For example, `gam user user@domain.com copy drivefile drivefilename TestFolder` will copy 'TestFolder' to 'Copy of TestFolder'.

### 4.57.04

Corrected the error message "Add Failed: Invalid Role" to "Add Failed: Invalid Member address" when an invalid email address was used in `gam update group add`.

### 4.57.03

Added support for Collaborative Inbox Groups.
* Feature documentation: https://support.google.com/a/answer/167430
* API documentation: https://developers.google.com/admin-sdk/groups-settings/v1/reference/groups
* GAM documentation: [Groups](Groups)

### 4.57.02

Extend drive filename escaping to all options:
```
drivefilename, anyownerdrivefilename, teamdrivefilename,
parentname, anyownerparentname, teamdriveparentname,
addparentname, addanyownerparentname, removeparentname, removeanyownerparentname, 
tdparent
```
### 4.57.01

Drive filenames that contain a single quote (') or a backslash (\) have to be escaped before being passed to the Drive REST API;
otherwise, Google gives an invalid query error.` GAM now performs this escaping, you do not have to escape them on the command line.
```
drivefilename "Foo'Bar"
drivefilename "Foo\Bar"
```
Drive filenames that contain a double quote (") or open single quote (`), do not have to be escaped before being passed to the Drive REST API;
however, you may have to escape them on the command line for Gam to receive the correct value.
```
drivefilename "Foo\"Bar" - Linux, Mac OS
drivefilename "Foo\`Bar" - Linux, Mac OS
drivefilename "Foo\"Bar' - Command Prompt
drivefilename "Foo`Bar" - Command Prompt
drivefilename 'Foo`"Bar' - PowerShell
drivefilename 'Foo`Bar' - PowerShell
```
### 4.57.00

Rewrote `gam copy/move drivefile` to provide more options and more useful (in my opinion) default options.

In prior versions of Gam, if you copied a source file/folder to a target folder that contained a file/folder of the same name as the source,
a new copy with the same name was created. Now, a source file is copied only it it is newer than the target file of the same name
in the target folder. Now, a source folder and its contents are merged with the target folder of the same name. There are options that
allow you to get the prior behavior.

Read the dcomentation here [Users - Drive - Copy/Move](Users-Drive-Copy-Move) and test before using in production.

### 4.56.18

Modified code to mitigate a Google API bug that causes `gam update group sync member` to erroneously delete owners and managers.
There is small performance cost but as Google has introduced the bug twice, it's probably worth it.

### 4.56.17

Allow `customreplyto ""` in `gam create/update group` to allow for an empty custom reply-to email address.

Added `cros_sn/crosfile_sn/croscsvfile_sn` to `<CrOSEntity>` and `<CrOSTypeEntity>` to allow specifying ChromeOS devices by serial number.
This requires an additional API call per serial number to convert it to the deviceId that is required by the API.

For example:
```
    gam cros_sn 01234,56789 update ou "/PathToOu"
    gam info cros cros_sn 01234,56789
```
```
<CrOSEntity> ::=
        <CrOSIDList> | (cros_sn <SerialNumberList>) |
        (query:<QueryCrOS>)|(query:orgunitpath:<OrgUnitPath>)|(query <QueryCrOS>) |
        <FileSelector> | <CSVkmdSelector>
<CrOSTypeEntity> ::=
        (all cros)|
        (cros <CrOSList>)|
        (cros_sn <SerialNumberList>)|
        (cros_ou|cros_org <OrgUnitItem>)|
        (cros_ou_and_children|cros_org_and_children <OrgUnitItem>)|
        (cros_ous|cros_orgs <OrgUnitList>)|
        (cros_ous_and_children|cros_orgs_and_children <OrgUnitList>)|
        (crosfile|crosfile_sn <FileName> [charset <Charset>] [delimiter <Character>])|
        (croscsvfile|croscsvfile_sn <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>])|
        (crosquery <QueryCrOS>)|
        (crosqueries <QueryCrOSList>)|
        (datafile cros|cros_sn|cros_ous|cros_ous_and_children
                <FileName> [charset <Charset>] [delimiter <Character>])|
        (csvkmd cros|cros_sn|cros_ous|cros_ous_and_children
                <FileName> [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>]
                keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                (matchfield <FieldName> <RegularExpression>)*
                [datafield <FieldName>(:<FieldName)* [delimiter <Character>]])|
        (croscsvdata <FieldName>(:<FieldName>*))
```
### 4.56.16

Added `today` and `now` options to date and time specifications.
```
<Date> ::=
        <Year>-<Month>-<Day> |
        (+|-)<Number>(d|w) |
        today
<DateTime> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute> |
        (+|-)<Number>(m|h|d|w) |
        now|today
<Time> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute>:<Second>[.<MilliSeconds>](Z|(+|-(<Hour>:<Minute>))) |
        (+|-)<Number>(m|h|d|w) |
        now|today
```
For `<DateTime>` and `<Time>`, `now` specifies the current hour, minute and second; `today` specifies zero for hour, minute and second.

Added elements to `<UserTypeEntity>` to allow specification of suspended members of groups and organization units:
* `group_susp, groups_susp, group_users_susp, ou_susp, ou_and_children_susp, ous_susp, ous_and_children_susp`
```
<UserTypeEntity> ::=
        (all users)|
        (user <UserItem>)|
        (users <UserList>)|
        (group|group_ns|group_susp <GroupItem>)|
        (groups|groups_ns|groups_susp <GroupList>)|
        (group_users|group_users_ns|group_users_susp <GroupList> [members] [managers] [owners] [primarydomain] [domains <DomainNameList>] [recursive] end)|
        (ou|ou_ns|ou_susp <OrgUnitItem>)|
        (ou_and_children|ou_and_children_ns|ou_and_children_susp <OrgUnitItem>)|
        (ous|ous_ns|ous_susp <OrgUnitList>)|
        (ous_and_children|ous_and_children_ns|ous_and_children_susp <OrgUnitList>)|
        (courseparticipants <CourseIDList>)|
        (students <CourseIDList>)|
        (teachers <CourseIDList>)|
        (license|licenses|licence|licences <SKUIDList>)|
        (file <FileName> [charset <Charset>] [delimiter <Character>])|
        (csvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>])|
        (query <QueryUser>)|
        (queries <QueryUserList>)|
        (datafile users|groups|groups_ns|groups_susp|ous|ous_ns|ous_susp|ous_and_children|ous_and_children_ns|ous_and_children_susp|courseparticipants|students|teachers
                <FileName> [charset <Charset>] [delimiter <Character>])|
        (csvkmd users|groups|groups_ns_|groups_susp|ous|ous_ns|ous_susp|ous_and_children|ous_and_children_ns|ous_and_children_susp|courseparticipants|students|teachers
                <FileName> [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>]
                keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                (matchfield <FieldName> <RegularExpression>)*
                [datafield <FieldName>(:<FieldName)* [delimiter <Character>]])|
        (csvdata <FieldName>(:<FieldName>*))
```
Updated `gam update group create/sync` to allow specification of suspended users.
```
gam update group|groups <GroupEntity> create|add [owner|manager|member] [usersonly|groupsonly] [notsuspended|suspended] <UserTypeEntity>
gam update group|groups <GroupEntity> sync [owner|manager|member] [usersonly|groupsonly] [addonly|removeonly] [notsuspended|suspended] <UserTypeEntity>
```
Updated `gam update group clear` to allow specification of non-suspended users.
```
gam update group|groups <GroupEntity> clear [member] [manager] [owner] [notsuspended|suspended]
```
Updated `gam info org` to allow specification of suspended users.
```
gam info org|ou <OrgUnitItem> [nousers|notsuspended|suspended] [children|child]
gam info orgs|ous <OrgUnitEntity> [nousers|notsuspended|suspended] [children|child]
```
### 4.56.15

Added `formatjson` option to `gam info/show/print drivefileacls`; added `quotechar <Character>` option to gam print drivefileacls.
```
gam info drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail> [showtitles] [formatjson]
gam show drivefileacl <TeamDriveEntityAdmin> [oneitemperrow] [showtitles] [formatjson]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
gam print drivefileacls <TeamDriveEntityAdmin> [todrive <ToDriveAttribute>*] [oneitemperrow] [showtitles] [formatjson] [quotechar <Character>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
gam <UserTypeEntity> info drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail> [showtitles] [formatjson] adminaccess
gam <UserTypeEntity> show drivefileacl <TeamDriveEntityAdmin> [oneitemperrow] [showtitles] [formatjson]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])* adminaccess
gam <UserTypeEntity> print drivefileacls <TeamDriveEntityAdmin> [todrive <ToDriveAttribute>*] [oneitemperrow] [showtitles] [formatjson] [quotechar <Character>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])* adminaccess
gam <UserTypeEntity> info drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail> [showtitles] [formatjson]
gam <UserTypeEntity> show drivefileacl <DriveFileEntity> [oneitemperrow] [showtitles] [formatjson]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
gam <UserTypeEntity> print drivefileacls <DriveFileEntity> [todrive <ToDriveAttribute>*] [oneitemperrow] [showtitles] [formatjson] [quotechar <Character>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
```
### 4.56.14

Added commands to display information aboout a specific drive file ACL.
```
gam info drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail> [showtitles]
gam <UserTypeEntity> info drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail> [showtitles] adminaccess
gam <UserTypeEntity> info drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail> [showtitles]
```
### 4.56.13

Added `descriptionmatchpattern <RegularExpression>` to the following commands to allow filtering on the group description;
Gam applies this filter after downloading the groups from the API.
```
gam print groups [todrive <ToDriveAttribute>*] ([domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[select <GroupEntity>]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>] [descriptionmatchpattern <RegularExpression>]
        [maxresults <Number>] [allfields|([settings] <GroupFieldName>* [fields <GroupFieldNameList>])]
        [members|memberscount] [managers|managerscount] [owners|ownerscount] [countsonly]
        [convertcrnl] [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
gam print group-members [todrive <ToDriveAttribute>*]
        [domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>] [descriptionmatchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [membernames] <MembersFieldName>* [fields <MembersFieldNameList>]
        [userfields <UserFieldNameList>] [recursive [noduplicates]] [nogroupemail]
gam show group-members
        ([domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>] [descriptionmatchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [depth <Number>]
```
Modified `gam update customer` to use the patch API so that single fields of the customer address can be updated;
previously, all fields had to be specified in order to update a single field.

### 4.56.12

Added `query <QueryGroup>` to `gam print groups` and `gam print/show groupmembers` to take advantage of API group filtering.

* See: https://developers.google.com/admin-sdk/directory/v1/guides/search-groups

The `emailmatchpattern <RegularExpression>` and `namematchpattern <RegularExpression>` already did filtering but this was after downloading
all groups; `query <QueryGroup>` does the filtering at Google but is limited to exact and prefix-only filtering.

The arguments `member <UserItem>` and `query <QueryGroup>` are mutually exclusive.

```
gam print groups [todrive <ToDriveAttribute>*] ([domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[select <GroupEntity>]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [maxresults <Number>] [allfields|([settings] <GroupFieldName>* [fields <GroupFieldNameList>])]
        [members|memberscount] [managers|managerscount] [owners|ownerscount] [countsonly]
        [convertcrnl] [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
gam print group-members [todrive <ToDriveAttribute>*]
        [domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [membernames] <MembersFieldName>* [fields <MembersFieldNameList>]
        [userfields <UserFieldNameList>] [recursive [noduplicates]] [nogroupemail]
gam show group-members
        ([domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [depth <Number>]
```
### 4.56.11

Allow empty `replyto <EmailAddress>` in `gam create/update sendas` and `gam signature`.

### 4.56.10

Added `updateprimaryemail <RegularExpression> <EmailReplacement>` option to `gam update user` to allow modifying the user's current primary email address.
For example, to change the domain of a set of users from the current domain to newdomain.com:
```
gam ou /Path/To/Ou update user updateprimaryemail "^(.+)@.*$" "\1@newdomain.com"
```
To change graduating students email addresses from flastname@domain.com to flastname_grad@domain.com:
```
gam ou /Path/To/Ou update user updateprimaryemail "^(.+)@(.+)$" "\1_grad@\2"
```
### 4.56.09

Added support for License SKU `G Suite Enterprise for Education`.

### 4.56.08

Fixed bug in `gam update calattendees`.

### 4.56.07

Added `delete <EmailAddress>` option to `gam update calattendees` to allow for attendee deletion.
```
gam <UserTypeEntity> update calattendees <CalendarManageEntity> <EventEntity> [anyorganizer]
        [csv <FileName>] (replace <EmailAddress> <EmailAddress>)* (delete <EmailAddress>)* [doit]
```
For details, see: [Users - Calendars - Events](Users-Calendars-Events)

Updated `gam update user` to be able to send a notification email when a user's password is changed.
For details, see: [Users](Users)

### 4.56.06

Fixed a parsing error in `gam print/show tokens` where an invalid argument was not caught.

Added `countsonly` option to `gam print/show messages/threads` that displays only the count of number of messages/threads, not any message content.
```
gam <UserTypeEntity> show messages|threads (((query <QueryGmail>) (matchlabel <LabelName>) [or|and])* [quick|notquick] [max_to_show|max_to_process <Number>] [includespamtrash])|(ids <MessageIDEntity>)
        [countsonly] [headers <SMTPHeaderList>] [showlabels] [showbody] [showsize] [showsnippet] [showattachments [attachmentnamepattern <RegularExpression>]]
gam <UserTypeEntity> print messages|threads (((query <QueryGmail>) (matchlabel <LabelName>) [or|and])* [quick|notquick] [max_to_print|max_to_process <Number>] [includespamtrash])|(ids <MessageIDEntity>)
        [countsonly] [headers <SMTPHeaderList>] [showlabels] [showbody] [showsize] [showsnippet] [convertcrnl] [delimiter <Character>] [todrive <ToDriveAttribute>*]
```
Added `formatjson` argument to `gam info/show calendars/calsettings/calendaracls/events/resources`.
```
gam <UserTypeEntity> info calendars <CalendarManageEntity> [formatjson]
gam <UserTypeEntity> show calendars <CalendarPrintShowEntity> [permissions] [formatjson]
gam <UserTypeEntity> show calsettings [formatjson]
gam calendar|calendars <CalendarEntity> info calendaracls <CalendarACLScopeEntity> [formatjson]
gam calendar|calendars <CalendarEntity> show calendaracls [formatjson]
gam calendar|calendars <CalendarEntity> showacl [formatjson]
gam resource <ResourceID> info calendaracls <CalendarACLScopeEntity> [formatjson]
gam resource <ResourceID> show calendaracls [formatjson]
gam resources <ResourceEntity> info calendaracls <CalendarACLScopeEntity> [formatjson]
gam resources <ResourceEntity> show calendaracls [formatjson]
gam <UserTypeEntity> info calendaracls <CalendarManageEntity> <CalendarACLScopeEntity> [formatjson]
gam <UserTypeEntity> show calendaracls <CalendarManageEntity> [formatjson]
gam calendar|calendars <CalendarEntity> info events <EventEntity> [maxinstances <Number>] [formatjson]
gam calendar|calendars <CalendarEntity> show events ([allevents] <EventSelectProperties>*) <EventDisplayProperties>* [formatjson]
gam <UserTypeEntity> info events <CalendarManageEntity> <EventEntity> [maxinstances <Number>] [formatjson]
gam <UserTypeEntity> show events <CalendarPrintShowEntity> ([allevents] <EventSelectProperties>*) <EventDisplayProperties>* [formatjson]
gam show resources [allfields|<ResourceFieldName>*|(fields <ResourceFieldNameList>)] [convertcrnl] [formatjson]
```
Added `formatjson` and `quotechar <Character>` arguments to `gam print calendars/calsettings/calendaracls/events/resources`.
```
gam <UserTypeEntity> print calendars <CalendarPrintShowEntity> [todrive <ToDriveAttribute>*] [permissions]
         [formatjson] [quotechar <Character>]
gam <UserTypeEntity> print calsettings [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
gam calendar|calendars <CalendarEntity> print calendaracls [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
gam resource <ResourceID> print calendaracls [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
gam resources <ResourceEntity> print calendaracls [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
gam <UserTypeEntity> print calendaracls <CalendarManageEntity> [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
gam calendar|calendars <CalendarEntity> print events [todrive <ToDriveAttribute>*] <EventSelectProperties>*) [todrive <ToDriveAttribute>*] <EventDisplayProperties>*
         [formatjson] [quotechar <Character>]
gam <UserTypeEntity> print events <CalendarPrintShowEntity> ([allevents] <EventSelectProperties>*) [todrive <ToDriveAttribute>*] <EventDisplayProperties>*
         [formatjson] [quotechar <Character>]
gam print resources [todrive <ToDriveAttribute>*] [allfields|<ResourceFieldName>*|(fields <ResourceFieldNameList>)] [convertcrnl]
        [formatjson] [quotechar <Character>]
```
### 4.56.05

Fixed a bug in `gam copy drivefile` that would cause a trap.

### 4.56.04

Fixed a bug in `gam print messages` that would cause a trap when the `showlabels` option was specified.

### 4.56.03

Added `fields <TeamDriveFieldNameList>` and `formatjson` arguments to `gam info teamdrive` and `gam show teamdriveinfo/teamdrives`.
```
gam info teamdrive <TeamDriveEntity> [fields <TeamDriveFieldNameList>] [formatjson]
gam show teamdriveinfo <TeamDriveEntity> [fields <TeamDriveFieldNameList>] [formatjson]
gam show teamdrives [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>]
        [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> info teamdrive <TeamDriveEntity> adminaccess [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> show teamdriveinfo <TeamDriveEntity> adminaccess [fields <TeamDriveFieldNameList>] [formatjson]
gam <UserTypeEntity> show teamdrives [adminaccess|asadmin [teamdriveadminquery|query <QueryTeamDrive>]] [matchname <RegularExpression>] (role <TeamDriveACLRole>)*
        [fields <TeamDriveFieldNameList>] [formatjson]
```
Added `fields <TeamDriveFieldNameList>` and `formatjson` and `quotechar <Character>` arguments to `gam print teamdrives`.
```
gam print teamdrives [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] [todrive <ToDriveAttribute>*]
        [fields <TeamDriveFieldNameList>] [formatjson] [quotechar <Character>]
gam <UserTypeEntity> print teamdrives [adminaccess|asadmin [teamdriveadminquery|query <QueryTeamDrive>]] [matchname <RegularExpression>] (role <TeamDriveACLRole>)* [todrive <ToDriveAttribute>*]
        [fields <TeamDriveFieldNameList>] [formatjson] [quotechar <Character>]
```
### 4.56.02

When `formatjson` argument is used with `gam info/show contacts/contactgroups/gal`, non JSON output is suppressed.

Handle `cannotChangeOrganizer - Cannot change the organizer of attendees copy of the event.` error in the following commands:
```
gam calendar|calendars <CalendarEntity> move events <EventEntity> to <CalendarItem> [notifyattendees]
gam <UserTypeEntity> move events <CalendarManageEntity> <EventEntity> to <CalendarItem> [notifyattendees]
```
### 4.56.01

Added `formatjson` argument to `gam info/show contacts/contactgroups/gal`.
```
gam info contacts <ContactEntity> [basic|full] [showgroups]
        [fields <ContactFieldNameList>] [formatjson]
gam show contacts [query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
        [basic|full] [showgroups] [showdeleted] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [fields <ContactFieldNameList>] [formatjson]
gam <UserTypeEntity> info contacts <ContactEntity> [basic|full] [showgroups]
        [fields <ContactFieldNameList>] [formatjson]
gam <UserTypeEntity> show contacts [query <QueryContact>] [contactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
        [basic|full] [showgroups] [showdeleted] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [fields <ContactFieldNameList>] [formatjson]
gam <UserTypeEntity> print contacts [todrive <ToDriveAttribute>*] [query <QueryContact>] [contactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
        [basic|full] [showgroups] [showdeleted] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [fields <ContactFieldNameList>] [formatjson] [quotechar <Character>]
gam <UserTypeEntity> info contactgroups <ContactGroupEntity> [formatjson]
gam <UserTypeEntity> show contactgroups [updated_min <Date>]
        [basic|full] [showdeleted] [orderby <ContactOrderByFieldName> [ascending|descending]]
gam info gal <ContactEntity> [basic|full]
        [fields <ContactFieldNameList>] [formatjson]
gam show gal [query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
        [basic|full] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [fields <ContactFieldNameList>] [formatjson]
```
Added `formatjson` and `quotechar <Character>` arguments to `gam print contacts/contactgroups/gal`.
```
gam print contacts [todrive <ToDriveAttribute>*] [query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
        [basic|full] [showgroups] [showdeleted] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [fields <ContactFieldNameList>] [formatjson] [quotechar <Character>]
gam <UserTypeEntity> print contactgroups [todrive <ToDriveAttribute>*] [updated_min <Date>]
        [basic|full] [showdeleted] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [formatjson] [quotechar <Character>]
gam print gal [todrive <ToDriveAttribute>*] [query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]
        [basic|full] [orderby <ContactOrderByFieldName> [ascending|descending]]
        [fields <ContactFieldNameList>] [formatjson] [quotechar <Character>]
```
### 4.56.00

Update httplib2 to 0.11.3.

### 4.55.59

Added `formatjson` argument to `gam info customer/instance/domain`.\
```
gam info customer [formatjson]
gam info instance [logo <FileName>] [formatjson]
gam info domain [<DomainName>] [formatjson]
```
Added `formatjson` argument to `gam info course/courses`.
```
gam info course <CourseID> [owneremail] [alias|aliases] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>] [formatjson]
gam info courses <CourseEntity> [owneremail] [alias|aliases] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>] [formatjson]
```
Added `formatjson` and `quotechar <Character>` arguments to `gam print domains/courses/course-participants/course-announcements/course-work/course-submissions`.
```
gam print domains [todrive <ToDriveAttribute>*] [formatjson] [quotechar <Character>]
gam print courses [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [owneremail] [owneremailmatchpattern <RegularExpression>] [alias|aliases][delimiter <Character>] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>] [formatjson] [quotechar <Character>]
gam print course-participants [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [show all|students|teachers] [formatjson] [quotechar <Character>]
gam print course-announcements [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        (announcementids <CourseAnnouncementIDEntity>)|((announcementstates <CourseAnnouncementStateList>)* (orderby <CourseAnnouncementOrderByFieldName> [ascending|descending])*)
        [creatoremail] [fields <CourseAnnouncementFieldNameList>] [formatjson] [quotechar <Character>]
gam print course-work [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        (workids <CourseWorkIDEntity>)|((workstates <CourseWorkStateList>)* (orderby <CourseWorkOrderByFieldName> [ascending|descending])*)
        [creatoremail] [fields <CourseWorkFieldNameList>] [formatjson] [quotechar <Character>]
gam print course-submissions [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        (workids <CourseWorkIDEntity>)|((workstates <CourseWorkStateList>)* (orderby <CourseWorkOrderByFieldName> [ascending|descending])*)
        (submissionids <CourseSubmissionIDEntity>)|((submissionstates <CourseSubmissionStateList>)*) [late|notlate]
        [fields <CourseSubmissionFieldNameList>] [formatjson] [quotechar <Character>] [showuserprofile]
```
### 4.55.58

Improved error handling for `gam update/delete/info mobile` when an invalid `<MobileID>` is given. The API returns an error indicating that Gam should retry the command
but this will usually never succeed. Gam now retries the command once rather than ten times and then generates an error.

Mobile devices can have a deviceId with an embedded newline (NL) character; these are now converted to "\n" in `gam print mobile` if `gam.cfg csv_output_convert_cr_nl = True`.

### 4.55.57

GAM has been updated to address the issues addressed in the article: "Discontinuing support for JSON-RPC and Global HTTP Batch Endpoints" at https://developers.googleblog.com/.

GAM has been updated to use the `patch` method with `gam update calendar` so that the values of parameters `selected` and `hidden` are preserved.

Thanks to Jan Almeroth for suggesting the following enhancement.
Added `[csv [todrive <ToDriveAttribute>*]]` to `gam create drivefile` so that the user, title and drive file ID
of the created files will be written to a CSV file.
```
gam <UserTypeEntity> create|add drivefile [drivefilename <DriveFileName>] <DriveFileAddAttribute>* [csv [todrive <ToDriveAttribute>*]]
```
Added the ability to transfer all of a user's assets: drive files, calendars and Google+ information, in a single command.
```
<DataTransferService> ::=
        calendar|
        googledrive|gdrive|drive|"drive and docs"|
        gplus|googleplus|google+
<DataTransferServiceList> ::= "<DataTransferService>(,<DataTransferService>)*"

gam create|add datatransfer|transfer <OldOwnerID> <DataTransferServiceList> <NewOwnerID>
        [private|shared|all] (<ParameterKey> <ParameterValue>)*
        [release_resources]
```
Added a command to display transfer requests in a formatted form.
```
gam show datatransfers|transfers [olduser|oldowner <UserItem>] [newuser|newowner <UserItem>] [status <String>] [delimiter <Character>]
```
### 4.55.56

In `gam info group/user`, aliases will be displayed as `alias: <EmailAddress>` to be consistent with other items.

### 4.55.55

Fixed a bug where `<FileName>(:<FieldName>)+` was not parsed correctly on Windows when `<FileName>` contained a drive specification; e.g.:
```
csvfile C:\Users\Admin\Downloads\Data.csv:primaryEmail
```
```
<CrOSTypeEntity> ::=
        croscsvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>]
<UserTypeEntity> ::=
        csvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>]
<FileSelector> ::=
        csvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>]
```
### 4.55.54

Code cleanup.

Added `onlyteamdrives` to `<CorporaAttribute>`; this is used in `gam print filelist/filecounts` to limit the operation to files/folders on Team Drives.
The `<CorporaAttribute>` `allteamdrives` actually means files owned by or shared to the user and Team Drive files.
```
<CorporaAttribute> ::= allteamdrives|domain|onlyteamdrives|user
```
The Drive REST API V3 does not return permissions for Team Drive files, only permissionsIds which are not typically useful.
`gam show fileinfo/print filelist` have been enhanced to get permissions for Team Drive files if permissions is explicitly
specified in `<DriveFieldName>*|(fields <DriveFieldNameList>)`. This requires an extra API call per Team Drive file so use sparingly.

### 4.55.53

Update to Google API CLient 1.6.5. This should resolve a problem with downloading large Google Docs.

### 4.55.52

Allow having an empty `buildingid` with `gam create/update resource`; this is only valid for resources with
`category category_unknown`.

### 4.55.51

Added `cacerts_pem` variable to `gam.cfg` to allow specification of an alternative SSL Root CA certificates file.
This will typically be used when your site uses SSL decryption and you need a vendor specific certificate.

See: [SSL Root CA Certificates](SSL-Root-CA-Certificates)
```
cacerts_pem
        SSL Root CA certificates file
        Default: Blank, internal cacerts.pem will be used
```
Fixed a bug where a duplicate extension was added to a file downloaded from Google Drive; this occurred when the file
had an uppercase extension on Google Drive.

### 4.55.50

Added category synonyms `category_unknown` and `unknown` to `<ResourceAttribute>`.
```
<ResourceAttribute> ::=
        (category other|room|conference_room|category_unknown|unknown)|
```
### 4.55.49

Added the ability to specify multiple queries in the following print commands.
```
gam print alias|aliases [todrive <ToDriveAttribute>*]
        [(query <QueryUser>)|(queries <QueryUserList>)]
gam [<CrOSTypeEntity>] print cros [todrive <ToDriveAttribute>*]
        [(query <QueryCrOS>)|(queries <QueryCrOSList>)|(select <CrOSTypeEntity>)] [limittoou <OrgUnitItem>]
gam [<CrOSTypeEntity>] print crosactivity [todrive <ToDriveAttribute>*]
        [(query <QueryCrOS>)|(queries <QueryCrOSList>)|(select <CrOSTypeEntity>)] [limittoou <OrgUnitItem>]
gam print mobile [todrive <ToDriveAttribute>*]
        [(query <QueryMobile>)|(queries <QueryMobileList>)]
gam print printer|printers [todrive <ToDriveAttribute>*]
        [(query <QueryPrinter>)|(queries <QueryPrinterList>)] [type <String>] [status <String>]
gam printjob|printjobs <PrinterID>|any fetch
        [(query <QueryPrintJob>)|(queries <QueryPrintJobList>)] [olderthan|newerthan <PrintJobAge>] [status <PrintJobStatus>]
gam print printjob|printjobs [todrive <ToDriveAttribute>*] [printer|printerid <PrinterID>]
        [(query <QueryPrintJob>)|(queries <QueryPrintJobList>)] [olderthan|newerthan <PrintJobAge>] [status <PrintJobStatus>]
gam print users [todrive <ToDriveAttribute>*]
        ([domain <DomainName>] [(query <QueryUser>)|(queries <QueryUserList>)] [deleted_only|only_deleted])|[select <UserTypeEntity>]
```
### 4.55.48

Added the ability to specify multiple queries when specifying collections of Users or ChromeOS devices.
```
<QueryCrOSList> ::= "<QueryCrOS>(,<QueryCrOS>)*"
<QueryUserList> ::= "<QueryUser>(,<QueryUser>)*"
<CrOSTypeEntity> ::=
        (crosqueries <QueryCrOSList>)|
<UserTypeEntity> ::=
        (queries <QueryUserList>)|
```
Quoting a query list takes some thought, in particular if a query contains a space, a comma or a single quote.
In all cases, the list of queries is surrounded with double quotes.

If a query doesn't contain spaces or single quotes, no special quoting is required.
```
gam queries "orgTitle=Specialist,orgTitle=Technician" print users allfields
gam crosqueries "id:HY3,id:5CD" print cros allfields nolists
```
If a query does contain a single quote, you surround it with escaped double quotes.
```
gam queries "\"orgName='Sales Org' orgTitle=Manager\",\"orgName='Marketing Org'\"" print users allfields
```

For quoting rules, see: [List Items](List-Items)

### 4.55.47

Thanks to Jay for suggesting the following enhancement.

The Google Reports API does not have complete data available in real time, you must go back some number of days to get the full report data.
The `fulldatarequired all|<ReportsAppList>` option tells Gam to go backward a day at a time until the Reports API indicates that full data is
available for the applications specified in `<ReportsAppList>`.
```
<ReportsApp> ::=
      accounts|
      app_maker|
      apps_scripts|
      calendar|
      classroom|
      cros|
      device_management|
      drive|
      gmail|
      gplus|
      meet|
      mobile|
      sites
<ReportsAppList> ::= "<ReportsApp>(,<ReportsApp>)*"

gam report users|user [todrive <ToDriveAttribute>*] [date <Date>] [nodatechange | (fulldatarequired all|<ReportsAppList>)]
        [(user all|<UserItem>)|(select <UserTypeEntity>)] [filter|filters <String>] [fields|parameters <String>]
        [maxactivities <Number>] [maxresults <Number>]
gam report customers|customer|domain [todrive <ToDriveAttribute>*] [date <Date>] [nodatechange | (fulldatarequired all|<ReportsAppList>)]
        [fields|parameters <String>]
```
A good example is user drive quotas: accounts:drive_used_quota_in_mb,accounts:gmail_used_quota_in_mb,accounts:total_quota_in_mb,accounts:used_quota_in_mb.
These items are not available immediately, you must go back several days to get the full data.
```
gam report users user user@domain.com fulldatarequired accounts
```
### 4.55.46

Handle errors when gamcache directory is not accessible.

### 4.55.45

Fixed incompatibility with Basic Gam when the `fields` option is used with `gam print group-members`.
With Basic Gam, the command `gam print group-members fields email,type` produced three columns: group,email,type
With Advanced Gam, the command `gam print group-members fields email,type` produced two columns: email,type
The group email address column was included only if group was in the fields list; now, Advanced Gam will also output the group
email address column even if it's not in the field list. In the special case where you don't want the group email address column,
use the option `nogroupemail`.
```
gam print group-members [todrive <ToDriveAttribute>*]
        [domain <DomainName>] [member <UserItem>])|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [membernames] <MembersFieldName>* [fields <MembersFieldNameList>]
        [userfields <UserFieldNameList>] [recursive [noduplicates]] [nogroupemail]
```
### 4.55.44

Improve MacOS version of GAM's use of OpenSSL 1.0.2n.
Recode pyinstaller .spec files.

### 4.55.43

Added Team Drive support to print/show file counts by MIME type for users.
```
gam <UserTypeEntity> show filecounts [corpora <CorporaAttribute>] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>] [showmimetype [not] <MimeTypeList>]
        [select <TeamDriveEntity>]
gam <UserTypeEntity> print filecounts [todrive <ToDriveAttribute>*] [corpora <CorporaAttribute>] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>] [showmimetype [not] <MimeTypeList>]
        [select <TeamDriveEntity>]
```
### 4.55.42

Added commands to print/show file counts by MIME type for users.
```
gam <UserTypeEntity> show filecounts [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>] [showmimetype [not] <MimeTypeList>]
gam <UserTypeEntity> print filecounts [todrive <ToDriveAttribute>*] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>] [showmimetype [not] <MimeTypeList>]
```
### 4.55.41

Fixed bug that made some gam print commands throw an exception.

### 4.55.40

Update MacOS version of GAM to use OpenSSL 1.0.2n.

### 4.55.39

Fixed bug in `gam update group sync` when the command was of the following form:
```
gam update group csvkmd groups.csv keyfield group matchfield role MEMBER datafield email sync member csvdata email
```
### 4.55.38

Display `allowedConferenceSolutionTypes` in `gam info/print/show calendars`.

### 4.55.37

Added command to print classic sites ACLs.
```
gam [<UserTypeEntity>] print siteacls <SiteEntity> [todrive <ToDriveAttribute>*]
```
### 4.55.36

Changed `gam print filelist` to display parents information in the same format regardless of the value of `drive_v3_native_name` in `gam.cfg`.
Previously, if `drive_v3_native_names` was false, the columns were:
* `parents` - The number of parents
* `parents.N.id` - The id of parent N: N repeats from 0 to number of parents-1

Previously, if `drive_v3_native_names` was true, the single column was:
* `parents` - The space separated list of parent ids

Now, regardless of the value of `drive_v3_native_names`, the columns are:
* `parents` - The number of parents
* `parents.N.id` - The id of parent N: N repeats from 0 to number of parents-1
* `parents.N.isRoot` - True if parents.N.id is the root folder id, False otherwise

### 4.55.35

Code cleanup.

Fixed bug in `gam print filelist` where specifying the field `owners.emailaddress` caused an exception.

### 4.55.34

Added `showstudentemails` option to `gam show/print guardians` so that the student email address will be displayed in addition to the student ID.
This requires an additional API call per guardian.
```
gam show guardian|guardians invitations [showstudentemails] [states <GuardianStateList>] [invitedguardian <EmailAddress>] [student <StudentItem>] [<UserTypeEntity>]
gam print guardian|guardians invitations [todrive <ToDriveAttribute>*] [showstudentemails] [states <GuardianStateList>] [invitedguardian <EmailAddress>] [student <StudentItem>] [<UserTypeEntity>]
gam show guardian|guardians [showstudentemails] [invitedguardian <EmailAddress>] [student <StudentItem>] [<UserTypeEntity>]
gam print guardian|guardians [todrive <ToDriveAttribute>*] [showstudentemails] [invitedguardian <EmailAddress>] [student <StudentItem>] [<UserTypeEntity>]
```
### 4.55.33

Added `formatjson` argument to `gam info cros/print cros/print crosactivity` to cause output to be in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `gam print cros/crosactivity` commands with the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.
```
gam info cros <CrOSEntity> [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>] [downloadfile latest|<Time>] [targetfolder <FilePath>] [formatjson]
gam <CrOSTypeEntity> info [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>] [downloadfile latest|<Time>] [targetfolder <FilePath>] [formatjson]
gam [<CrOSTypeEntity>] print cros [todrive <ToDriveAttribute>*] [query <QueryCrOS>]|[select <CrOSTypeEntity>] [limittoou <OrgUnitItem>]
        [orderby <CrOSOrderByFieldName> [ascending|descending]] [nolists|recentusers|timeranges|devicefiles] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>] [sortheaders] [formatjson] [quotechar <Character>]
gam [<CrOSTypeEntity>] print crosactivity [todrive <ToDriveAttribute>*] [query <QueryCrOS>]|[select <CrOSTypeEntity>] [limittoou <OrgUnitItem>]
        [orderby <CrOSOrderByFieldName> [ascending|descending]] [recentusers] [timeranges] [both] [devicefiles] [all] [listlimit <Number>] [start <Date>] [end <Date>]
        [delimiter <Character>] [formatjson] [quotechar <Character>]
```
### 4.55.32

Add special handling for Organizational Unit names containing the characters `+` and `%`.

### 4.55.31

Fixed error in `gam update drivefileacl/updatedrivefileacl` where specifying a group email address caused the command to fail.

Added support for domain/user contact photos.
```
gam update contactphotos <ContactEntity>|([query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]) [drivedir|(sourcefolder <FilePath>)] [filename <FileNamePattern>]
gam get contactphotos <ContactEntity>|([query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]) [drivedir|(targetfolder <FilePath>)] [filename <FileNamePattern>]
gam delete contactphotos <ContactEntity>|([query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>])
gam <UserTypeEntity> update contactphotos <ContactEntity>|([query <QueryContact>] [contactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]) [drivedir|(sourcefolder <FilePath>)] [filename <FileNamePattern>]
gam <UserTypeEntity> get contactphotos <ContactEntity>|([query <QueryContact>] [contactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]) [drivedir|(targetfolder <FilePath>)] [filename <FileNamePattern>]
gam <UserTypeEntity> delete contactphotos <ContactEntity>|([query <QueryContact>] [contactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>])
```
The default directory is the current working directory, `drivedir` specifies the value of drive_dir from gam.cfg and
`sourcefolder/targetfolder <FilePath>` specifies a user-chosen path.
`<FileNamePattern>` can contain the strings `#email#` and `#contactid#` which will be replaced by the the contact's primary emailaddress or the contact ID.
If not specified, `<FileNamePattern>` defaults to `#contactid#.jpg`.

Previously, when upating a user's photo, you specified a `<FileNamePattern>` had to specify a full file path and
could contain the strings `#email#`, `#user#` and `#username#` which would be replaced by the the user's full emailaddress or just the name portion.
`<FileNamePattern>` can now be omitted, it defaults to `#email#.jpg`.
```
gam <UserTypeEntity> update photo [<FileNamePattern>]
```
A new form of the command allows you to separate the directory and file name specifications.
The default directory is the current working directory, `drivedir` specifies the value of drive_dir from gam.cfg and
`sourcefolder <FilePath>` specifies a user-chosen path.
If not specified, `<FileNamePattern>` defaults to `#email#.jpg`.
```
gam <UserTypeEntity> update photo [drivedir|(sourcefolder <FilePath>)] [filename <FileNamePattern>]
```
Previously, when downloading a user's photo, the file name was always the user's email address with a .jpg extension.
You can now specify a `<FileNamePattern>` that can contain the strings `#email#`, `#user#` and `#username#` which will be replaced by the the user's full emailaddress or just the name portion.
`<FileNamePattern>` defaults to `#email#.jpg`.
```
gam <UserTypeEntity> get photo [drivedir|(targetfolder <FilePath>)] [filename <FileNamePattern>] [noshow]
```
### 4.55.30

Handle mysterious start_time and end_time values in `gam report calendar`.

### 4.55.29

Fixed bug where `{RT}...{Tag}...{/RT}` was not properly deleted when Tag was not defined/empty.

### 4.55.28

Added the ability to update domain/user contacts by querying for them.
```
gam update contacts <ContactEntity>|([query <QueryContact>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>]) <ContactAttribute>+
gam <UserTypeEntity> update contacts <ContactEntity>|([query <QueryContact>] [contactgroup <ContactGroupItem>] [emailmatchpattern <RegularExpression>] [emailmatchtype work|home|other|<String>] [updated_min <Date>] [endquery]) [contactgroup <ContactGroupItem>] <ContactAttribute>+
```
### 4.55.27

Fixed bug in `gam get drivefile` where Google Docs files would not be downloaded if `format <FileFormatList>` was not specified.

### 4.55.26

Added `targetname <FileName>` and `overwrite [<Boolean>]` to `gam get drivefile`. By default, the target (local) filename is the Google Drive filename; `targetname <FileName>`
let's you specify the target filename. By default, an existing target file will not be overwritten; a numeric prefix is added to the filename.
Specifying `overwrite` or `overwrite` true will cause the target file to be overwritten. Not specifying `overwrite` or specifying `overwrite false` means a new file will be created.
```
gam <UserTypeEntity> get drivefile <DriveFileEntity> [revision <DriveFileRevisionID>] [format <FileFormatList>]
        [targetfolder <FilePath>] [targetname <FileName>] [overwrite [<Boolean>]]
```
### 4.55.25

Added the ability to select owners subfields in `gam show fileinfo` and `gam print filelist`; these fields are included
in `<DriveFieldName>` and `<DriveFieldNameList>`.
```
<DriveOwnersSubfieldName> ::=
        owners.displayname|
        owners.emailaddress|
        owners.isauthenticateduser|
        owners.me|
        owners.permissionid|
        owners.photolink|
        owners.picture
```
### 4.55.24

Commands that use the `emailmatchpattern`, `owneremailmatchpattern`, `namematchpattern` or `attachmentnamepattern` options will now
perform case insensitive matches. The same is true for the `matchfield` option in `gam info/show/print events`.

### 4.55.23

Added `emailmatchpattern <RegularExpression>` and `namematchpattern <RegularExpression>` to the following commands to
allow filtering on the group email address and name; Gam applies these filters after downloading the groups from the API.
```
gam print groups [todrive <ToDriveAttribute>*] ([domain <DomainName>] [member <UserItem>])|[select <GroupEntity>]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [maxresults <Number>] [allfields|([settings] <GroupFieldName>* [fields <GroupFieldNameList>])]
        [members|memberscount] [managers|managerscount] [owners|ownerscount] [countsonly]
        [convertcrnl] [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
gam print group-members [todrive <ToDriveAttribute>*]
        [domain <DomainName>] [member <UserItem>])|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [membernames] <MembersFieldName>*
        [fields <MembersFieldNameList>] [userfields <UserFieldNameList>] [recursive [noduplicates]]
gam show group-members
        ([domain <DomainName>] [member <UserItem>])|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>]
        [roles <GroupRoleList>] [members] [managers] [owners] [depth <Number>]
```
### 4.55.22

Improve error reporting when scopes are not authorized.

### 4.55.21

Added `owneremailmatchpattern <RegularExpression>` option to `gam print courses` to allow filtering of courses based on the owner emailaddress.
The `<RegularExpression>` can be used to match a specific address "foo@bar.com", a pattern ".*test.*" or the special value "Unknown user" for those
courses where the owner has been deleted.
```
gam print courses [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [owneremail] [owneremailmatchpattern <RegularExpression>] [alias|aliases][delimiter <Character>] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>]
```
### 4.55.20

Added `from` and `replyto` options to `gam sendemail`. By default, emails will be from the admin user named in oauth2.txt, override this with the `from <UserItem>` option.
```
gam sendemail <EmailAddressEntity> [from <UserItem>] [replyto <EmailAddress>] subject <String> message <String>|(file <FileName> [charset <CharSet>]) (replace <Tag> <String>)*
        [newuser <UserItem> firstname|givenname <String> lastname|familyname <string> password <Password>]
```
### 4.55.19

Added error handling for invalid `ownerId/creatorUserId` in `gam print courses/course-announcements/course-work`.

### 4.55.18

Many `gam print` commands display "Getting ... (n/m)" messages while stepping through lists of items; this let's you monitor Gam's progress.
Other `gam print` commands display no output as they progress; a "Getting ... (n/m)" message has been added to these commands.

Added `enabledonly` option to `gam print forward/vacation` to disable output of users with these options disabled.
```
gam <UserTypeEntity> print forward [enabledonly] [todrive <ToDriveAttribute>*]
gam <UserTypeEntity> print vacation [enabledonly] [todrive <ToDriveAttribute>*]
```
Added `retainname` option to `gam update drivefile` to allow updating a Google Drive file from a local file without renaming it.
```
gam <UserTypeEntity> update drivefile <DriveFileEntity> [copy] [retainname | (newfilename <DriveFileName>)] <DriveFileUpdateAttribute>*
```
Here are the file naming rules:
* `create drivefile localfile "LocalFile.csv"` - Google Drive file is named "LocalFile.csv"
* `create drivefile drivefilename "GoogleFile.csv" localfile "LocalFile.csv"` - Google Drive file is named "GoogleFile.csv"
* `update drivefile drivefilename "GoogleFile.csv" localfile "NewLocalFile.csv"` - Google Drive file "GoogleFile.csv" is renamed "NewLocalFile.csv"
* `update drivefile drivefilename "GoogleFile.csv" newfilename "NewGoogleFile.csv" localfile "NewLocalFile.csv"` - Google Drive file "GoogleFile.csv" is renamed "NewGoogleFile.csv"
* `update drivefile drivefilename "GoogleFile.csv" retainname localfile "NewLocalFile.csv"` - Google Drive file "GoogleFile.csv" is not renamed

Added `matchname <RegularExpression`> argument to all commands that print or show Team Drives to allow retrieving Team Drives with names that match a pattern.
It is more flexible that the administrator query for a Team Drive name described here: https://developers.google.com/drive/v3/web/search-parameters#team_drive_fields
It can be used with all commands, the administrator query can ony be used when adminaccess is implied or explicitly specified.
```
gam print teamdrives [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] (role <TeamDriveACLRole>)* [todrive <ToDriveAttribute>*]
gam show teamdrives [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] (role <TeamDriveACLRole>)*

gam <UserTypeEntity> print teamdrives adminaccess [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] (role <TeamDriveACLRole>)* [todrive <ToDriveAttribute>*]
gam <UserTypeEntity> show teamdrives adminaccess [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] (role <TeamDriveACLRole>)*

gam <UserTypeEntity> print teamdrives [matchname <RegularExpression>] (role <TeamDriveACLRole>)* [todrive <ToDriveAttribute>*]
gam <UserTypeEntity> show teamdrives [matchname <RegularExpression>] (role <TeamDriveACLRole>)*
```
Added commands to display Team Drive ACLs. These commands can be time consuming as Gam gets the list of Team Drives with one API call and then makes an API call per Team Drive to get the ACL information.
```
gam print teamdriveacls [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] [user|group <EmailAddress> [checkgroups]] (role <TeamDriveACLRole>)* [oneitemperrow] [todrive <ToDriveAttribute>*]
gam show teamdriveacls [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] [user|group <EmailAddress> [checkgroups]] (role <TeamDriveACLRole>)*
gam <UserTypeEntity> print teamdriveacls adminaccess [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] [user|group <EmailAddress> [checkgroups]] (role <TeamDriveACLRole>)* [oneitemperrow] [todrive <ToDriveAttribute>*]
gam <UserTypeEntity> show teamdriveacls adminaccess [teamdriveadminquery|query <QueryTeamDrive>] [matchname <RegularExpression>] [user|group <EmailAddress> [checkgroups]] (role <TeamDriveACLRole>)*
```
### 4.55.17

Added `fulltimeequivalent <Integer>` field to `organization` item in `<UserAttribute>`.
From the API documentation: the full-time equivalent percent within the organization (100000 = 100%).

Added `showuserprofile` option to `gam print course-submissions` to display the user email address and name in addition to the numeric userId.

Updated `sync` operations for `classrooms, groups and printers` to allow more control over adds and removes.
A `sync` operation gets the current roster for an entity and compares it to the proposed roster.

Current/Default:
* members in the proposed roster that are not in the current roster will be added
* members in the current roster that are not in the proposed roster will deleted

When the `addonly` option is specified:
* members in the proposed roster that are not in the current roster will be added
* members in the current roster that are not in the proposed roster will not be deleted

When the `removeonly` option is specified:
* members in the proposed roster that are not in the current roster will not be added
* members in the current roster that are not in the proposed roster will be deleted
```
gam courses <CourseEntity> sync teachers|students [addonly|removeonly] <UserTypeEntity>
gam update group|groups <GroupEntity> sync [owner|manager|member] [usersonly|groupsonly] [addonly|removeonly] [notsuspended] <UserTypeEntity>
gam printer|printers <PrinterIDEntity> sync user|manager|owner [usersonly|groupsonly] [addonly|removeonly] <PrinterACLScopeEntity> [notify]
```
Added a command to simplify moving a Drive file/folder to a new location; this command replaces all existing parents with a new parent.
Use `gam <UserTypeEntity> update` for more complex parent changes.
```
<DriveFileMoveAttribute> ::=
        ((parentid <DriveFolderID>)|(parentname <DriveFolderName>)|(anyownerparentname <DriveFolderName>))|
         (teamdriveparentid <DriveFolderID>)|
         ((teamdriveparentid <TeamDriveID>)|(teamdriveparent <TeamDriveName>) [teamdriveparentname <DriveFolderName>]))
gam <UserTypeEntity> move drivefile <DriveFileEntity> [newfilename <DriveFileName>] <DriveFileMoveAttribute>*
```
Moving a Drive folder to a Team Drive is not directly supported by the API; Gam has to make a copy of the folder on the Team Drive and
recursively adjust the files/folders within it to point to the new parent folder. Once the original folder is emptied, it is deleted.

Added the ability to replace tags with user attributes in the following commands: `import message`, `insert message`, `create sendas`, `update sendas`, `signature`, `vacation`.

See: [Tag Replace](Tag-Replace)

### 4.55.16

The following command has been restored.
```
gam <UserTypeEntity> create|add teamdrive <Name> [(theme|themeid <String>) | ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
```
### 4.55.15

Improved error handling for `gam audit` commands.

Miscellaneous cleanup.

### 4.55.14

Added the ability to add/remove attachments to/from calendar events.
```
<EventAttribute> ::=
        (attachment <String> <URL>)
<EventUpdateAttribute> ::=
        clearattachments
```
On an add, import or update, you can specify multiple attachments; `<String>` is the title of the attachment and `<URL>` is a sharable link from Google Drive.
You must specify all attachments in each command, you can not incrementally add attachmets. You delete all attachments with the `clearattachments` option.

### 4.55.13

Fixed error where the following collections of users were not recognized; these all select non-suspended users from OUs.
```
<UserTypeEntity> ::=
        (ou_ns <OrgUnitItem>)|
        (ou_and_children_ns <OrgUnitItem>)|
        (ous_ns <OrgUnitList>)|
        (ous_and_children_ns <OrgUnitList>)
```
### 4.55.12

Fixed errors in `gam transfer drive` command.

### 4.55.11

Fixed error in setting file properties.

### 4.55.10

Update 4.55.07 broke the error message handling for unknown/inapplicable users, it has been corrected.

###  4.55.09

Fixed bug in `gam add/delete permissions` that caused an exception.
Improved output formatting in `gam add/delete permissions`.

### 4.55.08

Added options to `gam show filetree` to allow additional fields beyond the file/folder name to be shown.

See: [Users - Drive - Files](Users-Drive-Files)

### 4.55.07

Based on initial work by Jay, converted service account access to use the google-auth library for authentication rather than the deprecated oauth2client library.

### 4.55.06

Properly output `tpmVersionInfo` field in `gam info/print cros`.

See: https://www.chromium.org/chromium-os/tpm_firmware_update

### 4.55.05

Handle API exception when trying to update an unknown group.

### 4.55.04

Fixed bug related to using `fields` argument with `gam info/print/show` commands.

### 4.55.03

Fixed a bug in `gam delete contacts` where using just the `emailmatchpattern` option threw an exception.

Cleaned up code for `gam print courses, print course-work, print course-submissions, print course_participants`.

Added command to print course announcements.
You need to execute the following command to enable the scope that authorizes this command: `gam oauth create`

See: [Courses](Courses)
```
gam print course-announcements [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        (courseannouncementids <CourseAnnouncementIDEntity>)|((announcementstates <CourseAnnouncementStateList>)* (orderby <CourseAnnouncementOrderByFieldName> [ascending|descending])*)
        [fields <CourseAnnouncementFieldNameList>]
```
### 4.55.02

Fixed bug in `gam transfer drive`.

### 4.55.01

Fixed bug in `gam sendemail`.

### 4.55.00

The `GAMADV-X` and `GAMADVX-TD` version numbers are now the same.

Added option to allow setting Google Drive file properties.

See: https://developers.google.com/drive/v2/reference/properties#resource
```
<DriveFileAttribute> ::=
        (privateproperty <PropertyKey> <PropertyValue>)|
        (publicproperty <PropertyKey> <PropertyValue>)|
        (property <PropertyKey> <PropertyValue> [private|public])
```
The first two forms are similar to other Gam commands, the third form can accept fields from a CSV files produced by print filelist.
In the third form, if neither `private` or `public` is specified, `public` is assumed.
To clear a property, set `<PropertyValue>` to the empty string "".

Based on initial work by Jay, added support for ChromeOS device files; these are associated with ChromeOS devices running in kiosk mode.

See: https://support.google.com/chrome/a/answer/1375678?#kiosk

See: [ChromeOS Devices](ChromeOS-Devices)
```
<CrOSFieldName> ::=
        devicefiles|
gam [<CrOSTypeEntity>] print cros [todrive <ToDriveAttribute>*] [query <QueryCrOS>]|[select <CrOSTypeEntity>] [limittoou <OrgUnitItem>]
        [orderby <CrOSOrderByFieldName> [ascending|descending]] [nolists|recentusers|timeranges|devicefiles] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>]
gam [<CrOSTypeEntity>] print crosactivity [todrive <ToDriveAttribute>*] [query <QueryCrOS>]|[select <CrOSTypeEntity>] [limittoou <OrgUnitItem>]
        [orderby <CrOSOrderByFieldName> [ascending|descending]] [recentusers] [timeranges] [both] [devicefiles] [all] [listlimit <Number>] [start <Date>] [end <Date>]
        [delimiter <Character>]

gam info cros <CrOSEntity> [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>] [downloadfile latest|<Time>] [targetfolder <FilePath>]
gam <CrOSTypeEntity> info [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>] [downloadfile latest|<Time>] [targetfolder <FilePath>]
```
You can download a ChromeOS device file by specifying the `downloadfile latest|<Time>` option in the previous two commands.
The following commands provide more options for downloading device files.
```
gam get devicefile <CrOSEntity> [select <DeviceFileEntity>] [targetfolder <FilePath>]
gam <CrOSTypeEntity> get devicefile [select <DeviceFileEntity>] [targetfolder <FilePath>]
```
Based on initial work by Jay, added support for buildings and features in resource calendars.

See: [Resource Calendars](Resource-Calendars)

Added command to allow Gam to send emails.

See: [Send Email](Send-Email)

### 4.54.59

Fix reporting of target free space in `gam transfer drive`.

### 4.54.58

Updated options in `gam transfer drive` to give more control over processing files.

See: [Users - Drive - Transfer](Users-Drive-Transfer)
```
gam <UserTypeEntity> transfer drive <UserItem> [select <DriveFileEntity>]
        [(targetfolderid <DriveFolderID>)|(targetfoldername <DriveFolderName>)] [targetuserfoldername <DriveFolderName>] [targetuserorphansfoldername <DriveFolderName>]
        [keepuser | (retainrole reader|commenter|writer|editor|current|none)] [noretentionmessages]
        [nonowner-retainrole reader|commenter|writer|editor|current|none] [nonowner-targetrole reader|commenter|writer|editor|current|none|source]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [preview] [todrive <ToDriveAttribute>*]
```
Added commands to print course work and course submissions.
You need to execute the following command to enable the scope that authorizes these commands: `gam oauth create`

See: [Courses](Courses)
```
gam print course-work [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        (courseworkids <CourseWorkIDEntity>)|((workstates <CourseWorkStateList>)* (orderby <CourseWorkOrderByFieldName> [ascending|descending])*)
        [fields <CourseWorkFieldNameList>]
gam print course-submissions [todrive <ToDriveAttribute>*] (course|class <CourseEntity>)*|([teacher <UserItem>] [student <UserItem>] states <CourseStateList>])
        (courseworkids <CourseWorkIDEntity>)|((workstates <CourseWorkStateList>)* (orderby <CourseWorkOrderByFieldName> [ascending|descending])*)
        (coursesubmissionids <CourseSubmissionIDEntity>)|((submissionstates <CourseSubmissionStateList>)*) [late|notlate]
        [fields <CourseSubmissionFieldNameList>]
```
### 4.54.57

Fixed bug in `gam oauth create` where entering `e` to exit without changes didn't exit.

### 4.54.56

Added options to allow getting only non-suspended users from groups and OUs. Using a type with a trailing `_ns` causes Gam to get only
the non-suspended users.
```
<UserTypeEntity> ::=
        (group|group_ns <GroupItem>)|
        (groups|groups_ns <GroupList>)|
        (group_users|group_users_ns <GroupList> [members] [managers] [owners] [primarydomain] [domains <DomainNameList>] [recursive] end)|
        (ou|ou_ns <OrgUnitItem>)|
        (ou_and_children|ou_and_children_ns <OrgUnitItem>)|
        (ous|ous_ns <OrgUnitList>)|
        (ous_and_children|ous_and_children_ns <OrgUnitList>)|

gam print group-members [todrive <ToDriveAttribute>*]
        [domain <DomainName>] [member <UserItem>])|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [members] [managers] [owners] [membernames] <MembersFieldName>*
        [fields <MembersFieldNameList>] [userfields <UserFieldNameList>] [recursive [noduplicates]]
gam show group-members
        ([domain <DomainName>] [member <UserItem>])|[group|group_ns <GroupItem>]|[select <GroupEntity>] [notsuspended]
        [members] [managers] [owners] [depth <Number>]
```
To maintain compatabiity with Jay Lee's Gam, `gam oauth create` has been changed to prompt for the G Suite admin email address
after the scopes have been selected.

### 4.54.55

Handle error when trying to delete a Team Drive that contains files/folders.

### 4.54.54

Fixed bug in gam info group.

Made `gam info group` and `gam info user` consistent when printing aliases.
Previously:
* `gam info user` showed the `Aliases:` and `Non-Editable Aliases:` lines even if there were no aliases of the type; counts for each alias type were not shown.
* `gam info group` showed the `Aliases:` and `Non-Editable Aliases:` lines only if there were aliases of the type; counts for each alias type were shown.

Currently:
* `gam info user` shows the `Aliases:` and `Non-Editable Aliases:` lines only if there are aliases of the type; counts for each alias type are shown.
* `gam info group` shows the `Aliases:` and `Non-Editable Aliases:` lines only if there are aliases of the type; counts for each alias type are shown.

### 4.54.53

Code cleanup for "Getting ..." messages.

### 4.54.52

* Added `noretentionmessages` option to the following commands.

It causes GAM to suppress the progress messages that detail what role the original owner retains.
(If there is an error in assigning the retained role, it will be displayed.)
```
gam <UserTypeEntity> transfer calendars <CalendarManageEntity> <UserItem> [keepuser | (retainrole <CalendarACLRole>)] [noretentionmessages]
gam <UserTypeEntity> claim ownership <DriveFileEntity> ...  [keepuser | (retainrole commenter|reader|writer|none)] [noretentionmessages]
gam <UserTypeEntity> transfer drive <UserItem> ... [keepuser | (retainrole commenter|reader|writer|none)] [noretentionmessages]
```
* Added `usersonly|groupsonly` option to the following commands.
```
gam update group|groups <GroupEntity> create|add [owner|manager|member] [usersonly|groupsonly] [notsuspended] <UserTypeEntity>
gam update group|groups <GroupEntity> delete|remove [owner|manager|member] [usersonly|groupsonly] <UserTypeEntity>
gam update group|groups <GroupEntity> sync [owner|manager|member] [usersonly|groupsonly] [notsuspended] <UserTypeEntity>
gam update group|groups <GroupEntity> update [owner|manager|member] [usersonly|groupsonly] <UserTypeEntity>

gam printer|printers <PrinterIDEntity> create|add user|manager|owner [usersonly|groupsonly] <PrinterACLScopeEntity> [notify]
gam printer|printers <PrinterIDEntity> delete [usersonly|groupsonly] <PrinterACLScopeEntity>
gam printer|printers <PrinterIDEntity> sync user|manager|owner [usersonly|groupsonly] <PrinterACLScopeEntity> [notify]
```
Assume that at your school there is a group for each grade level and the members come from an OU; here is a sample CSV file GradeOU.csv
```
Grade,OU
seniors@domain.org,/Students/ClassOf2018
juniors@domain.org,/Students/ClassOf2019
...
```
This allows you to do: `gam csv GradeOU.csv gam update group ~Grade sync members ou ~OU`
But suppose that at each grade level there are additional group members that are groups of faculty/staff; e.g., senioradvisors@domain.org.
In this scenario, you can't do the `update group sync` command as the members that are groups will be deleted; the `usersonly` option allows
the `update group sync` command to work: `gam csv GradeOU.csv gam update group ~Grade sync members usersonly ou ~OU`
The users from the OU are matched against the user members of the group and adds/deletes are done as necessary to synchronize them;
the group members of the group are unaffected.

The `usersonly` option is most useful when used with the `sync` option, it can be used with `create/delete/update` when `<UserTypeEntity>` specifies
a group or groups. In ths case, only the user members from the specified groups are processed.

The `groupsonly` option works in the same manner as the `usersonly` option; it only processes group members that are groups.
It only makes sense to use it when `<UserTypeEntity>` specifies a group or groups.

* Updated handling of group name and description to account for Google API behavior.

There are two APIs that can set a group name or description: the Directory API and the Group Settings API;
they have different behaviors when updating these two fields.

Define four fields: d-name, d-description, gs-name and gs-description.
The Directory API sets d-name and d-description: newline (\n), <, > and = are not allowed.
The Group Settings API sets gs-name and gs-description, all characters are allowed.
If you set d-name/d-description with the Directory API, gs-name/gs-description are unaffected.
If you set gs-name/gs-description with the Group Settings API, d-name/d-description are unaffected.

When retrieving these fields for an individual group, the Directory API returns d-name and d-description and
the Group Settings API returns gs-name and gs-description. However, when using the Directory API to retrieve these fields
for a list of groups, the gs-name and gs-description values are returned.

If you use the Admin console, the character limitations for the Directory API still apply, but both d-name/gs-name and d-description/gs-description are set.

If you use groups.google.com, there are no character limitations, and both d-name/gs-name and d-description/gs-description are set.

When you update a group name or description, GAM will use both APIs to set the values. When updating the value with the Directory API,
each disallowed character is replaced by a space.

When you print groups, the name and description columns contain the gs-name and gs-description values. When you get info for a single grooup,
the name and description lines contain the gs-name and gs-description values. If the d-name value differs from the gs-name value, it will
shown on a separate line as groupName. If the d-description value differs from the gs-description  value, it will shown on a separate line as groupDescription.

* Added capabilty to add/remove parent folders by name when updating a Google Drive file/folder.

Previously, the `gam update drivefile` command had the following options for adding/removing parent folders:
```
        (addparents <DriveFolderIDList>)|
        (removeparents <DriveFolderIDList>)|
```
You had to specify the parents by ID. The following new options have been added to allow specification of the parents by folder name.
```
        (addparentname <DriveFolderName>)|
        (addanyownerparentname <DriveFolderName>)|
        (removeparentname <DriveFolderName>)|
        (removeanyownerparentname <DriveFolderName>)|
```
Gam performs a query to convert `<DriveFolderName>` to its `<DriveFolderID>`.
* `addparentname|removeparentname <DriveFolderName>` - The query is: `"'me' in owners and name='<DriveFolderName>'"`.
* `addanyownerparentname|removeanyownerparentname <DriveFolderName>` - The query is: `"name='<DriveFolderName>'"`.

### 4.54.51

Fixed bug where "utf-8" was written to empty fields when `todrive` was specified.

### 4.54.50

Added `nodetails` option to `gam create/update drivefileacl` to allow suppression of the output of the ACL details.
```
gam create|add drivefileacl <TeamDriveEntityAdmin> anyone|(user <UserItem>)|(group <GroupItem>)|(domain <DomainName>)
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])] [expires|expiration <Time>] [sendemail] [emailmessage <String>] [showtitles] [nodetails]
gam update drivefileacl <TeamDriveEntityAdmin> <DriveFilePermissionIDorEmail>
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])] [expires|expiration <Time>] [removeexpiration [<Boolean>]] [showtitles] [nodetails]
gam <UserTypeEntity> create|add drivefileacl <DriveFileEntity> anyone|(user <UserItem>)|(group <GroupItem>)|(domain <DomainName>)
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])] [expires|expiration <Time>] [sendemail] [emailmessage <String>] [showtitles] [nodetails]
gam <UserTypeEntity> update drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail>
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])] [expires|expiration <Time>] [removeexpiration [<Boolean>]] [showtitles] [nodetails]
```
### 4.54.49

Updated `gam add filter` to send actions to the API in a particular order so that Google will correctly identify duplicate filters.

Fixed bug in `gam info user` where primary field was not printed for addresses.

### 4.54.48

Fixed bug in `gam update teamdrive` command line parsing.

Added `customtheme` and `color` options to `gam create teamdrive`. These options are not supported in the API when creating a Team Drive so GAM
creates the Team Drive and then updates it with the specified values. If you use `the theme|themeid` option, no update is necessary as that
option is supported when creating a Team Drive.
```
gam <UserTypeEntity> create teamdrive <Name> [(theme|themeid <String>) | ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
* customtheme - set the backgroundImageFile property described here:  https://developers.google.com/drive/v3/reference/teamdrives
* color - set the Team Drive color
```
### 4.54.47

Added commands to stay compatible with Jay's Gam.
```
gam show teamdriveinfo <TeamDriveEntity>
gam <UserTypeEntity> show teamdriveinfo <TeamDriveEntity> adminaccess
gam <UserTypeEntity> show teamdriveinfo <TeamDriveEntity>
```
Equivalent GAMADVX-TD commands.
```
gam info teamdrive <TeamDriveEntity>
gam <UserTypeEntity> info teamdrive <TeamDriveEntity> adminaccess
gam <UserTypeEntity> info teamdrive <TeamDriveEntity>
```

### 4.54.46

Improved memory usage of `print filelist/show filetree`.

Added additional column headers to `gam print users` output when `groups` or `licenses` options are specified.
* `groups` - a column labeled `GroupsCount` is output indicating the number of groups to which the user belongs.
* `licenses` - a column labeled `LicensesCount` is output indicating the number of licenses the user holds.

Thanks to Jay for providing a color name table for use when specifying colors for calendars, drive folders and Team Drives.
For example, you can now specify purple instead of #800080.
```
<ColorName> ::=
        aliceblue|antiquewhite|aqua|aquamarine|azure|beige|bisque|black|blanchedalmond|blue|blueviolet|brown|burlywood|
        cadetblue|chartreuse|chocolate|coral|cornflowerblue|cornsilk|crimson|cyan|
        darkblue|darkcyan|darkgoldenrod|darkgray|darkgrey|darkgreen|darkkhaki|darkmagenta|darkolivegreen|darkorange|darkorchid|darkred|
        darksalmon|darkseagreen|darkslateblue|darkslategray|darkslategrey|darkturquoise|darkviolet|deeppink|deepskyblue|dimgray|dimgrey|dodgerblue|
        firebrick|floralwhite|forestgreen|fuchsia|gainsboro|ghostwhite|gold|goldenrod|gray|grey|green|greenyellow|
        honeydew|hotpink|indianred|indigo|ivory|khaki|
        lavender|lavenderblush|lawngreen|lemonchiffon|lightblue|lightcoral|lightcyan|lightgoldenrodyellow|lightgray|lightgrey|lightgreen|lightpink|
        lightsalmon|lightseagreen|lightskyblue|lightslategray|lightslategrey|lightsteelblue|lightyellow|lime|limegreen|linen|
        magenta|maroon|mediumaquamarine|mediumblue|mediumorchid|mediumpurple|mediumseagreen|mediumslateblue|
        mediumspringgreen|mediumturquoise|mediumvioletred|midnightblue|mintcream|mistyrose|moccasin|navajowhite|navy|
        oldlace|olive|olivedrab|orange|orangered|orchid|palegoldenrod|palegreen|paleturquoise|palevioletred|
        papayawhip|peachpuff|peru|pink|plum|powderblue|purple|red|rosybrown|royalblue|
        saddlebrown|salmon|sandybrown|seagreen|seashell|sienna|silver|skyblue|slateblue|slategray|slategrey|snow|springgreen|steelblue|
        tan|teal|thistle|tomato|turquoise|violet|wheat|white|whitesmoke|yellow|yellowgreen
<ColorHex> ::= #<Hex><Hex><Hex><Hex><Hex><Hex>
<ColorValue> ::= <ColorName>|<ColorHex>

<CalendarAttribute> ::=
        (backgroundcolor <ColorValue>)|
        (foregroundcolor <ColorValue>)
<DriveFileAttribute> ::=
        (folderColorRgb <ColorValue>)
```
Thanks to Jay for providing impetus to add customtheme and color options to gam update teamdrive.
```
gam <UserTypeEntity> show teamdrivethemes
gam <UserTypeEntity> update teamdrive <TeamDriveEntity> [name <Name>] [(theme|themeid <String>) | ([customtheme <DriveFileID> <Float> <Float> <Float>] [color <ColorValue>])]
```
* `themeid` - a Team Drive themeId obtained from `show teamdrivethemes`
* `customtheme` - set the backgroundImageFile property described here:  https://developers.google.com/drive/v3/reference/teamdrives
* `color` - set the Team Drive color

Google enhanced the ability of domain administrators to manage Team Drives.
See: https://developers.google.com/drive/v3/web/manage-teamdrives#managing_team_drives_for_domain_administrators

See: [Domain Administrator Team Drives](Domain-Administrator-Team-Drives)

### 4.54.45

Code cleanup for email settings commands: arrows, language, pagesize, shortcuts, snippets, utf, webclips.

### 4.54.44

The following commands have been removed as the Google Email Audit API no longer supports them.
```
gam audit activity request <EmailAddress>
gam audit activity delete <EmailAddress> <RequestID>
gam audit activity download <EmailAddress> <RequestID>
gam audit activity status [<EmailAddress> <RequestID>]
```
The `gam audit uploadkey` command was enhanced to take the public key file name as a parameter.
```
gam audit uploadkey [<FileName>]
```
Previously, the key file was read from stdin; you had to do: `cat <FileName> | gam audit uploadkey`

### 4.54.43

Added two special-purpose commands for importing/exporting `oauth2.txt`.

Because of all the scopes that `GAM` uses, it has to split the set of scopes into two lists, get client credentials
for each list and then store them in a specially formatted `oauth2.txt` file that is base64 encoded.
`GAM` can now export its `oauth2.txt` into a JSON formatted file so its contents can be viewed.
```
gam oauth export [<FileName>]
```
If `<FileName>` is not specified, the JSON data is written to stdout.

Because of the special format of the `oauth2.txt` that `GAM` uses, it is not possible to directly use a traditional
`oauth2.txt` file from a third-party. `GAM` can now import traditional `oauth2.txt` files and convert them to its special format.
```
gam oauth import <FileName>
```
### 4.54.42

Added command `gam show group-members` that displays a hierarchical membership list for groups.
```
gam show group-members
        ([domain <DomainName>] [member <UserItem>])|[group <GroupItem>]|[select <GroupEntity>]
        [members] [managers] [owners] [depth <Number>]
```
For details, see: [Group Membership](Group-Membership)

### 4.54.41

Previously, in `gam print filelist`, when the `filepath` option was specified, the `paths` column appeared after all `path.n` columns.
Now, the `paths` column will come before the `path.n` columns.

### 4.54.40

Extended `gam print/show teamdrives` role processing. Previously, a user had to directly have one of the specified roles
for a Team Drive for it to be included in the output. Now, the `checkgroups` options causes a Team Drive to be displayed
if a group has one of the specified roles and the user is a member of the group.
```
gam <UserTypeEntity> print teamdrives (role commenter|organizer|owner|reader|writer)* [checkgroups] [todrive <ToDriveAttribute>*]
gam <UserTypeEntity> show teamdrives (role commenter|organizer|owner|reader|writer)* [checkgroups]
```
### 4.54.39

Added `csv_output_line_terminator` variable to `gam.cfg`.
```
csv_output_line_terminator
        Allowed values: cr, lf, crlf
        Designates character(s) used to terminate the lines of a CSV file.
        For Linux and Mac OS, this would typically be lf.
        For Windows, this would typically be crlf.
        Default: lf
        Environment variable: GAM_CSV_OUTPUT_LINE_TERMINATOR
```
### 4.54.38

By default, Gam displays all Team Drives to which the user has access; you can limit the display
by using the `role` option; multiple instances of `role` are allowed.
```
gam <UserTypeEntity> print teamdrives (role commenter|organizer|owner|reader|writer)* [todrive <ToDriveAttribute>*]
gam <UserTypeEntity> show teamdrives (role commenter|organizer|owner|reader|writer)*
```
### 4.54.37

Thanks to Jay for suggesting extending `gam delete asps` to delete all of a user's Application Specific Passwords or a list of ASPs.
```
gam <UserTypeEntity> delete asps|applicationspecificpasswords all|<ASPIDList>
```
Extended commands relating to administrators.
```
gam print privileges [todrive <ToDriveAttribute>*]
gam show privileges
gam print adminroles|roles [todrive <ToDriveAttribute>*] [privileges]
gam show adminroles|roles [privileges]
gam print admins [todrive <ToDriveAttribute>*] [user <UserItem>] [role <RoleItem>]
gam show admins [user <UserItem>] [role <RoleItem>]
```
### 4.54.36

Added `formatjson` argument to `gam print groups/users` to cause output to be in JSON format.
By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `gam print groups/users` commands with the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.
```
gam print groups [todrive <ToDriveAttribute>*] ([domain <DomainName>] [member <UserItem>])|[select <GroupEntity>]
        [maxresults <Number>] [allfields|([settings] <GroupFieldName>* [fields <GroupFieldNameList>])]
        [members|memberscount] [managers|managerscount] [owners|ownerscount] [countsonly]
        [convertcrnl] [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
gam [<UserTypeEntity>] print users [todrive <ToDriveAttribute>*] ([domain <DomainName>] [query <QueryUsers>] [deleted_only|only_deleted])|[select <UserTypeEntity>]
        [groups] [license|licenses|licence|licences] [emailpart|emailparts|username] [schemas|custom all|<SchemaNameList>]
        [orderby <UserOrderByFieldName> [ascending|descending]]
        [userview] [basic|full|allfields | <UserFieldName>* | fields <UserFieldNameList>]
        [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
```
### 4.54.35

Allow user attribute gender to be cleared.
```
<UserAttribute> ::=
        (gender clear|(female|male|unknown|(other <String>) [addressmeas <String>]))
```
### 4.54.34

Added new user attributes.
```
<UserAttribute> ::=
        (gender female|male|unknown|(other <String>) [addressmeas <String>])|
        (keyword clear|(occupation|outlook|(custom <string>) <String>))|
        (language clear|<LanguageList>)|
<UserFieldName> ::=
        gender|
        keyword|keywords|
        language|languages|
```
### 4.54.33

Added the ability to select subfields in `gam show fileinfo` and `gam print filelist`; these fields are included
in `<DriveFieldName>` and `<DriveFieldNameList>`.
```
<DriveParentsSubfieldName> ::=
        parents.id

<DrivePermissionsSubfieldName> ::=
        permissions.additionalroles|
        permissions.allowfilediscovery|
        permissions.deleted|
        permissions.displayname|
        permissions.domain|
        permissions.emailaddress|
        permissions.expirationdate|
        permissions.expirationtime|
        permissions.id|
        permissions.name|
        permissions.photolink|
        permissions.role|
        permissions.teamdrivepermissiondetails|
        permissions.type|
        permissions.withlink

<DriveLastModifyingUserSubfieldName> ::=
        lastmodifyinguser.displayname|
        lastmodifyinguser.emailaddress|
        lastmodifyinguser.isauthenticateduser|
        lastmodifyinguser.me|
        lastmodifyinguser.name|
        lastmodifyinguser.permissionid|
        lastmodifyinguser.photolink|
        lastmodifyinguser.picture

<DriveSharingUserSubfieldName> ::=
        sharinguser.displayname|
        sharinguser.emailaddress|
        sharinguser.isauthenticateduser|
        sharinguser.me|
        sharinguser.name|
        sharinguser.permissionid|
        sharinguser.photolink|
        sharinguser.picture

<DriveTrashingUserSubfieldName> ::=
        trashinguser.displayname|
        trashinguser.emailaddress|
        trashinguser.isauthenticateduser|
        trashinguser.me|
        trashinguser.name|
        trashinguser.permissionid|
        trashinguser.photolink|
        trashinguser.picture

gam <UserTypeEntity> show fileinfo <DriveFileEntity> [filepath] [allfields|<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
gam <UserTypeEntity> print filelist [todrive <ToDriveAttribute>*] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>]
        [select <DriveFileEntityListTree>] [selectsubquery <QueryDriveFile>] [mimetype [not] <MimeTypeList>] [depth <Number>] [showparent]
        [filepath] [buildtree] [allfields|<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])* [delimiter <Character>]
```
### 4.54.32

Fixed additional error handling in `gam copy drivefile`.

### 4.54.31

Added additional error handling to `gam copy drivefile`.

### 4.54.30

Code cleanup.

### 4.54.29

Added `showparent` option to `gam print filelist`. By default, when the `select <DriveFileEntityListTree>` option is used,
only the children of the selected folder are displayed; the `showparent` option causes the selected folder to also be displayed.
```
gam <UserTypeEntity> print|show filelist [todrive <ToDriveAttribute>*] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>]
        [select <DriveFileEntityListTree>] [selectsubquery <QueryDriveFile>] [mimetype [not] <MimeTypeList>] [depth <Number>] [showparent]
        [filepath] [buildtree] [allfields|<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])* [delimiter <Character>]
```
### 4.54.28

Added `retainrole reader|commenter|writer|editor|none` option to `gam claim ownership1 to allow specification of the role
that the original owner will retain; by default, the orginal owner retains writer access.
```
gam <UserTypeEntity> claim ownership <DriveFileEntity> [includetrashed]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [skipids <DriveFileEntity>] [skipusers <UserTypeEntity>] [subdomains <DomainNameEntity>]
        [restricted [<Boolean>]] [writerscanshare|writerscantshare [<Boolean>]] [keepuser | (retainrole reader|commenter|writer|editor|none)]
        [preview] [filepath] [buildtree] [todrive <ToDriveAttribute>*]
```
For details, see: [Users - Drive - Ownership](Users-Drive-Ownership)

### 4.54.27

Flush stdout before every write to stderr to keep output in sync.

### 4.54.26

Handle input errors in `gam update customer`.

### 4.54.25

Improve handling of Google Internal errors.

### 4.54.24

Added `batchsuborgs [<Boolean>]` option to `gam print orgs` and `gam show orgtree` to handle a special case when the
account has thousands of organizational units. By default, these commands issue a single API call to get the
list of organizational units. If the number is large, greater than 5000 in an observed case, the API call may fail.
When `batchsuborgs` is specified, Gam gets all of the top level org units with one API call; then Gam uses batch processing
in subsequent API calls to get the sub org units. There is no benefit to using this option unless the commands fail
without it. The number of sub org units processed in each batch is controlled by `batch_size` in `gam.cfg`.
```
gam print orgs|ous [todrive <ToDriveAttribute>*] [showparent] [toplevelonly] [fromparent <OrgUnitItem>]
        [allfields|<OrgUnitFieldName>*|(fields <OrgUnitFieldNameList>)] [convertcrnl] [batchsuborgs [<Boolean>]]
gam show orgtree [fromparent <OrgUnitItem>] [batchsuborgs [<Boolean>]]
```
### 4.54.23

Code cleanup.

### 4.54.22

Correct processing of `owneremail` option in `gam info/print courses`.

### 4.54.21

Eliminate superfluous header `capabilities` in gam print filelist.

### 4.54.20

Handle uncopyable files in `gam copy drivefile`.

### 4.54.19

Added additional error handling to `gam copy drivefile`.

### 4.54.18

When `todrive` is specified on a print command and `todrive_conversion = true` in `gam.cfg`, Gam checks to see if the CSV file being uploaded meets
Google's requirements for the maximum number of cells and columns for a Google Sheet. If the requirements are met, the file is uploaded as a Google Sheet,
otherwise it is uploaded as a CSV file. The limit for the number of columns is 256, the limit for the maximum number of cells has been raised to 2000000.

If a group has a member of type `CUSTOMER` (all users in domain are members), the `gam print group-members` command puts the `Customer ID` in the
`id` column and leaves the `email` column blank in the CSV file. This means that the `email` column of the CSV file can't be used in
subsequent commands processing group membership because the blank value will cause an error. Gam now puts the `Customer ID` in the `id` and `email` columns
to avoid this error. All Gam commands that process group membership properly recognize the `Customer ID` in the `email` column.

Users that have applied to join a group or who have been invited to join a group but have not accepted are in a `PENDING` state. If you
print the group membership, the `PENDING` members do not appear. However, if you try to add a member to a group and the member is in
the `PENDING` stete, you will get a duplicate member error. When Gam gets a duplicate member error from the API, it checks to see if the member is
already in the group; if so, the duplicate error is appropriate. If the member is not found in the group, then it must be in the `PENDING` state.
In this case Gam deletes and adds the user which changes it from the `PENDING` state to the `ACTIVE` state.
Thanks to Jay for suggesting this solution.

### 4.54.17

Added `states <CourseStateList>` option to `gam print courses/course-participants` to allow selection of courses by state.
```
<CourseState> ::= active|archived|provisioned|declined
<CourseStateList> ::= "<CourseState>(,<CourseState>)*"
gam print courses [todrive <ToDriveAttribute>*] (course|class <CourseID>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [owneremail] [alias|aliases][delimiter <Character>] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>]
gam print course-participants [todrive <ToDriveAttribute>*] (course|class <CourseID>)*|([teacher <UserItem>] [student <UserItem>] [states <CourseStateList>])
        [show all|students|teachers]
```
By default, all course states are selected.

### 4.54.16

Added `quick` option to `gam info groups/users` as a way to quickly suppress some output.
* For groups, `quick` is equivalent to `nousers noaliases`
* For users, `quick` is equivalent to `noaliases nogroups nolicenses noschemas`
```
gam info groups <GroupEntity> [members] [managers] [owners] [nousers] [quick] [noaliases] [groups] <GroupFieldName>* [fields <GroupFieldNameList>] [formatjson]
gam info users <UserTypeEntity> [quick] [noaliases] [nogroups] [nolicenses|nolicences] [noschemas] [schemas|custom <SchemaNameList>]
        [userview] <UserFieldName>* [fields <UserFieldNameList>] [(products|product <ProductIDList>)|(skus|sku <SKUIDList>)] [formatjson]
gam <UserTypeEntity> info users [quick] [noaliases] [nogroups] [nolicenses|nolicences] [noschemas] [schemas|custom <SchemaNameList>]
        [userview] <UserFieldName>* [fields <UserFieldNameList>] [(products|product <ProductIDList>)|(skus|sku <SKUIDList>)] [formatjson]
```
### 4.54.15

Added `maxactivities <Number>` option to `gam report` to allow specification of the maximum number of activities to report.
```
gam report users|user [todrive <ToDriveAttribute>*] [nodatechange] [maxresults <Number>] [maxactivities <Number>]
        [date <Date>] [(user all|<UserItem>)|(select <UserTypeEntity>)] [filter|filters <String>] [fields|parameters <String>]
gam report admin|calendar|calendars|drive|docs|doc|groups|group|logins|login|mobile|tokens|token [todrive <ToDriveAttribute>*] [maxresults <Number>] [maxactivities <Number>]
        [([start <Time>] [end <Time>])|yesterday] [(user all|<UserItem>)|(select <UserTypeEntity>)] [event <String>] [filter|filters <String>] [ip <String>] [countsonly] [summary]
```
(n.b., `maxresults <Number>` limits the number of activities downloaded per API call, not the total number of activities.)

### 4.54.14

Make `ERROR: 500: unknownError - Unknown` recoverable in Drive operations.

### 4.54.13

Fixed bug where `<SpreadsheetJSONRangeValuesList>` was not handled properly.

### 4.54.12

Added commands to create, update and display information about spreadsheets.
```
gam <UserTypeEntity> create sheet json <SpreadsheetJSONCreateRequest> [formatjson]
        [parentid <DriveFolderID>] | [parentname <DriveFolderName>] | [anyownerparentname <DriveFolderName>]
        [teamdriveparentid <DriveFolderID>] [teamdriveparent <TeamDriveName>] [teamdriveparentname <DriveFolderName>]
gam <UserTypeEntity> update sheet <DriveFileEntity> json <SpreadsheetJSONUpdateRequest> [formatjson]
gam <UserTypeEntity> info sheet <DriveFileEntity> (range <SpreadsheetRange>)* [includegriddata [<Boolean>]] [formatjson]
```
For details, see: [Users - Spreadsheets](Users-Spreadsheets)

### 4.54.11

Added `json <SpreadsheetJSONRangeValuesList>` argument to `gam append/update sheetrange` so that these commands can directly process the output
from `gam print sheetrange formatjson`.

In the following lines defining Spreadsheet items, the following right-hand side characters are literal: `{}[],'":`
The following right-hand side characters are part of the meta-syntax: `<>()*|`
```
<SpreadsheetRange> ::= <String>
<SpreadsheetValue> ::= "<String>"|<Number>|true|false
<SpreadsheetValueList> ::= [<SpreadsheetValue>(,<SpreadsheetValue>)*]
<SpreadsheetJSONRangeValues> ::= {"range": <String>, "values": [<SpreadsheetValueList>(,<SpreadsheetValueList>)*], "majorDimension": ROWS|COLUMNS}
<SpreadsheetJSONRangeValuesList> ::= '[<SpreadsheetJSONRangeValues>(,<SpreadsheetJSONRangeValues>)*]'

gam <UserTypeEntity> append sheetrange <DriveFileEntity> json <SpreadsheetJSONRangeValues>|<SpreadsheetJSONRangeValuesList> [overwrite|insertrows]
        [raw|userentered] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [includevaluesinresponse [<Boolean>]] [formatjson]
gam <UserTypeEntity> update sheetrange <DriveFileEntity> (json <SpreadsheetJSONRangeValues>|<SpreadsheetJSONRangeValuesList>)+
        [raw|userentered] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [includevaluesinresponse [<Boolean>]] [formatjson]
```
The output from `gam append/update/clear/show sheetranges formatjson` has been changed to match the style of output from `gam print sheetranges formatjson`.
The output will look like this: `{"User": "user@domain.com", "spreadsheetId": "xxxxx", "JSON": <Command JSON output here>}`

Added `csv_input_quote_char` and `csv_output_quote_char` variables to `gam.cfg`.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
By default, when reading CSV files, Gam uses a quote character of double quote `"`. Previously, Gam could not read CSV files that used a different quote character.
```
csv_input_quote_char
        A one-character string used to quote fields containing special characters, such as the csv_input_column_delimiter or csv_input_quote_char,
        or new-line characters. This typically used when reading CSV files produced by gam print ranges formatjson where csv_output_char
        was set to a value other than double quote.
        Defaults: '"'
        Environment variable: GAM_CSV_INPUT_QUOTE_CHAR

csv_output_quote_char
        A one-character string used to quote fields containing special characters, such as the csv_output_column_delimiter or csv_output_quote_char,
        or new-line characters. This is most useful with gam print sheetranges formatjson where the JSON column contains many
        double quotes; by setting csv_output_quote_char to a single quote, the output is much cleaner.
        Defaults: '"'
        Environment variable: GAM_CSV_OUTPUT_QUOTE_CHAR
```
When specifying a CSV file as input, you can define the quote character as part of the file specification. This would typically be used when you have
been supplied a CSV file from an external source that uses a different quote character.
```
<CrOSTypeEntity> ::=
        (croscsvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>])|
        (csvkmd cros|cros_ous|cros_ous_and_children <FileName> [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>]
                keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                (matchfield <FieldName> <RegularExpression>)*
                [datafield <FieldName>(:<FieldName)* [delimiter <Character>]])
<UserTypeEntity> ::=
        (csvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>])|
        (csvkmd users|groups|ous|ous_and_children|courseparticipants|students|teachers <FileName> [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>]
                keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
                (matchfield <FieldName> <RegularExpression>)*
                [datafield <FieldName>(:<FieldName)* [delimiter <Character>]])
<CSVkmdSelector> ::=
        csvkmd <FileName> [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>]
               keyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
               subkeyfield <FieldName> [keypattern <RegularExpression>] [keyvalue <String>] [delimiter <Character>]
               (matchfield <FieldName> <RegularExpression>)*
               [datafield <FieldName>(:<FieldName)* [delimiter <Character>]]
<FileSelector> ::=
        (csvfile <FileName>(:<FieldName>)+ [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* [delimiter <Character>])
gam csv <FileName>|- [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* gam <GAMArgumentList>
gam loop <FileName>|- [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>] [fields <FieldNameList>] (matchfield <FieldName> <RegularExpression>)* gam <GAMArgumentList>
```
When specifying a CSV file as output, you can define the quote character as part of the file specification. This would typically be used when you have
to supply a CSV file to an external source that uses a different quote character.
```
<Redirect> ::=
        redirect csv <FileName> [multiprocess] [append] [noheader] [charset <Charset>] [columndelimiter <Character>] [quotechar <Character>]
```
When using the `gam print sheetranges formatjson`, double quotes are used extensively in the data resulting in hard to read output.
This command allows you to define the quote character directly.
```
gam <UserTypeEntity> print sheetrange <DriveFileEntity> (range <SpreadsheetRange>)+  [todrive <ToDriveAttribute>*]
        [rows|columns] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [formatjson] [quotechar <Character>]
```
### 4.54.10

Clean up `gam import/insert message` code.

### 4.54.09

Added `formatjson` to `gam clear sheetrange`.
```
gam <UserTypeEntity> clear sheetrange <DriveFileEntity> (range <SpreadsheetRange>)+
        [formatjson]
```

### 4.54.08

Fixed an error in `gam append/update sheetrange` that caused an exception when `includevaluesinresponse` was not specified.

### 4.54.07

Added commands to manipulate spreadsheets.
```
<SpreadsheetRange> ::= <String>
<SpreadsheetValue> ::= "<String>"|<Number>|true|false
<SpreadsheetValueList> ::= [<SpreadsheetValue>(,<SpreadsheetValue>)*]
<SpreadsheetValues> ::= '{"values": [<SpreadsheetValueList>(,<SpreadsheetValueList>)*]}

gam <UserTypeEntity> append sheetrange <DriveFileEntity> (range <SpreadsheetRange> <SpreadsheetValues>) [overwrite|insertrows]
        [raw|userentered] [rows|columns] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [includevaluesinresponse [<Boolean>]] [formatjson]
gam <UserTypeEntity> update sheetrange <DriveFileEntity> (range <SpreadsheetRange> <SpreadsheetValues>)+
        [raw|userentered] [rows|columns] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [includevaluesinresponse [<Boolean>]] [formatjson]

gam <UserTypeEntity> clear sheetrange <DriveFileEntity> (range <SpreadsheetRange>)+

gam <UserTypeEntity> print sheetrange <DriveFileEntity> (range <SpreadsheetRange>)+  [todrive <ToDriveAttribute>*]
        [rows|columns] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [formatjson]
gam <UserTypeEntity> show sheetrange <DriveFileEntity> (range <SpreadsheetRange>)+
        [rows|columns] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [formatjson]
```
For details, see: [Users - Spreadsheets](Users-Spreadsheets)

To use these commands, you must update your project to use the Google Sheets API and you must update your service account authorization.
You can update your project manually or with the command: `gam update project`
Update your service account authorization with the command: `gam user user@domain.com check serviceaccount`

### 4.54.06

Calendars can now be transferred from one user to another.
```
<DataTransferService> ::= googledrive|gdrive|drive|"drive and docs"|calendar
gam create datatransfer|transfer <OldOwnerID> <DataTransferService> <NewOwnerID> [private|shared|all] (<ParameterKey> <ParameterValue>)*
```
### 4.54.05

Update code to reflect changes in PyInstaller.

### 4.54.04

Update passlib to 1.7.1.

### 4.54.03

Import a message into a user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.
API Documentation: https://developers.google.com/gmail/api/v1/reference/users/messages/import
```
gam <UserTypeEntity> import message (<SMTPDateHeader> <Time>)* (<SMTPHeader> <String>)* (header <String> <String>)* (addlabel <LabelName>)*
        (textmessage <String>)|(textfile <FileName> [charset <CharSet>]) (htmlmessage <String>)|(htmlfile <FileName> [charset <CharSet>])
        (replace <Tag> <String>)* (attach <FileName>)*
        [deleted [<Boolean>]] [nevermarkspam [<Boolean>]] [processforcalendar [<Boolean>]]
```
Insert a message into a user's mailbox similar to IMAP APPEND, bypassing most scanning and classification.
API Documentation: https://developers.google.com/gmail/api/v1/reference/users/messages/insert
```
gam <UserTypeEntity> insert message (<SMTPDateHeader> <Time>)* (<SMTPHeader> <String>)* (header <String> <String>)* (addlabel <LabelName>)*
        (textmessage <String>)|(textfile <FileName> [charset <CharSet>]) (htmlmessage <String>)|(htmlfile <FileName> [charset <CharSet>])
        (replace <Tag> <String>)* (attach <FileName>)*
        [deleted [<Boolean>]]
```
For details, see: [Users - Gmail - Messages/Threads](Users-Gmail-Messages-Threads)

### 4.54.02

Add a User column to the CSV file produced by `gam print teamdrives`.

### 4.54.01

In `gam update cros`, the handling of the quickcrosmove option has changed.
See: [ChromeOS Devices](ChromeOS-Devices)

### 4.54.00

File display

Added `showmimetype [not] <MimeTypeList>` option to `gam print|show filelist` and `gam show filetree` to allow filtering of the output by MIME type.
By default, all types of files and folders are displayed. You can specify a list of MIME types to display or a list of MIME types to suppress.
```
    <MimeType> ::=
        gdoc|gdocument|
        gdrawing|
        gfolder|gdirectory|
        gform|
        gfusion|
        gmap|
        gpresentation|
        gscript|
        gsite|
        gsheet|gspreadsheet|
        <String>
    <MimeTypeList> ::= "<MimeType>(,<MimeType>)*"
    gam <UserTypeEntity> print|show filelist [todrive <ToDriveAttribute>*] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>]
        [select <DriveFileEntityListTree>] [selectsubquery <QueryDriveFile>] [mimetype [not] <MimeTypeList>] [depth <Number>]
        [filepath] [buildtree] [allfields|<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])* [delimiter <Character>]
    gam <UserTypeEntity> show filetree [anyowner|(showownedby any|me|others)]
        [select <DriveFileEntityListTree>] [selectsubquery <QueryDriveFile>] [showmimetype [not] <MimeTypeList>] [depth <Number>]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
```
The `gam print|show filelist` command has been updated to provide two modes of operation when you use
the `select <DriveFileEntityListTree>` option. Currently, GAM downloads the user's entire list of files with one API call
(of course, there may be many entries downloaded) and then uses that information to build a file tree. The file tree is used to
display the list of files/folders contained in the selected folder. Some GAM users find this big download confusing.

The new mode, which will be the default when you use the `select <DriveFileEntityListTree>` option, makes recursive API calls to get the children
of the specified folder to display. The new mode will make N API calls instead of 1 API call; N is the number of folders
recursively beneath the specified folder. Depending on the number of folders, this mode may be faster even though
additional API calls are being made.

The `buildtree` argument specifies that you want the first mode (build file tree) mode of operation.
```
    gam <UserTypeEntity> print|show filelist [todrive <ToDriveAttribute>*] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>] [<DriveFileQueryShortcut>]
        [select <DriveFileEntityListTree>] [showmimetype [not] <MimeTypeList>] [depth <Number>]
        [filepath] [buildtree] [allfields|<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])* [delimiter <Character>]
```
The `filepath` option is used to display the path to each file. If `buildtree` is specified, you will see the full path to each file.
If `buildtree` is not specified, you will see the relative file path starting from the top level folder being displayed.

If you don't use the `select <DriveFileEntityListTree>` option, the user's entire list of folders is downloaded and the filepath option will show
the full path to each file.

Claim ownership

The `gam claim ownership` command has been updated to provide two modes of operation.
Currently, GAM downloads the user's entire list of files with one API call (of course, there may be many
entries downloaded) and then uses that information to build a file tree. The file tree is used to
recursively find the children of the specified folders to transfer. Some GAM users find this big download
confusing.

The new mode, which will be the default, makes recursive API calls to get the children of the specified
folders to transfer. The new mode will make N API calls instead of 1 API call; N is the number of folders
recursively beneath the specified folder. Depending on the number of folders, this mode may be faster even though
additional API calls are being made.

The `buildtree` argument specifies that you want the first mode (build file tree) mode of operation.
```
    gam <UserTypeEntity> claim ownership <DriveFileEntity> [skipids <DriveFileEntity>] [skipusers <UserTypeEntity>] [subdomains <DomainNameEntity>]
        [includetrashed] [restricted [<Boolean>]] [writerscantshare [<Boolean>]]
        [filepath] [preview] [buildtree] [todrive <ToDriveAttribute>*]
```
Typically, the `filepath` option is used with the `preview` option so you can verify what files are going to be transferred.
If `buildtree` is specified, you will see the full path to each file. If `buildtree` is not specified, you will see the
relative file path starting from the top level folder being transferred.

User attributes

There are several user attributes that can have multiple values; each value can be marked `notprimary` or `primary`.
It is a Google API error to mark more than one value `primary`; Gam now checks that only one value is marked `primary`.
The affected attributes are: `addresses, ims, organizations, posixaccounts, phones, websites`.
For `posixaccounts`, no two values with the same `systemId` can be marked `primary`.

### 4.53.26

With thanks to Jay for the initial code, new user attributes have been added.
See: https://developers.google.com/admin-sdk/directory/v1/reference/users#resource
```
    <UserAttribute> ::=
        (location|locations clear|([type default|desk|<String>] area <String> [building|buildingid <String>] [floor|floorname <String>] [section|floorsection <String>] [desk|deskcode <String>] endlocation))|
        (posix|posixaccounts clear|(username <String> uid <Integer> [gid <Integer>] [system|systemid <String>] [home|homedirectory <String>] [shell <String>] [gecos <String>] [primary <Boolean>] endposix))|
        (ssh|sshkeys|sshpublickeys clear|(key <String> [expires <Integer>] endssh))|
```
* `location` - `area <String>` is required; all other items are optional.
* `posix` - `username <String>` and `uid <Integer>` are required; all other items are optional. `uid <Integer>` must be >= 1000.
* `ssh` - `key <String>` is required; ; all other items are optional.

### 4.53.25

Fix CSV file reader to accept universal newlines; this allows Mac users to save files from Excel as Comma Separated Values (.csv) files;
that format uses `\r` as a line terminator and it was not recognized by Gam.

### 4.53.24

Added command to print Gmail labels to a CSV file.
```
gam <UserTypeEntity> print labels|label [onlyuser [<Boolean>]] [showcounts [<Boolean>]] [todrive <ToDriveAttribute>*]
```
Added `select <DriveFileEntity>` argument to `gam transfer drive` to allow transferring selected files/folders of a source user
to a target user rather that all of the source users file/folders.
```
    gam <UserTypeEntity> transfer drive <UserItem> [select <DriveFileEntity>] [keepuser | (retainrole reader|commenter|writer|editor)]
        (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [(targetfolderid <DriveFolderID>)|(targetfoldername <DriveFolderName>)] [targetuserfoldername <DriveFolderName>]
        [preview] [todrive <ToDriveAttribute>*]
```
Added `owneremail` option to `gam info/print courses` to have Gam display the course owners email address. There is an extra API call per course to
get the email address.
```
    gam info course <CourseID> [owneremail] [alias|aliases] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>]
    gam info courses <CourseEntity> [owneremail] [alias|aliases] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>]
    gam print courses [todrive <ToDriveAttribute>*] (course|class <CourseID>)*|([teacher <UserItem>] [student <UserItem>])
        [owneremail] [alias|aliases][delimiter <Character>] [show all|students|teachers] [countsonly]
        [fields <CourseFieldNameList>] [skipfields <CourseFieldNameList>]
```
### 4.53.23

Fixed error in `gam transfer ownership` where `My Drive` was included in list of files to transfer; this, of course, is not allowed.

### 4.53.22

Anywhere you can specify an absolute `<Date>` or `<DateTime>` value,
you can now specify a positive or negative offset from the current time.
```
    <Date> ::=
        <Year>-<Month>-<Day> |
        (+|-)<Number>(d|w)
    <DateTime> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute> |
        (+|-)<Number>(m|h|d|w)
```
* `m` - minutes
* `h` - hours
* `d` - days
* `w` - weeks

Example: `gam user user@domain.com print filerevisions drivefilename "Test File" select range -10d -5d`

### 4.53.21

Fix error when specifying delta <Time> and timezone is utc.

### 4.53.20

Handle Unicode issues in error messages with accented/extended characters.

Thanks to DanielX for suggesting the following enhancement. Anywhere you can specify an absolute `<Time>` value,
you can now specify a positive or negative offset from the current time.
```
<Time> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute>:<Second>[.<MilliSeconds>](Z|(+|-(<Hour>:<Minute>))) |
        (+|-)<Number>(m|h|d|w)
```
* `m` - minutes
* `h` - hours
* `d` - days
* `w` - weeks

Example: `gam report logins start -1w end -1d`

### 4.53.19

Improve filepath display in `gam transfer ownership`.

### 4.53.18

The `gam transfer ownership` command has been updated to provide two modes of operation.
Currently, GAM downloads the user's entire list of files with one API call (of course, there may be many
entries downloaded) and then uses that information to build a file tree. The file tree is used to
recursively find the children of the specified folders to transfer. Some GAM users find this big download
confusing.

The new mode, which will be the default, makes recursive API calls to get the children of the specified
folders to transfer. The new mode will make N API calls instead of 1 API call; N is the number of folders
recursively beneath the specified folder. Depending on the number of folders, this mode may be faster even though
additional API calls are being made.

The `buildtree` argument specifies that you want the first mode (build file tree) mode of operation.
```
gam <UserTypeEntity> transfer ownership <DriveFileEntity> <UserItem> [includetrashed] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
        [filepath] [preview] [buildtree] [todrive <ToDriveAttribute>*]
```
Typically, the `filepath` option is used with the `preview` option so you can verify what files are going to be transferred.
If `buildtree` is specified, you will see the full path to each file. If `buildtree` is not specified, you will see the
relative file path starting from the top level folder being transferred.

Added `notify` option to `gam printers add/sync` to allow control over sending notifications when a printer is shared with a user.
```
 gam printer|printers <PrinterIDEntity> add user|manager|owner <PrinterACLScopeEntity> [notify]
 gam printer|printers <PrinterIDEntity> sync user|manager|owner <PrinterACLScopeEntity> [notify]
```
If `notify` is not specified, no notification will be sent.

### 4.53.17

Fixed code so that `forwardingaddress` is recognized as documented.
```
    gam <UserTypeEntity> delete forwardingaddress|forwardingaddresses <EmailAddressEntity>
```

### 4.53.16

Due to Google limitations, Gam now preserves the case of all aliases when calling the Directory API.
In particular, you must use the exact case of an alias in order to delete it.

### 4.53.15

Updated `todrive` to allow choosing whether to open a browser to view the uploaded file.
The default value is the value of `no_browser` from `gam.cfg`.
```
    <ToDriveAttribute> ::=
        (tduser <EmailAddress>)|
        (tdtitle <String>)|
        (tdparent id:<DriveFolderID>|<DriveFolderName>)|(tdfileid <DriveFileID>)
        (tdtimestamp [<Boolean>] [tddaysoffset <Number>] [tdhoursoffset <Number])|
        (tdlocalcopy [<Boolean>])|
        (tdnobrowser [<Boolean>])
```

### 4.53.14

Correct errors in `gam update group add|remove|sync|update member` when the members are specified by user/group IDs rather than email addresses.

### 4.53.13

Corrected `gam delete guardian` to properly delete a guardian specified by email address.

### 4.53.12

Updated `todrive` to allow updating an existing file rather than creating a new file.
```
<ToDriveAttribute> ::=
        (tduser <EmailAddress>)|
        (tdtitle <String>)|
        (tdparent id:<DriveFolderID>|<DriveFolderName>)|(tdfileid <DriveFileID>)
        (tdtimestamp [<Boolean>] [tddaysoffset <Number>] [tdhoursoffset <Number])|
        (tdlocalcopy [<Boolean>])
```
`tdfileid <DriveFileID>` specifies an existing/writable file for the uploaded file; it takes precedence over `tdparent`.

### 4.53.11

Recoded `gam print|show drivesettings` to provide more flexibility; `print` and `show` are now separate
and you can select the desired output fields.
The field names are always the Google Drive REST API v3 native names; `drive_v3_native_names` in `gam.cfg` is not used.
```
<DriveSettingsFieldName> ::=
        appinstalled|
        exportformats|
        foldercolorpalette|
        importformats|
        largestchangeid|
        limit|
        maximportsizes|
        maxuploadsize|
        name|
        permissionid|
        rootfolderid|
        teamdrivethemes|
        usage|
        usageindrive|
        usageindrivetrash
<DriveSettingsFieldNameList> ::= "<DriveSettingsFieldName>(,<DriveSettingsFieldName>)*"

gam <UserTypeEntity> print drivesettings [todrive <ToDriveAttribute>*] [allfields|<DriveSettingsFieldName>*|(fields <DriveSettingsFieldNameList>)] [delimiter <Character>]
gam <UserTypeEntity> show drivesettings [allfields|<DriveSettingsFieldName>*|(fields <DriveSettingsFieldNameList>)] [delimiter <Character>]
```
If no fields are selected, these fields will be displayed:
    `name,appInstalled,largestChangeId,limit,maxUploadSize,permissionId,rootFolderId,usage,usageInDrive,usageInDriveTrash`

When executing commands in batches, GAM may exceed Google's rate limits on command execution; added `inter_batch_wait` to `gam.cfg` to allow rate limiting.
```
    inter_batch_wait
        When processing items in batches, how many seconds should GAM wait between batches
        Default: 0
        Range: 0 - 60
        Environment variable: GAM_INTER_BATCH_WAIT
```
For example, when removing users from groups, batch_size = 25 and inter_batch_wait = 2 seems to avoid exceeding the rate limit.

### 4.53.10

Handle additional API errors when updating the teacher of a course.

### 4.53.09

Added `teacher <UserItem>` to `gam update course` as Google now supports updating the teacher for a course.
See: https://support.google.com/edu/classroom/answer/7477648

### 4.53.08

Fix coding error in `gam print groups`.

### 4.53.07

In `<CrOSTypeEntity>`, a selection name was changed to make it consistent with other selection names.
If you have scripts that use the previous name, update them to have the current name.
* Previous: `csvcros <FieldName>(:<FieldName>*)`
* Current:  `croscsvdata <FieldName>(:<FieldName>*)`

Handle quotaExceeded errors when deleting members from groups.

Fix coding error in `gam add permissions`.

### 4.53.06

Added new method (`query:orgunitpath:<OrgUnitPath>`) of specifying CrOS OU for backwards compatibility with Jay's version.
```
    <CrOSItem> ::= <CrOSID>|(query:<QueryCrOS>)|(query:orgunitpath:<OrgUnitPath>)|(query <QueryCrOS>)
    <CrOSEntity> ::= <CrOSItem> | <CrOSList> | <FileSelector> | <CSVkmdSelector>
    gam info cros <CrOSEntity> [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
        [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>]
    gam update cros <CrOSEntity> (<CrOSAttribute>+ [quickcrosmove [<Boolean>]])|(action <CrOSAction> [acknowledge_device_touch_requirement])
```
Example: move CrOS devices from one OU to another:
```
    gam update cros query:orgunitpath:/Students/2017 ou /Students/2018
```
The simpler way to do this is:
```
    gam cros_ou /Students/2017 update ou /Students/2018
```

Google has introduced a new, faster method for moving CrOS devices to a new OU. The `quickcrosmove` argument in the
following commands causes Gam to use the new method; if not specified, the previous individual/batch method is used.
In the CrOS update commands, the `quickcrosmove` is applicable only if the OU is the only `<CrOSAttribute>` being updated;
if other `<CrOSAttribute>` are being updated, each CrOS device is updated individually.
In the new method, Google doesn't seem to do any error checking of the CrOS deviceIds, there is no error message
given if invalid CrOS deviceIds are specified.
```
    gam update cros <CrOSEntity> (<CrOSAttribute>+ [quickcrosmove [<Boolean>]])|(action <CrOSAction> [acknowledge_device_touch_requirement])
    gam <CrOSTypeEntity> update (<CrOSAttribute>+ [quickcrosmove [<Boolean>]])|(action <CrOSAction> [acknowledge_device_touch_requirement])
    gam update org|ou <OrgUnitItem> add|move <CrOSTypeEntity> [quickcrosmove [<Boolean>]]
    gam update orgs|ous <OrgUnitEntity> add|move <CrOSTypeEntity> [quickcrosmove [<Boolean>]]
```
If `<Boolean>` is not specified for `quickcrosmove`, the default is True.

### 4.53.05

Improved performance of `gam print group-members` when `recursive noduplicates` is specified.

Added additional error checking for `gam add drivefileacl`.

### 4.53.04

Fix coding error in gam print groups that caused trap.

### 4.53.03

Changed anyparentname to sharedparentname in gam add/copy/update drivefile.

### 4.53.02

Added `members`, `managers`, `owners` arguments to `gam info group` and `gam print group-members` to allow display of specific roles. By default, all members, managers and owners are displayed.
```
    gam info group|groups <GroupEntity> [members] [managers] [owners] [nousers] [noaliases] [groups]
        <GroupFieldName>* [fields <GroupFieldNameList>] [formatjson]
    gam print group-members|groups-members [todrive <ToDriveAttribute>*]
        ([domain <DomainName>] [member <UserItem>])|[group <GroupItem>]|[select <GroupEntity>]
        [members] [managers] [owners] [membernames] <MembersFieldName>*
        [fields <MembersFieldNameList>] [userfields <UserFieldNameList>] [recursive [noduplicates]]
```
Added `sharedparentname` argument to `gam add/copy/update drivefile` to allow specifying a parent folder owned by anyone,
not just the user in the command. This is typically used to specify a shared folder.
```
    <DriveFileAddAttribute> ::=
        <DriveFileAttribute>|
        ignoredefaultvisibility|
        (modifieddate|modifiedtime <Time>)|
        (parentid <DriveFolderID>)|
        (parentname <DriveFolderName>)|
        (sharedparentname <DriveFolderName>)|
        (teamdriveparent <TeamDriveName>)|
        (teamdriveparentid <TeamDriveID>|<DriveFolderID>)|
        (teamdriveparentname <DriveFolderName>)|
        usecontentasindexabletext
    gam <UserTypeEntity> add drivefile [drivefilename <DriveFileName>] <DriveFileAddAttribute>*

    <DriveFileCopyAttribute> ::=
        <DriveFileAttribute>|
        ignoredefaultvisibility|
        (parentid <DriveFolderID>)|
        (parentname <DriveFolderName>)|
        (sharedparentname <DriveFolderName>)|
        (teamdriveparent <TeamDriveName>)|
        (teamdriveparentid <TeamDriveID>|<DriveFolderID>)|
        (teamdriveparentname <DriveFolderName>)
    gam <UserTypeEntity> copy drivefile <DriveFileEntity> [newfilename <DriveFileName>] [recursive [depth <Number>]]
        <DriveFileCopyAttribute>*

    <DriveFileUpdateAttribute> ::=
        <DriveFileAttribute>|
        (addparents <DriveFolderIDList>)|
        (removeparents <DriveFolderIDList>)|
        (parentid <DriveFolderID>)|
        (parentname <DriveFolderName>)|
        (sharedparentname <DriveFolderName>)|
        usecontentasindexabletext
    gam <UserTypeEntity> update drivefile <DriveFileEntity> [copy] [newfilename <DriveFileName>]
        <DriveFileUpdateAttribute>*
```
* `parentid <DriveFolderID>` - Specify parent folder by Id
* `parentname <FolderName>` - Specify parent folder by name, folder is owned by user in command
* `sharedparentname <FolderName>` - Specify parent folder by name, folder is owned by any user
* If none of the parent options are specified, the parent folder is the root folder,

Added commands to import events into calendars; this is useful when you want to import
events from .ics files. Importing events is similar to adding events; the principal difference
is that you must specify an iCalUID. All instances of recurring events will have the same
iCalUID but different event IDs. The import command supports two new attributes to set the
event organizer, but the API doesn't seem to honor the values; the organizer is set to
the calendar owner.

See: https://developers.google.com/google-apps/calendar/v3/reference/events/import
```
    <EventImportAttribute> ::=
        <EventAttribute>|
        (organizername <String>)|
        (organizeremail <EmailAddress>)
    gam calendar|calendars <CalendarEntity> import event icaluid <iCalUID> <EventImportAttribute>+
    gam <UserTypeEntity> import event <CalendarEntity> icaluid <iCalUID> <EventImportAttribute>+
```
Added `maxinstances` argument to `gam info events` to allow display of instances of recurring events.
```
    gam calendar|calendars <CalendarEntity> info events <EventEntity> [maxinstances <Number>]
    gam <UserTypeEntity> info events <CalendarManageEntity> <EventEntity> [maxinstances <Number>]
```
* `maxinstances -1` - Default, display base event
* `maxinstances 0` - Display all instances of a recurring event
* `maxinstances N` - Display first N instances of a recurring event

Added `event_max_results` to `gam.cfg`
```
    event_max_results
        When retrieving lists of Calendar events/event instances from API, how many should be retrieved in each chunk
        Default: 250
```
### 4.53.01

Fix coding error in gam print/show contacts.

### 4.53.00

It's a batch from the past; added command `gam tbatch` to allow Gam batch files to invoke `gam csv` commands.
```
    gam tbatch <FileName>|- [charset <Charset>] [showcmds]
```
In Gam version 4.36.00, multithreading was changed to multiprocessing to increase performance; unfortunately,
this change broke the ability of a Gam batch file to invoke `gam csv` commands. With `tbatch`, multithreading
is again used to process the batch file and `gam csv` commands can be included in the batch file. You should also use
`tbatch` if `auto_batch_min` in `gam.cfg` has a value greater than zero and there are commands in the batch file that would
invoke auto batch processing. If you're not using `gam csv` or `auto_batch_min` is zero, use `gam batch` as performance will be better.

Added `num_tbatch_threads` to `gam.cfg`.
```
    num_tbatch_threads
        Number of threads for gam tbatch
        Default: 2
```
With `gam tbatch` there are potentially 1+num_tbatch_threads*num_threads Gam threads/processes running simultaneously;
exercise caution to avoid overloading your system.

With `gam tbatch`, Gam has no ability to intelligently process redirected stdout/stderr files.
For example, if you execute: `gam redirect stdout ./Batch.out redirect stderr ./Batch.err tbatch Batch.bat`
all of the threads will have stdout set to `./Batch.out` and stderr to `./Batch.err`, but the multiple threads will be
writing to the output files simultaneously. Of course, you can use `redirect` on the commands within the batch file
to precisely control the output.

Added `showcmds` argument to `gam batch` and `gam tbatch` commands; this causes Gam to display each command to stderr
as it is initiated so you can monitor Gam's progress.
```
    gam batch <FileName>|- [charset <Charset>] [showcmds [<Boolean>]]
    gam tbatch <FileName>|- [charset <Charset>] [showcmds [<Boolean>]]
```
If `<Boolean>` is omitted, True is assumed.

If stderr is redirected, the commands will be written to the redirected stderr and to sys.stderr so you can still
monitor Gam's progress on your screen.

Added `print <String>` command that can be embedded in Gam batch files. `<String>` will be written to any
redirected stderr and to sys.stderr.

### 4.52.03

Added `shownames` argument to `gam info vaulthold` to control whether account and org unit names are displayed.
This makes `info` consistent with `show` and `print`.
Additional API calls are required to get the names.
```
    gam info vaulthold|hold <HoldItem> matter <MatterItem> [shownames]
```
### 4.52.02

In the Vault commands, `matters` and `holds` are displayed as Name(ID).

In `gam print holds` the `matterName` column was added.

### 4.52.01

Fixed error in `copy drivefile recursive` where only the first 100 files in a folder were copied.

### 4.52.00

Added arguments to `print aliases` to allow selection of aliases to print.
```
    gam print alias|aliases [todrive <ToDriveAttribute>*] [shownoneditable] [nogroups] [nousers] [query <QueryUser>]
```
By default, all group and user aliases are printed.
* `nogroups` - Print only user aliases
* `nousers` - Print only group aliases
* `query <QueryUser>` - Print aliases for selected users

Use `shownoneditable` to list non-editable alias email addresses; these are typically outside of the account's primary domain or subdomains.

Based on initial code provided by Jay Lee, Google Vault is now supported.
```
    gam create vaulthold|hold corpus drive|groups|mail matter <MatterItem> [name <String>] [query <QueryVaultCorpus>]
        [(accounts|groups|users <EmailItemList>) | (orgunit|ou <OrgUnit>)]
        [starttime <Date>|<Time>] [endtime <Date>|<Time>] 
    gam update vaulthold|hold <HoldItem> matter <MatterItem> [query <QueryVaultCorpus>]
        [([addaccounts|addgroups|addusers <EmailItemList>] [removeaccounts|removegroups|removeusers <EmailItemList>]) | (orgunit|ou <OrgUnit>)]
        [starttime <Date>|<Time>] [endtime <Date>|<Time>] 
    gam delete vaulthold|hold <HoldItem> matter <MatterItem>
    gam info vaulthold|hold <HoldItem> matter <MatterItem>
    gam show vaultholds|holds [matter|matters <MatterItemList>]
    gam print vaultholds|holds [todrive <ToDriveAttribute>*] [matter|matters <MatterItemList>]

    gam create vaultmatter|matter [name <String>] [description <string>]
        [collaborator|collaborators <CollaboratorItemList>]
    gam update vaultmatter|matter <MatterItem> [name <String>] [description <string>]
        [addcollaborator|addcollaborators <CollaboratorItemList>] [removecollaborator|removecollaborators <CollaboratorItemList>]
    gam close vaultmatter|matter <MatterItem>
    gam reopen vaultmatter|matter <MatterItem>
    gam delete vaultmatter|matter <MatterItem>
    gam undelete vaultmatter|matter <MatterItem>
    gam info vaultmatter|matter <MatterItem>
    gam show vaultmatters|matters [basic|full]
    gam print vaultmatters|matters [todrive <ToDriveAttribute>*] [basic|full]
```
* Add Google Vault API to your project; do this manually in the Developer's Console or with the following command if you used Gam to create your project.
```
gam update project
```
* Update authentication; select Vault API and then continue to authorization.
```
gam oauth create
```
### 4.51.09

Code cleanup.

### 4.51.08

Handle httplib2.ServerNotFoundError in callGData and callGAPI.

### 4.51.07

Fix error where `gam csvkmd cros_ous/cros_ous_and_children ...` was not handled properly.

### 4.51.06

Extend `notsuspended` argument of `gam update group <GroupItem> add/sync` to allow suspended users in other groups to be excluded from being added to the group.
```
    gam update group <GroupItem> add [owner|manager|member] [notsuspended] <UserTypeEntity>
    gam update group <GroupItem> sync [owner|manager|member] [notsuspended] <UserTypeEntity>
```
This option is effective for the following values of `<UserTypeEntity>`:
```
    all users|
    group <GroupItem>|
    groups <GroupList>|
    group_users <GroupList> [members] [managers] [owners] [primarydomain] [domains <DomainNameList>] [recursive] end|
    ou|org <OrgUnitPath|ou_and_children|ou_and_child <OrgUnitPath>|
    query <Query>
```

### 4.51.05

Code cleanup.

### 4.51.04

Update googleapiclient library from 1.6.1 to 1.6.2.

Handle additional Team Drive errors.

### 4.51.03

**Suspend/Unsuspend Users**

Added commands to suspend/unsuspend users; these are equivalent to update user with the suspended argument.
```
    gam suspend user <UserItem>
    gam unsuspend user <UserItem>
    gam suspend users <UserTypeEntity>
    gam unsuspend users <UserTypeEntity>
    gam <UserTypeEntity> suspend users
    gam <UserTypeEntity> unsuspend users
```
**Add Drivefile**

When adding a drive file, the fileId will be output along with the name.

### 4.51.02

**Create Course**

Change in 4.51.01 reversed, courses are created in the PROVISIONED state by default.

### 4.51.01

**Print Delegates**

The column headings in `gam print delegates` are controlled by `gam.cfg print_native_names.
*    `print_native_names = false` - Delegator,Delegate,Delegate Email,Status
*    `print_native_names =  true` - User,delegateName,delegateAddress,delegationStatus

### 4.51.00

**Create Course**

Courses are now created in the ACTIVE state, previously they were created in the PROVISIONED state.

**Create Group**

Updated `gam create group` to avoid a Google API issue that generated an error when the group description contains a `<, > or =`.

**Create User**

Added arguments to `gam create user` to allow sending a message with account details to a secondary email address upon successful creation.
```
    gam create user <EmailAddress> <UserAttribute>* [notify <EmailAddress>] [subject <String>] [message <String>|(file <FileName> [charset <CharSet>])]
```
In the subject and message, these strings will be replaced with the specified values:
* `#givenname#` - first/given name
* `#familyname#` - last/family name
* `#email#` - user's email address
* `#user#` - user's email address
* `#username#` - portion of user's email address before @
* `#domain#` - portion of user's email after after @
* `#password#` - password

If subject is not specified, the following value will be used:
*    `Welcome to #domain#`

If message is not specified, the following value will be used:
*    `Hello #givenname# #familyname#,\n\nYou have a new account at #domain#\nAccount details:\n\nUsername\n#user#\n\nPassword\n#password#\n\n
    Start using your new account by signing in at\nhttps://www.google.com/accounts/AccountChooser?Email=#user#&continue=https://apps.google.com/user/hub\n`

If you want a language/organization specific message, use a template file: `message file <FileName> [charset <CharSet>]`

The email is sent from the admin user identified in oauth2.txt, `gam oauth info` will show the value.
Gam gets no indication as to the status of the message delivery; the admin user user will get a non-delivery receipt if the message could not be sent to the `notify <EmailAddress>`.

**Print Delegates**

The column headings for `gam print delegates` were changed to match Jay Lee's Gam. The Delegation ID column was dropped as it was redundant.
Old: Delegator,Delegate,Delegate Email,Delegation ID,Status
New: User,delegateName,delegateAddress,delegationStatus

**Print Groups/Orgs**

A variable, `print_native_names` (default value is False), has been added to `gam.cfg` to control the field names used in `gam print groups/orgs`.
When true, the native Directory API field names are used; when false, Gam specific field names are used. When true, the field names output in `gam print groups/orgs` will match the fields names output in `gam info group/org`.

* Groups:
*    `print_native_names = false` - Email,ID,Name,Description,DirectMembersCount,Aliases,NonEditableAliases,Admin_Created
*    `print_native_names =  true` - email,id,name,description,directMembersCount,aliases,nonEditableAliases,adminCreated
* Orgs:
*    `print_native_names = false` - Path,ID,Parent,ParentID,Name,Description,InheritanceBlocked
*    `print_native_names =  true` - orgUnitPath,OrgUnitId,parentOrgUnitPath,parentOrgUnitId,name,description,blockInheritance

Added `showparent` argument to `gam print orgs`.
```
    gam print orgs|ous [todrive <ToDriveAttribute>*] [showparent] [toplevelonly] [fromparent <OrgUnitItem>]
        [allfields|<OrgUnitFieldName>*|(fields <OrgUnitFieldNameList>)] [convertcrnl]
```
By default, `gam print orgs` prints all child org units of /; if `fromparent <OrgUnitItem>` is specified, gam prints all child org units of `<OrgUnitItem>`.
The `showparent` argument causes the parent org unit, / or `fromparent <OrgUnitItem>`, to be printed as well.

Previously, if no fields were specified, only the Path field was displayed. Now, the default fields printed are:
* `print_native_names = false` - Path,ID,Name,ParentID.
* `print_native_names = true` - orgUnitPath,orgUnitId,name,orgUnitParentId.

**Update Mobile**

Eliminated `model`, `os` and `useragent` arguments from `gam update mobile` as the Directory API no longer supports them.

**Print Mobile**

Added arguments to `gam info/print mobile` to allow field specification.
```
    <MobileFieldName> ::=
        adbstatus|
        applications|
        basebandversion|
        bootloaderversion|
        brand|
        buildnumber|
        defaultlanguage|
        developeroptionsstatus|
        devicecompromisedstatus|
        deviceid|
        devicepasswordstatus|
        email|
        encryptionstatus|
        firstsync|
        hardware|
        hardwareid|
        imei|
        kernelversion|
        lastsync|
        managedaccountisonownerprofile|
        manufacturer|
        meid|
        model|
        name|
        networkoperator|
        os|
        otheraccountsinfo|
        privilege|
        releaseversion|
        resourceid|
        securitypatchlevel|
        serialnumber|
        status|
        supportsworkprofile|
        type|
        unknownsourcesstatus|
        useragent|
        wifimacaddress

    <MobileFieldNameList> ::= "<MobileFieldName>(,<MobileFieldName>)*"

    <MobileOrderByFieldName> ::=
        deviceid|email|lastsync|model|name|os|status|type

    gam info mobile <MobileEntity>
        [basic|full|allfields] <MobileFieldName>* [fields <MobileFieldNameList>]
    gam print mobile [todrive <ToDriveAttribute>*] [query <QueryMobile>]
        [orderby <MobileOrderByFieldName> [ascending|descending]]
        [basic|full|allfields] <MobileFieldName>* [fields <MobileFieldNameList>]
        [delimiter <Character>] [appslimit <Number>] [listlimit <Number>]
```
The `email`, `name` and `otheraccountsinfo` fields can have multiple values; the `listlimit` argument controls how these fields are displayed.
* `listlimit -1` - print no values for the field
* `listlimit 0` - print all values for the field
* `listlimit 1` - print one value for the field, default
* `listlinit N` - print the first N values for the field

The `applications` field can have multiple values; the `appslimit` argument controls how this field is displayed.
* `appslimit -1` - print no values for the field, default
* `appslimit 0` - print all values for the field
* `appslinit N` - print the first N values for the field

`delimiter <Character>` - The items in the `applications`, `email`, `name` and `otheraccountsinfo` fields are separated by `<Character>`, it defaults to the value of `csv_output_field_delimiter` in `gam.cfg`.

### 4.50.11

When `gam copy drivefile` is copying a folder and the `parentname <DriveFolderName>` option is specified, the folder is copied to the root folder,
not `<DriveFolderName>`; this has been corrected.

Added `depth <Number>` argument to `gam copy drivefile` to control folder copying.
```
    gam <UserTypeEntity> copy drivefile <DriveFileEntity> [newfilename <DriveFileName>] [recursive [depth <Number>]]
        [parentid <DriveFolderID>] [parentname <DriveFolderName>]
        [teamdriveparentid <DriveFolderID>] [teamdriveparent <TeamDriveName>] [teamdriveparentname <DriveFolderName>]
```
To copy a folder, you must specify the `recursive` argument; this copies the folder and all of its descendants to the new location.
Specifying `depth <Number>` allows you to specify that you do not want to copy all descendants but only decendants to the specified depth.
* depth -1 - copy the folder and all descendants, default
* depth 0 - copy the folder and no descendants
* depth 1 - copy the folder and its immediate descendants
* depth N - copy the folder and N levels of descendants

Added arguments to `gam add/copy drivefile` to allow adding/copying files to Team Drives.
```
    <DriveFileAddAttribute> ::=
        <DriveFileAttribute>|
        ignoredefaultvisibility|
        (modifieddate|modifiedtime <Time>)|
        (parentid <DriveFolderID>)|
        (parentname <DriveFolderName>)|
        (teamdriveparent <TeamDriveName>)|
        (teamdriveparentid <TeamDriveID>|<DriveFolderID>)|
        (teamdriveparentname <DriveFolderName>)|
        usecontentasindexabletext
    <DriveFileCopyAttribute> ::=
        <DriveFileAttribute>|
        ignoredefaultvisibility|
        (parentid <DriveFolderID>)|
        (parentname <DriveFolderName>)|
        (teamdriveparent <TeamDriveName>)|
        (teamdriveparentid <TeamDriveID>|<DriveFolderID>)|
        (teamdriveparentname <DriveFolderName>)
    gam <UserTypeEntity> add drivefile [drivefilename <DriveFileName>] <DriveFileAddAttribute>*
    gam <UserTypeEntity> copy drivefile <DriveFileEntity> [newfilename <DriveFileName>] [recursive [depth <Number>]] <DriveFileCopyAttribute>*
```
To add/copy a file to the root folder of a Team Drive, specify one of the following arguments:
```
    teamdriveparentid <TeamDriveID> - <TeamDriveID> identifies a Team Drive by ID
    teamdriveparent <TeamDriveName> - <TeamDriveName> identifies a Team Drive by name
```
To add/copy a file to a folder by identified by name on a Team Drive, specify one of the following arguments and the third argument:
```
    teamdriveparentid <TeamDriveID> - <TeamDriveID> identifies a Team Drive by ID
    teamdriveparent <TeamDriveName> - <TeamDriveName> identifies a Team Drive by name
    teamdriveparentname <DriveFolderName> - <DriveFolderName> identifies a folder on the Team Drive identified by the previous argument
```
To add/copy a file to a folder identified by ID on a Team Drive, specify the following argument:
```
    teamdriveparentid <DriveFolderID> - <DriveFolderID> identifies a drive folder on a Team Drive
```

### 4.50.10

Handle international characters in socket error message.

### 4.50.09

Sort rows in gam report customer.

### 4.50.08

Fix error when redirecting stdout with gam loop.

### 4.50.07

Improve getUsersToModify memory use.

### 4.50.06

Error handling cleanup.

### 4.50.05

Fix issue where gam org "/" ... fails when a domain has a very large number of users.

### 4.50.04

Added additional query shortcuts.
```
    <DriveFileQueryShortcut> ::=
        all_files | all_folders | all_google_files | all_non_google_files | all_items |
        my_files | my_folders | my_google_files | my_non_google_files | my_items |
        others_files | others_folders | others_google_files | others_non_google_files | others_items |
        writable_files
    <TeamDriveFileQueryShortcut> ::=
        all_files | all_folders | all_google_files | all_non_google_files | all_items
```
Keyword to query mappings:
* all_files - "mimeType != application/vnd.google-apps.folder"
* all_folders - "mimeType = application/vnd.google-apps.folder"
* all_google_files - "mimeType != application/vnd.google-apps.folder and mimeType contains 'vnd.google'"
* all_non_google_files - "not mimeType contains 'vnd.google'"
* all_items - "" (An empty query specifies all files and folders)
* my_files - "'me' in owners and mimeType != application/vnd.google-apps.folder"
* my_folders - "'me' in owners and mimeType = application/vnd.google-apps.folder"
* my_google_files - "'me' in owners and mimeType != application/vnd.google-apps.folder and mimeType contains 'vnd.google'"
* my_non_google_files - "'me' in owners and not mimeType contains 'vnd.google'"
* my_items - "'me' in owners"
* others_files - "not 'me' in owners and mimeType != application/vnd.google-apps.folder"
* others_folders - "not 'me' in owners and mimeType = application/vnd.google-apps.folder"
* others_google_files - "not 'me' in owners and mimeType != application/vnd.google-apps.folder and mimeType contains 'vnd.google'"
* others_non_google_files - "not 'me' in owners and not mimeType contains 'vnd.google'"
* others_items - "not 'me' in owners"
* writable_files - "'me' in writers and mimeType != application/vnd.google-apps.folder"

### 4.50.03

Added sorting capability to the following commands.
```
    gam <UserTypeEntity> show drivefileacl <DriveFileEntity> [showtitles] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
    gam <UserTypeEntity> print drivefileacls <DriveFileEntity> [todrive <ToDriveAttribute>*]> [oneitemperrow] [showtitles] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
    gam <UserTypeEntity> show filerevisions <DriveFileEntity> [select <DriveFileRevisionIDEntity>] [previewdelete]
        [showtitles] [<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
    gam <UserTypeEntity> print filerevisions <DriveFileEntity> [todrive <ToDriveAttribute>*] [oneitemperrow] [select <DriveFileRevisionIDEntity>] [previewdelete]
        [showtitles] [<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
    gam <UserTypeEntity> show fileinfo <DriveFileEntity> [filepath] [allfields|<DriveFieldName>*|(fields <DriveFieldNameList>)] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
    gam <UserTypeEntity> show filepath <DriveFileEntity> (orderby <DriveFileOrderByFieldName> [ascending|descending])*
```
Added `print filepath` command. `gam print/show filepath` require multiple API calls per file to construct the filepath, plan your use accordingly.
```
    gam <UserTypeEntity> print filepath <DriveFileEntity> [todrive <ToDriveAttribute>*] [oneitemperrow] (orderby <DriveFileOrderByFieldName> [ascending|descending])*
```
Several shortcuts have been introduced to allow specifying basic Drive file queries.
* They can be used in any command that uses `<DriveFileEntity>`.
* They can not be used in the `select <DriveFileEntityListTree>` option of `gam print filelist/filetree`.
* The shortcuts can be used as standalone arguments to `gam print filelist`.
```
    <DriveFileQueryShortcut> ::= all_files | all_folders | all_items | my_files | my_folders | my_items | others_files | others_folders | others_items
    <TeamDriveFileQueryShortcut> ::= all_files | all_folders | all_items
    <DriveFileEntity> ::=
        <DriveFileIDEntity> |
        <DriveFileNameEntity> |
        <DriveFileQueryEntity> |
        <DriveFileQueryShortcut> |
        root |
        <TeamDriveIDEntity> [<TeamDriveFileQueryShortcut>] |
        <TeamDriveNameEntity> [<TeamDriveFileQueryShortcut>] |
        <TeamDriveFileNameEntity> |
        <TeamDriveFileQueryEntity> |
        <FileSelector> | <CSVkmdSelector> | <CSVSubkeySelector> | <CSVDataSelector>
```
Keyword to query mappings:
* all_files - "mimeType != application/vnd.google-apps.folder"
* all_folders - "mimeType = application/vnd.google-apps.folder"
* all_items - "" (An empty query specifies all files and folders)
* my_files - "'me' in owners and mimeType != application/vnd.google-apps.folder"
* my_folders - "'me' in owners and mimeType = application/vnd.google-apps.folder"
* my_items - "'me' in owners"
* others_files - "not 'me' in owners and mimeType != application/vnd.google-apps.folder"
* others_folders - "not 'me' in owners and mimeType = application/vnd.google-apps.folder"
* others_items - "not 'me' in owners"

Examples:
* Show ACls for folders not owned by the user: `gam user testuser@domain.com show drivefileacls others_folders`
* Print revisions for files owned by the user: `gam user testuser@domain.com print filerevisions my_files one_item_per_row`
* Print a file list of all of the users folders: `gam user testuser@domain.com print filelist my_folders`

### 4.50.02

Added argument `oneitemperrow` to print `drivefileacls`.
```
    gam <UserTypeEntity> print drivefileacls <DriveFileEntity> [showtitles] [oneitemperrow] [todrive <ToDriveAttribute>*]
```
With `print drivefileacls`, by default the ACLs selected for display are all output on one line as a repeating item with the matching file id.
When `oneitemperrow` is specified, each ACL is output on a separate row with the matching file id. This simplifies processing the CSV file with subsequent Gam commands.

Enhanced commands for managing Drive file revisions. The `info filerevisions` command was deleted as the enhancements to `show filerevisions` made it superfluous. You can now select sets of revisions to process. For `delete filerevisions`, the selection is required, for print and show it is optional; if not specified, all file revisions are processed.
```
    <DriveFileRevisionID> ::= <String>
    <DriveFileRevisionIDList> ::= "<DriveFileRevisionID>(,<DriveFileRevisionID>)*"
    <DriveFileRevisionIDEntity> ::=
        (<DriveFileRevisionID>) | (id <DriveFileRevisionID>) | (id:<DriveFileRevisionID>) | (ids <DriveFileRevisionIDList>) | (ids:<DriveFileRevisionIDList>) |
        (first|last|allexceptfirst|allexceptlast <Number>) |
        (before|after <Time>) | (range <Time> <Time>)
```
`<DriveFileRevisionIDEntity>` can select specific revisions by ID or can select revisions by position in the list or by modification date.
* `first <Number>` - process the first `<Number>` revisions.
* `last <Number>` - process the last `<Number>` revisions.
* `allexceptfirst <Number>` - process all revisions except the first `<Number>` revisions.
* `allexceptlast <Number>` - process all revisions except the last `<Number>` revisions.
* `before <Time>` - process all revisions with a modification date before `<Time>`.
* `after <Time>` - process all revisions with a modification date equal to or after `<Time>`.
* `range <Time> <Time>` - process all revisions with a modification date equal to or after the first `<Time>` and before the second `<Time>`.
```
    gam <UserTypeEntity> delete filerevisions <DriveFileEntity> select <DriveFileRevisionIDEntity> [previewdelete]
        [showtitles] [doit] [max_to_delete <Number>]
```
* `showtitles` - output file title as well as file id in messages; this requires an additional API call per file.
* `previewdelete` - output revisions to be deleted but do not delete them
* `doit` - no revisions are deleted unless doit is specified
* `max_to_delete <Number>` - no revisions are deleted if the number of revisions to delete exceeds `<Number>`; the default value is one. Set `<Number>` to 0 for no limit.

When deleting revisions, the last remaining revision can not be deleted. If the `<Number>` or `<Time>` selections identify all of the revisions for a file,
the following adjustments are made:
* `first <Number>` - leave the latest revision
* `last <Number>` - leave the earliest revision
* `allexceptfirst <Number>` - not applicable, can't select all revisions
* `allexceptlast <Number>` -  not applicable, can't select all revisions
* `before <Time>` - leave the latest revision
* `after <Time>` - leave the earleist revision
* `range <Time> <Time>` - leave the earliest revision
```
    <RevisionsFieldName> ::=
        filesize|
        id|
        keepforever|
        lastmodifyinguser|
        lastmodifyingusername|
        md5checksum|
        mimetype|
        modifieddate|
        modifiedtime|
        originalfilename|
        pinned|
        published|
        publishedauto|
        publishedoutsidedomain|
        size

    gam <UserTypeEntity> show filerevisions <DriveFileEntity> [select <DriveFileRevisionIDEntity>] [previewdelete]
        [showtitles] [<DriveFieldName>*|(fields <DriveFieldNameList>)]
    gam <UserTypeEntity> print filerevisions <DriveFileEntity> [todrive <ToDriveAttribute>*] [select <DriveFileRevisionIDEntity>] [previewdelete]
        [showtitles] [oneitemperrow] [<DriveFieldName>*|(fields <DriveFieldNameList>)]
```
When `select <DriveFileRevisionIDEntity>` is omitted, all revisions are displayed. When `select <DriveFileRevisionIDEntity>`is specified, `previewdelete` will make the list of revisions displayed match the list that would be processed by `delete filerevisions`.

* `showtitles` - output file title as well as file id in output; this requires an additional API call per file.

With `print filerevisions`, by default the revisions selected for display are all output on one line as a repeating item with the matching file id. When `oneitemperrow` is specified, each revision is output on a separate row with the matching file id. This simplifies processing the CSV file with subsequent Gam commands.

### 4.50.01

Extended commands for managing Drive file revisions.
```
    gam <UserTypeEntity> delete filerevision <DriveFileEntity> <DriveFileRevisionID> [showtitles]
    gam <UserTypeEntity> info filerevision <DriveFileEntity> <DriveFileRevisionID> [showtitles]
    gam <UserTypeEntity> show filerevisions <DriveFileEntity> [showtitles]
    gam <UserTypeEntity> print filerevisions <DriveFileEntity> [todrive <ToDriveAttribute>*] [showtitles]
```
### 4.50.00

This version of Gam has two major areas of change: a new version of the Google Drive API is used and Team Drives are supported.

## Google Drive API ##

All Google Drive API calls have been converted from v2 to v3, see: https://developers.google.com/drive/v3/web/migration
Many of the changes are internal to Gam and have no visible effect. Google has modified/renamed many field names and these will affect scripts that parse the output from `gam print/show drivesettings/drivefileacls/fileinfo/filelist/filerevisions`. Additionally, Google has dropped some fields and their values are no longer available. On input, Gam accepts both the old and new field names.

A variable, `drive_v3_native_names` (default value is False), has been added to `gam.cfg` to control the field names on output: when True, the v3 native field names are used; when False, the v3 native field names are mapped to the v2 field names.

If you have scripts that process the output from these print commands, you may have to make modifications to your scripts.
Run your print/show commands with a previous version of Gam and save the output.
With drive_v3_native_names = False, run your print/show commands with this version of Gam and compare the output to that saved in the previous run;
modify your scripts that process the output as appropriate.

There is a cost to mapping the v3 field names back to the v2 field names; you can avoid this cost by setting drive_v3_native_names = True,
running your print/show commands, comparing the output and making the appropriate script modifications.
```
print/show drivesettings
Dropped fields:
        DRIVE
        GMAIL
        PHOTOS
        domainSharingPolicy
        lauguageCode
Renamed fields (Old->New):
        name->displayName,
        quotaBytesTotal->limit
        quotaBytesUsed->usageInDrive
        quotaBytesUsedAggregate->usage
        quotaBytesUsedInTrash->usageInDriveTrash

print/show drivefileacls
Dropped fields:
        authKey
Renamed fields (Old->New):
        name->displayName
        withLink->allowFileDiscovery

print/show fileinfo/filelist
Dropped fields:
        defaultOpenWithLink
        embedLink
        exportLinks
        labels(hidden)
        markedViewedByMeDate
        openWithLinks
        selfLink
        parents(isRoot)
        parents(parentLink)
        parents(selfLink)
        permissions(selfLink)
        selfLink
        userPermission(selfLink)
Renamed fields (Old->New):
        alternateLink->webViewLink
        capabilities(canChangeRestrictedDownload)->capabilities(canChangeViewersCanCopyContent)
        createdDate->createdTime
        expirationDate->expirationTime
        fileSize->size
        lastViewedByMeDate->viewedByMeTime
        modified->modifiedByMe
        modifiedByMeDate->modifiedByMeTime
        modifiedDate->modifiedTime
        restricted->viewersCanCopyContent
        sharedWithMeDate->sharedWithMeTime
        title->name
        trashedDate->trashedTime
        viewed->viewedByMe
        withLink->allowFileDiscovery

print/show filerevisions
Dropped fields:
        exportLinks
        publishedLink
        selfLink
Renamed fields (Old->New):
        fileSize->size
        isAuthenticatedUser->me
        modifiedDate->modifiedTie
        picture.url->photoLink
        pinned->keepForever
```
The parents field of a file has undergone the most change. In Drive v2 it was a list of compound items with three sub-fields per item: id, isRoot, parentLink.
In Drive v3 the parents field is a list of simple items, the parent ids. The following examples show how the parents field is output in a CSV file for a file with two parents.
```
Previous versions of Gam:
Owner,title,parents,parents.0.isRoot,parents.0.id,parents.0.parentLink,parents.1.isRoot,parents.1.id,parents.1.parentLink
testuser@domain.com,TestFile,2,True,PPPP1111,https://www.googleapis.com/drive/v2/files/PPPP1111,False,PPPP2222,https://www.googleapis.com/drive/v2/files/PPPP2222

Current version of Gam with drive_v3_name_names = false
Owner,title,parents,parents.0.id,parents.1.id
testuser@domain.com,TestFile,2,PPPP1111,PPPP2222

Current version of Gam with drive_v3_name_names = true
Owner,name,parents
testuser@domain.com,TestFile,PPPP1111 PPPP2222
```
## TeamDrive ##

Added commands to directly manipulate Team Drives.
```
    <TeamDriveID> ::= <String>
    <TeamDriveName> ::= <String>
    <TeamDriveEntity> ::= <TeamDriveID> | (teamdriveid <TeamDriveID>) | (teamdriveid:<TeamDriveID>) | (teamdrive <TeamDriveName>) | (teamdrive:<TeamDriveName>)

    gam <UserTypeEntity> create teamdrive <Name> [themeid <String>]
    gam <UserTypeEntity> update teamdrive <TeamDriveEntity> [name <Name>] [themeid <String>]
    gam <UserTypeEntity> delete teamdrive <TeamDriveEntity>
    gam <UserTypeEntity> info teamdrive <TeamDriveEntity>
    gam <UserTypeEntity> print teamdrives [todrive <ToDriveAttribute>*]
    gam <UserTypeEntity> show teamdrives
```
The Team Drive theme IDs are available with `gam <UserTypeEntity> show drivesettings`.

Added support for Team Drives to various drive commands.

A Google Drive (My Drive) can be accessed by its ID or by the identifier root.
A Team Drive can be accessed by its ID or name. This latter capability is supplied by Gam as the Drive API
considers all Team Drives to have the same name, Team Drive; the name you specify when creating a Team Drive
is not used by the Drive API.

The user that creates a Team Drive is given the permission role organizer for the Team Drive;
to manage permission roles for other users for the Team Drive itself, the `drivefileacl` commands are used.
These commands must be issued by a user with permission role organizer.
For these commands, `<DriveFileEntity>` is extended:
```
    <TeamDriveIDEntity> ::= (teamdriveid <DriveFileItem>) | (teamdriveid:<DriveFileItem>)
    <TeamDriveNameEntity> ::= (teamdrive <TeamDriveName>) | (teamdrive:<TeamDriveName>)
    <DriveFileEntity> ::=
        <TeamDriveIDEntity> |
        <TeamDriveNameEntity>

    gam <UserTypeEntity> add drivefileacl <DriveFileEntity> anyone|(user <UserItem>)|(group <GroupItem>)|(domain <DomainName>)
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])] [expiration <Time>] [sendemail] [emailmessage <String>] [showtitles]
    gam <UserTypeEntity> update drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail>
        (role <DriveFileACLRole>) [withlink|(allowfilediscovery|discoverable [<Boolean>])] [expiration <Time>] [removeexpiration [<Boolean>]] [showtitles]
    gam <UserTypeEntity> delete drivefileacl <DriveFileEntity> <DriveFilePermissionIDorEmail> [showtitles]
    gam <UserTypeEntity> show drivefileacl <DriveFileEntity> [showtitles]
    gam <UserTypeEntity> print drivefileacl <DriveFileEntity> [todrive <ToDriveAttribute>*] [showtitles]
```
To manage permission roles for files/folders on a Team Drive, `<DriveFileEntity>` is extended:
```
    <TeamDriveFileNameEntity> ::= (teamdrivefilename <DriveFileName>) | (teamdrivefilename:<DriveFileName>)
    <TeamDriveFileQueryEntity> ::= (teamdrivequery <QueryDriveFile>) | (teamdrivequery:<QueryDriveFile>)
    <DriveFileEntity> ::=
        <TeamDriveFileNameEntity> |
        <TeamDriveFileQueryEntity>
```
When adding/updating/copying files/folders on Team Drives, `<DriveFileAttribute>` is extended to support Team Drives.
```
   <DriveFileAttribute> ::=
        (teamdriveparent <TeamDriveName>)|
        (teamdriveparentid <DriveFolderID>)|
        (teamdriveparentname <DriveFolderName>)
```
If the parent is the top level of the Team Drive, use: `teamdriveparent <TeamDriveName>`
If you know the ID of the parent folder, use: `teamdriveparentid <DriveFolderID>`
If the parent is some folder on the Team Drive, use: `teamdriveparentname <DriveFolderName>`

To display information about Team Drives and Team Drive files, `<DriveFileEntity>` is extended:
```
    <TeamDriveIDEntity> ::= (teamdriveid <DriveFileItem>) | (teamdriveid:<DriveFileItem>)
    <TeamDriveNameEntity> ::= (teamdrive <TeamDriveName>) | (teamdrive:<TeamDriveName>)
    <TeamDriveFileNameEntity> ::= (teamdrivefilename <DriveFileName>) | (teamdrivefilename:<DriveFileName>)
    <TeamDriveFileQueryEntity> ::= (teamdrivequery <QueryDriveFile>) | (teamdrivequery:<QueryDriveFile>)
    <DriveFileEntity> ::=
        <TeamDriveIDEntity> |
        <TeamDriveNameEntity> |
        <TeamDriveFileNameEntity>|
        <TeamDriveFileQueryEntity>
    gam <UserTypeEntity> show fileinfo <DriveFileEntity> [filepath] [allfields|<DriveFieldName>*|(fields <DriveFiledNameList>)]
    gam <UserTypeEntity> show filerevisions <DriveFileEntity>
    gam <UserTypeEntity> show filepath <DriveFileEntity>
```
To display a file tree for a Team Drive, `select <DriveFileEntity>` is extended:
```
    <DriveFileEntity> ::=
        <TeamDriveIDEntity> |
        <TeamDriveNameEntity> |
        <TeamDriveFileNameEntity>

    gam <UserTypeEntity> show filetree [anyowner|(showownedby any|me|others)]
        [select <DriveFileEntity>|orphans] [depth <Number>] (orderby <DriveOrderByFieldName> [ascending|descending])*
```
To display a file list for a Team Drive, `select <DriveFileEntity>` is extended:
```
    <DriveFileEntity> ::=
        <TeamDriveIDEntity> |
        <TeamDriveNameEntity> |
        <TeamDriveFileNameEntity> |
        <TeamDriveFileQueryEntity>
```
To display a file list that spans Team Drives, use the `corpora <CorporaAttribute>` option.
```
    CorporaAttribute> ::= allteamdrives|domain|user
```
`allteamdrives`: Lists files that the user has accessed and all Team Drives in which they are a member.
`domain`: Lists files that are shared to the domain, including both Team Drive and non-Team Drive files.
`user`: Lists files that the user has accessed, including both Team Drive and non-Team Drive files.
```
    gam <UserTypeEntity> print|show filelist [todrive <ToDriveAttribute>*] [corpora <CorporaAttribute>] [anyowner|(showownedby any|me|others)]
        [query <QueryDriveFile>] [fullquery <QueryDriveFile>]
        [select <DriveFileEntity>|orphans] [depth <Number>] (orderby <DriveOrderByFieldName> [ascending|descending])*
        [filepath] [allfields|<DriveFieldName>*|(fields <DriveFiledNameList>)] [delimiter <Character>]
```
To delete empty folders on a Team Drive, the `delete emptydrivefolders` command has been extended.
```
    gam <UserTypeEntity> delete emptydrivefolders [<TeamDriveEntity>]
```
To empty the trash on a Team Drive, the `empty drivetrash` command has been extended.
```
    gam <UserTypeEntity> empty drivetrash [<TeamDriveEntity>]
```
The following commands are not applicable to Team Drives.
```
    gam <UserTypeEntity> transfer drive <UserItem> [keepuser]
    gam <UserTypeEntity> transfer ownership <DriveFileEntity> <UserItem> [includetrashed] (orderby <DriveOrderByFieldName> [ascending|descending])* [preview] [filepath] [todrive <ToDriveAttribute>*]
    gam <UserTypeEntity> claim ownership <DriveFileEntity> [skipids <DriveFileEntity>] [skipusers <UserTypeEntity>] [subdomains <DomainNameEntity>] [includetrashed] [restricted [<Boolean>]] [writerscantshare [<Boolean>]] [preview] [filepath] [todrive <ToDriveAttribute>*]
    gam <UserTypeEntity> collect orphans (orderby <DriveOrderByFieldName> [ascending|descending])*
        [targetuserfoldername <DriveFileName>] [preview] [todrive <ToDriveAttribute>*]
```
### 4.44.53

Modified progress messages in `gam claim ownership` to match those in `gam transfer ownership`.

### 4.44.52

When `all users` is specified with `gam info users`, suspended users are now included.

### 4.44.51

Courtesy of Jay, show detailed license counts for `gam info customer/domain/instance`.

### 4.44.50

Fix bug affecting internationalized headers in `gam print/show messages`.

### 4.44.49

Handle incorrectly encoded internationalized headers in `gam print/show messages`.

### 4.44.48

Updated `gam create group` to avoid Google API issue that generated an error when the group description contains a newline.

### 4.44.47

Updated `gam create/update group` to use update semantics for group settings to avoid unexpected results due to Google issue #32460496.

### 4.44.46

Placed name at top of permissions section for `gam show fileinfo`.

### 4.44.45

Handle internationalized headers in `gam print/show messages`.

### 4.44.44

Process text/rfc822-headers in `gam print/show messages` when `showbody` is specified.

### 4.44.43

When collecting orphaned files into a target folder, only orphaned files owned by the user are collected.

### 4.44.42

Fix bug in `gam add/update drivefileacl` where role commenter was not properly handled.

### 4.44.41

Update `gam print drivesettings` to handle teamDriveThemes columns.

### 4.44.40

Added arguments to `show messages/threads` to display plain text attachments. Selected attachments can be shown by specifying an `attachmentnamepattern`.
```
    gam <UserTypeEntity> show messages|threads (((query <QueryGmail>) (matchlabel <LabelName>) [or|and])* [quick|notquick] [max_to_show|max_to_process <Number>] [includespamtrash])|(ids <MessageIDEntity>)
        [headers <String>] [showlabels] [showbody] [showsize] [showsnippet] [showattachments [attachmentnamepattern <RegularExpression>]]
```

* Show all attachments: `gam user testuser@domain.com show messages showattachments`
* Show attachments named sample.txt: `gam user testuser@domain.com show messages showattachments attachmentnamepattern "sample.txt"`
* Show attachments with 2017 in their name: `gam user testuser@domain.com show messages showattachments attachmentnamepattern ".*2017.*"`

### 4.44.39

When collecting orphaned files into a target folder, the folder is not created unless orphaned files are located.

### 4.44.38

Fix bug with `print/show messages` when `showbody` is specified.

Added command to collect a users orphaned Drive files/folders into a single folder.
Only orphaned files not in the trash are processed.
```
    gam <UserTypeEntity> collect orphans (orderby <DriveOrderByFieldName> [ascending|descending])*
        [targetuserfoldername <DriveFileName>] [preview] [todrive <ToDriveAttribute>*]
```
* `(orderby <DriveOrderByFieldName> [ascending|descending])*` - Specify the order in which files are processed.
* `[targetuserfoldername <DriveFileName>]` - This is the parent folder name for the orphaned files; the default is `"#user# orphaned files"`.
In this string, `#user#` and `#email#` will be replaced by the source user email address, `#username#` will be replaced by the source user mail address without the domain.
* `[preview]` - If `preview` is specified, no files are collected; a CSV file listing the files to be collected is output.
* `[todrive <ToDriveAttribute>*]` - Specifies that the CSV file be written to Google Drive.

Example:
Collect a users orphaned files into the folder "Orphans - testuser@domain.com" on their Drive.

```gam user testuser@domain.com collect orphans targetuserfoldername "Orphans - #user#"```

### 4.44.37

Following Jay's suggestion, `gam delete token` now reports an error if you attempt to delete a non-existent token.

`gam print/show messages` now prints the original message when you get a non-delivery message from Google.

### 4.44.36

Fix bug with print/show messages when showbody is specified.

### 4.44.35

Handle ERROR: 403: domainPolicy - The domain policy has disabled third-party Drive apps

### 4.44.34

Added `charset` option to `file` option of `note` option of `<ContactAttribute>`.
Added `charset` option to `file` option of `note` option of `<UserAttribute>`.
```
    <ContactAttribute> ::=
        ...
        (note <String>|(file <FileName> [charset <Charset>]))|
        ...
    <UserAttribute> ::=
        ...
        (note|notes clear|([text_plain|text_html] <String>|(file <FileName> [charset <Charset>])))|
        ...
    gam update contact 1234 note file contact1234notes.txt charset UTF-8
    gam update user testuser@domain.com note file testusernotes.txt charset UTF-8
```
### 4.44.33

Added `never_time` to `gam.cfg` to specify the value to be substituted whenever a Google datetime variable
has the value "1970-01-01T00:00:00.000Z"; the default value is 'Never'.
* To keep the Google value: `never_time = 1970-01-01T00:00:00.000Z`
* To use some other date/time value: `never_time = 1999-12-31T23:59:59.999Z`
* To use some distinguished value: `never_time = 0`
* To continue using Never: `never_time = Never`

Improved Unicode character handling for `gam csv` and Windows.

### 4.44.32
Update `gam create project` with Jay's latest changes: client_secrets.json and oauth2service.json must not exist;
Client ID and Client Secret are validated.

Fix `gam show labels display basename` to properly handle labels with embedded slashes.

### 4.44.31
Handle additional OAuth error.
### 4.44.30
Added display argument to `gam show labels` to allow choice of data to display.

`gam <UserTypeEntity> show labels|label [onlyuser [<Boolean>]] [showcounts [<Boolean>]] [nested [<Boolean>]] [display allfields|basename|fullname]`

* If `display` is not specified or `display allfields` is specified, the full name of the label and the fields (type, id, labelListVisibility, messageListVisibility) are displayed.
* If `showCounts` is specified, the fields (messagesTotal, messagesUnread, threadsTotal, threadsUnread) are also displayed.
* If `display fullname` is specified, the full name of the label, and no other fields, is displayed.
* If `display basename` is specified, the base name (rightmost component) of the label, and no other fields, is displayed.
* The `display fullname/basename` options are most useful in conjunction with `nested`.
### 4.44.29
`gam show labels` now prints labels sorted by type (system, user) and name making it much easier to read.

Added `nested` argument to `gam show labels`; this causes nested labels to be indented under their parent label
to allow the hierarchy to be more clearly visible.

`gam <UserTypeEntity> show labels|label [onlyuser [<Boolean>]] [showcounts [<Boolean>]] [nested [<Boolean>]]`

For the `onlyuser`, `showcounts` and `nested` arguments, if `<Boolean>` is omitted, True is assumed.

Added `buildpath` argument to gam add label; this causes Gam to build all components of a multi-level label.

`gam <UserTypeEntity> [add] label|labels <String> [messagelistvisibility hide|show] [labellistvisibility hide|show|showifunread] [buildpath [<Boolean>]]`

* If `buildpath` is omitted or set to False, all parent labels in a multi-level label must be present for the add to succeed.
* If `buildpath` is present and `<Boolean>` is omitted or set to True, all parent labels in a multi-level label are created
as necessary for the add to succeed.

Example: `gam user user@domain.com add label "Top/Middle/Bottom" buildpath`
### 4.44.28
Fix bug when deleting/updating label containing accented characters.
### 4.44.27
Optimized `gam print printjobs` and `gam printjob fetch` when `olderthan/newerthan <PrintJobAge>` is specified so that
additional printjobs are not downloaded from Google once a printjob out of range is encountered. For `newerthan`, this works because the printjobs are downloaded in reverse chronological order; once a printjob is found to be older
than the `newerthan <PrintJobAge>`, all remaining printjobs can be ignored. To get this optimization for `olderthan`,
the download order must be reversed so that the printjobs are downloaded in ascending order. The following three cases are optimized:
```
    gam print printjobs newerthan <PrintJobAge>
    gam print printjobs newerthan <PrintJobAge> orderby createtime descending
    gam print printjobs olderthan <PrintJobAge> orderby createtime ascending
```
### 4.44.26
Added `countsonly` argument to `gam print courses`; in conjunction with `show all|students|teachers`, it eliminates
the student/teacher profile columns and outputs only the columns with student/teacher counts.

`gam print courses [todrive <ToDriveAttribute>*] [teacher <UserItem>] [student <UserItem>]
        [delimiter <Character>] [alias|aliases] [show all|students|teachers] [countsonly] [fields <CourseFieldNameList>][skipfields <CourseFieldNameList>]`

### 4.44.25
At Jay's suggestion, added activeTimeRanges.minutes column to `gam print cros/crosactivity`.
* activeTimeRanges.activeTime: milliseconds
* activeTimeRanges.duration: hh:mm:ss
* activeTimeRanges.minutes: minutes

The column headers for the following `gam print` commands have been adjusted to make the most common headers appear at the left and the remaining headers be sorted: `courses, course-participants, domainaliases, mobile, printers, printjobs`.

### 4.44.24
Added `start <Date>` and `end <Date>` arguments to `gam info cros` and `gam print cros` to allow filtering of `activeTimeRanges`.
These arguments have no effect unless the `activetimeranges|timeranges` field name is specified.
If `start <Date>` is not specified, then there is no filtering for starting date.
If `end <Date>` is not specified, then there is no filtering for ending date.
```
gam info cros <CrosEntity> [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
    [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>]
gam <CrOSTypeEntity> info [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
    [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>]
gam [<CrOSTypeEntity>] print cros [todrive <ToDriveAttribute>*] [query <QueryCrOS>]|[select <CrOSTypeEntity>]
    [orderby <CrOSOrderByFieldName> [ascending|descending]] [nolists] [listlimit <Number>] [start <Date>] [end <Date>]
    [basic|full|allfields] <CrOSFieldName>* [fields <CrOSFieldNameList>]
```
Based on code by Jay, added a command to get CrOS device activity.
```
gam [<CrOSTypeEntity>] print crosactivity [todrive <ToDriveAttribute>*] [query <QueryCrOS>]|[select <CrOSTypeEntity>]
    [orderby <CrOSOrderByFieldName> [ascending|descending]] [recentusers] [timeranges]
    [listlimit <Number>] [start <Date>] [end <Date>] [delimiter <Character>]
```
* The basic column headers are: `deviceId,annotatedAssetId,annotatedLocation,serialNumber,orgUnitPath`.
* If `recentusers` is specified, all of the recent users email addresses, separated by the `delimiter <Character>`,
are put on a separate row, with header recentUsers.email, in addition to the basic headers.
* If `timeranges` is specified, each pair of time range values, activeTimeRanges.date and activeTimeRanges.duration,
are put on a separate row with the basic headers.
* The default is to include both `recentusers` and `timeranges`.
* The `listlimit <Number>` argument limits the number of recent users and time ranges to `<Number>`. If `<Number>` equals zero, there is no limit.
* The `start <Date>` and `end <Date>` arguments filter the time ranges.

Example: `gam print crosactivity recentusers start 2017-03-01 end 2017-03-31 listlimit 10 delimiter " "`
For each CrOS device, thus will yield a space delimited list of the 10 most recent users for the month of March.

### 4.44.23
When `todrive` is specified and `gam.cfg/no_browser` is true, the email regarding the upload will be sent to the
email address specified in `gam.cfg/todrive_user` or the email address specified with the `tduser` command line argument.
If neither of these options is specified, the email is sent to the G Suite administrator.
Previously, the email was always sent to the G Suite administrator.

### 4.44.22
Use service account for uploading `todrive` reports and sending email messages when `gam.cfg/no_browser` is true.

### 4.44.21
Corrected my error in `gam add smime`. S/MIME .p12 files are binary, there is no need for a charset option; in fact, even if you didn't specify a charset, the code didn't operate correctly.
```
gam <UserTypeEntity> add smime file <FileName> [password <Password>] [sendas|sendasemail <EmailAddress>] [default]
```
### 4.44.20
Fix `gam <UserTypeEntity> add smime`, original code from Jay was not correct.
### 4.44.19
Courtesy of Jay, handle additional values in `gam report customer`.
Handle Google changes that broke `gam create project`.
### 4.44.18
Courtesy of Jay, show customer license info in `gam info customer/instance`.
Handle bad data from Google in `gam report customer`.
### 4.44.17
gam `print contacts/contactgroups` now output user placeholder rows as necessary when `gam.cfg/csv_output_users_audit` is true.
### 4.44.16
Handle Google change that dropped domain and admin email address from credentials.
### 4.44.15
Improved error messages for `gam add/delete delegate`s, they should be easier to understand.
### 4.44.14
* Email addresses in the gmail.com domain can have arbitrary dots in the name. When adding such an address to a group,
Google maps the name to have the dots specified when the account was set up regardless of the dots specified in the address to be added.
* Email addresses in the gmail.com domain have an equivalent email address in the googlemail.com domain. When adding such an address to a group, Google maps the domain name to the domain name specified when the account was set up regardless of the domain name specified in the address to be added.

These mappings cause erroneous deletes and duplicate adds when syncing group membership as the email address in the group may not match the email address in the list of email addresses to sync even though they are equivalent.
Gam now maps all email addresses in the gmail.com and googlemail.com domains to a canonical form before comparing the current group email addresses with the email addresses on the command line. If an email address is to be added, it is added with the email address specified on the command line. If an email address is to be deleted, it is deleted using the email address from the group.
### 4.44.13
Added `csv_output_users_audit` to gam.cfg, its default value is False.
Gam print commands that print objects belonging to users don't print rows for users that don't have
any of the following objects: calendars, calendar ACLs, calendar events, delegates, filters,
forwarding addresses, sendas addresses, S/MIME certificates and tokens. When csv_output_users_audit is true,
a placeholder row will be output with the user's email address; these rows will useful for auditing purposes only,
they can not be successfuly used in a gam csv command.
Example:, produce an audit CSV file showing the delegates for the Sales group.
```
gam config auto_batch_min 1 csv_output_users_audit true redirect csv SalesDelegatesAudit.csv multiprocess group Sales print delegates
```
### 4.44.12
Fixed bug where extra \r was output on each line when writing CSV files on Windows.
### 4.44.11

Previously, specifying `todrive` with a print command caused the CSV file to be uploaded to Google Drive,
it could not be saved locally at the same time. Now, you can have the CSV file saved locally and uploaded to Google Drive
in the same command. The `tdlocalcopy` subargument to `todrive` causes the CSV file to be saved and uploaded.
Added `todrive_localcopy` to `gam.cfg` with a default value of false; this value is the default for `tdlocalcopy`.
You can specify `tdlocalcopy <Boolean>` on the command line to override the default value from gam.cfg.
```
    <ToDriveAttribute> ::=
        (tdtitle <String>)|
        (tduser <EmailAddress>)|
        (tdparent id:<DriveFolderID>|<DriveFolderName>)|
        (tdtimestamp [<Boolean>] [tddaysoffset <Number>] [tdhoursoffset <Number])|
        (tdlocalcopy [<Boolean>])

Current options:
  Output to stdout:
    gam print users
    gam redirect csv - print users
  Save file locally:
    gam print users > ./Users.csv
    gam redirect csv - print users > ./Users.csv
    gam redirect csv ./Users.csv print users
  Upload file to Google Drive:
    gam print users todrive
    gam redirect csv - print users todrive
Current options that don't perform as expected, data is not saved locally:
  Save file locally and upload to Google Drive:
    gam print users todrive > ./Users.csv
    gam redirect csv - print users todrive > ./Users.csv
    gam redirect csv ./Users.csv print users todrive
New options:
  Output to stdout and upload to Google Drive:
    gam print users todrive tdlocalcopy true
    gam redirect csv - print users todrive tdlocalcopy true
  Save file locally and upload to Google Drive:
    gam print users todrive tdlocalcopy true > ./Users.csv
    gam redirect csv - print users todrive tdlocalcopy true > ./Users.csv
    gam redirect csv ./Users.csv print users todrive tdlocalcopy true
```
### 4.44.10
Handle corrupt files in gamcache by turning caching off for the current command.
### 4.44.09
Reduce default value for `gam.cfg/num_threads` from 25 to 5; 25 is too high for some APIs, e.g., Google+.
Handle additional errors from oauthclient/client.py.
Improve error handling for mobile device operations.
### 4.44.08
Allow empty values for `customer_id` and `domain` in `gam.cfg`.
### 4.44.07
Clean up exception handling.
### 4.44.06
Changed headings of `gam print vacation` CSV file to match command line arguments.
```
User,enabled,contactsonly,domainonly,startdate,enddate,subject,html,message
```
### 4.44.05
Added `print vacation` command.
```
gam <UserTypeEntity> print vacation [todrive <ToDriveAttribute>*]
```
Handle 1801 - Invalid value error in gam audit export.

Handle 111 - Connection refused error in gam print gplusprofile.
### 4.44.04
Handle Unknown Error when getting G+ profile.
### 4.44.03
Handle "Domain cannot use apis." error.
### 4.44.02
Added `nocache` argument to `gam get drivefile` to prevent the Google API from caching a file download. Due to a flaw in a Python library, caching the download of certain files throws an exception preventing the file from being downloaded.
```
gam <UserTypeEntity> get drivefile <DriveFileEntity> [format <FileFormatList>] [targetfolder <FilePath>] [revision <Number>] [nocache]
```
### 4.44.01
Clean up error messages when Google API requires that Gam wait before retrying.
### 4.44.00
Added Reseller API support, derived from Jay's initial code.
```
<ResoldCustomerAttribute> ::=
    (email|alternateemail <EmailAddress>)|
    (contact|contactname <String>)|
    (phone|phonenumber <String>)|
    (name|organizationname <String>)|
    (address|address1|addressline1 <String>)|
    (address2|addressline2 <String>)|
    (address3|addressline3 <String>)|
    (city|locality <String>)|
    (state|region <String>)|
    (zipcode|postal|postalcode <String>)|
    (country|countrycode <String>)

gam create resoldcustomer <CustomerDomain> (customer_auth_token <String>) <ResoldCustomerAttribute>+
gam update resoldcustomer <CustomerID> [customer_auth_token <String>] <ResoldCustomerAttribues>+
gam info resoldcustomer <CustomerID>

gam create resoldsubscription <CustomerID> (sku <SKUID>)
    (plan annual_monthly_pay|annual_yearly_pay|flexible|trial) (seats <NumberOfSeats> <MaximumNumberOfSeats>)
     [customer_auth_token <String>] [deal <String>] [purchaseorderid <String>]
gam update resoldsubscription <CustomerID> <SKUID>
    activate|suspend|startpaidservice|
    (renewal auto_renew_monthly_pay|auto_renew_yearly_pay|cancel|
             renew_current_users_monthly_pay|renew_current_users_yearly_pay|switch_to_pay_as_you_go)|
    (seats <NumberOfSeats> [<MaximumNumberOfSeats>])|
    (plan annual_monthly_pay|annual_yearly_pay|flexible|trial [deal <String>] [purchaseorderid <String>]
    [seats <NumberOfSeats> [<MaximumNumberOfSeats>]])
gam delete resoldsubscription <CustomerID> <SKUID> cancel|downgrade|transfer_to_direct
gam info resoldsubscription <CustomerID>  <SKUID>
gam show resoldsubscriptions [customerid <CustomerID>] [customer_auth_token <String>] [customer_prefix <String>]
gam print resoldsubscriptions [todrive <ToDriveAttribute>*] [customerid <CustomerID>] [customer_auth_token <String>] [customer_prefix <String>]
```
Added `createifnotfound` to `gam update user`. If, when attempting to update a single user, the user is not found, this argument causes Gam to create the user. This is a special purpose feature, it will typically be used when an information system outputs a CSV file of user data but does not indicate which users are new.
```
gam update user <UserItem> <UserAttribute>* [clearschema <SchemaName>] [clearschema <SchemaName>.<FieldName>] [createifnotfound]
gam update users <UserTypeEntity> <UserAttribute>* [clearschema <SchemaName>] [clearschema <SchemaName>.<FieldName>] [createifnotfound]
gam <UserTypeEntity> update users <UserAttrubutes>* [clearschema <SchemaName>] [clearschema <SchemaName>.<FieldName>] [createifnotfound]
```
Example:
```
gam  redirect stdout Update.log multiprocess redirect stderr stdout csv Users.csv gam update user "~Email" firstname "~Firstname" lastname "~Lastname" password "~Password" org "~Org" createifnotfound
```
### 4.43.04
Make `gam.cfg/no_cache = False` and gam.cfg/cache_discovery_only = True` be the default.
Change the signal file for `gam.cfg/cache_discovery_only` to `allcache.txt`.
When gam.cfg is being initialized, `cache_discovery_only` will be set to false if the file is present, otherwise true.
### 4.43.03
Improve error messages for invalid queries and custom schemas in `gam info/print users`.
### 4.43.02
Fix bug in `gam add drivefileacl` where incorrect parameter was passed to API.
### 4.43.01
When `todrive tdparent id:<DriveFolderID>|<DriveFolderName>` is specified, in addition to checking that the parent is an existing folder, the folder is verified as being writable.
### 4.43.00
Continued code refactoring.

The elements of a `<ProductIDList>` or `<SKUIDList>` must be separated by commas not spaces; this applies to `gam print licenses, gam info users, gam print users and gam licenses <SKUIDLIst> <Command> ...`

Added LicensesDisplay column to CSV file for `gam print users licenses` to show descriptive name of license SKU.
The Licenses column still displays the actual SKU.

Added `tduser <EmailAddress>` to `<ToDriveAttribute>`.
Added `todrive_user` to `gam.cfg`.
Anywhere you can specify `todrive`, there are additional subarguments following the `todrive` argument that let you title the file, direct the uploaded file to a particular user and location and add a timestamp to the file title.
```
<ToDriveAttribute> ::=
    (tdtitle <String>)|(tduser <EmailAddress>)|(tdparent id:<DriveFolderID>|<DriveFolderName>)|(tdtimestamp <Boolean> 
    [tddaysoffset <Number>] [tdhoursoffset <Number])
```
* The `tdtitle` argument specifies the title for the uploaded file, if not specified, the Gam default title is used.
* The `tduser` argument specifies the user to receive the uploaded file; if not specified, the `gam.cfg/todrive_user` value is used; that value defaults to the user named in oauth2.txt.
* The `tdparent` argument specifies an existing/writable parent folder for the uploaded file; if not specified, the `gam.cfg/todrive_parent` value is used; that value defaults to the root folder.
* The `tdtimestamp` argument specifies whether a timestamp (of the time the file is uploaded to Google) will be added to the title of the uploaded file; if not specified, the `gam.cfg/.todrive_timestamp` value is used, that value defaults to False.
* The `tddaysoffset` and `tdhoursoffset` arguments let you specify values that subtract time from the timestamp, they default to 0. A possible use for these values is as documentation to reflect the end of the time period that the uploaded report covers.

Example: generate a list of user IDs and names, title the file "User IDs and Names", upload it to the "GAM Reports" folder of usermgr@domain.com, add a timestamp to the title.
```
gam print users todrive tdtitle "User IDs and Names" tduser usermgr@domain.com tdparent "GAM Reports" tdtimestamp true id name
```
### 4.42.10
Define NullHandler for logging to accommodate Python 2.6.
### 4.42.09
Handle unbalanced quotes errors in `gam batch`.
If errors are encountered a batch file, none of the commands will be executed.
### 4.42.08
Fixed bug where the file description was not set on a redirected multiprocess CSV file when `todrive` was specified.
### 4.42.07
For `gam print courses`, sort column headings in a more meaningful order, put courseMaterialSets in rightmost columns.
### 4.42.06
In `gam print courses`, length columns are not included for the materials field in courseMaterialSets as this makes for too many columns.
### 4.42.05
Added `restricted `argument to `gam claim ownership` to restrict viewers and commenters from copying, downloading and printing the claimed files.
```
gam <UserTypeEntity> claim ownership <DriveFileEntity> [skipids <DriveFileEntity>] [skipusers <UserTypeEntity>]
    [subdomains <DomainNameEntity>] [includetrashed]
    [restricted [<Boolean>]] [writerscantshare [<Boolean>]] [preview] [filepath] [todrive <ToDriveAttribute>*]
```
### 4.42.04
When `gam.cfg/debug_level` is > 0 and stdout is redirected, the http debug output is now properly redirected as well.
### 4.42.03
Handle error where the batch.bat file in `gam batch batch.bat` contains a `gam batch/csv` command or a command that invokes an auto batch.
Fix control-C handling.
### 4.42.02
Handle httplib.ResponseNotReady error.
### 4.42.01
Changed `gam info user formatjson` to show licenses in SKU ID (SKU Display Name) format.
### 4.42.00
Fixed problem where control-C was not recognized when multiple processes were running via `gam batch/csv`.
Gam terminates cleanly on Linux/MacOS when you hit control-C in this situation; on Windows exceptions are
thrown but Gam does terminate.
### 4.41.08
Eliminate unnecessary/possibly invalid use of fields=u'' in various API calls.
### 4.41.07
Added `labelidsonly` argument to `gam print/show filters` to improve performance in special cases.
When you get a filter from Google, all labels mentioned in the filter are specified with their internal Id, not the label name the user sees. Gam has to make an extra API call to get the labels so it can map from id to name so the output reflects the label names that are familiar to the user. If you don't need to see the label names, you can eliminate the extra API call by specifying `labelidsonly`.
```
gam <UserTypeEntity> show filters [labelidsonly]
gam <UserTypeEntity> print filters [labelidsonly] [todrive <ToDriveAttribute>*]
```
### 4.41.06
More fixes to `gam user deprovision`.
### 4.41.05
Fix coding error in `gam user deprovision` that prevented tokens from being deleted if there were no ASPs.
### 4.41.04
Additional license SKU cleanup.

Speed up `gam print users licenses`.
### 4.41.03
Additional license SKU cleanup.
### 4.41.02
Added `skuDisplay` column to CSV file for `gam print licenses` to show descriptive name of license SKU.
The `skuId` column still displays the actual SKU.
### 4.41.01
Add `product <ProductID>` argument to license commands to allow for future changes by Google.
Improve license handling courtesy of Jay.
```
gam <UserTypeEntity> add license <SKUID> [product|productid <ProductID>]
gam <UserTypeEntity> update license <SKUID> [product|productid <ProductID>] [from] <SKUID>
gam <UserTypeEntity> delete license <SKUID> [product|productid <ProductID>]
```
### 4.41.00
Thanks to Kim Nilsson for inspiring the following change.
Many Gam commands have this form:
```
gam <UserTypeEntity> command arguments
gam <CrOSTypeEntity> command arguments
```
`<UserTypeEntity>` and `<CrOSTypeEntity>` get data either from Google via API calls or from local files.
Previously, Gam would get the data and then parse the command and arguments; any syntax error terminated processing.
If the data was coming from Google via API calls, all of the time/bandwidth spent getting the data was wasted.
Now, if the data is coming from Google via API calls, it is not retrieved unless command/argument processing is successfully completed.
If `gam.cfg/auto_batch_min` from is greater than zero, the data is retrieved immediately as the data must be passed to the Gam subprocesses.
