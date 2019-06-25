# Users - Drive - Orphans
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Collect orphaned files](#collect-orphaned-files)

## API documentation
* https://developers.google.com/drive/v3/reference/files

## Definitions
```
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<UniqueID> ::= uid:<String>
<UserItem> ::= <EmailAddress>|<UniqueID>|<String>

<DriveFileName> ::= <String>
<DriveOrderByFieldName> ::=
        createddate|createdtime|
        folder|
        modifiedbyme|modifiedbymedate|modifiedbymetime|modifiedbyuser|
        modifieddate|modifiedtime|
        name|
        name_natural|
        quotabytesused|quotaused|
        recency|
        sharedwithmedate|sharedwithmetime|
        starred|
        title|
        title_natural|
        viewedbymedate|viewedbymetime
```
## Collect orphaned files
Collect a users orphaned Drive files/folders into a target folder; only orphaned files not in the trash are processed.
```
gam <UserTypeEntity> collect orphans (orderby <DriveOrderByFieldName> [ascending|descending])*
        [(targetuserfoldername <DriveFolderName>)|(targetuserfolderid <DriveFolderID>)]
        [preview] [todrive <ToDriveAttribute>*]
```
* `orderby <DriveOrderByFieldName> [ascending|descending])*` - Specify the order in which files are processed.
* `targetuserfoldername <DriveFileName>` - This is the parent folder name for the orphaned files; the default is "#user# orphaned files". In this string, #user# and #email# will be replaced by the source user email address, #username# will be replaced by the source user mail address without the domain. This folder will be created is necessary.
* `targetuserfolderid <DriveFolderID>` - This is the parent folder ID for the orphaned files; it must exist.
* `preview` - If `preview` is specified, no files are collected; a CSV file listing the files to be collected is output.

### Example
Collect a users orphaned files into the folder "Orphans - testuser@domain.com" on their Drive.
```
gam user testuser@domain.com collect orphans targetuserfoldername "Orphans - #user#"
```
