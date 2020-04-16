# Command data from Google Docs/Sheets
- [Introduction](#introduction)
- [Definitions](#definitions)
- [Required information](#required-information)
  - [User selection](#user-selection)
  - [File selection](#file-selection)
  - [Sheet selection](#sheet-selection)
- [Get data from a Google Doc](#get-data-from-a-google-doc)
- [Get data from a Google Sheet](#get-data-from-a-google-sheet)

## Introduction
Gam can read command data from a Google Doc or a Google Sheet in addition to local text and CSV files.
The data is used to specify collections of data.
* [Collections of ChromeOS Devices](Collections-of-ChromeOS-Devices)
* [Collections of Items](Collections-of-Items)
* [Collections of Users](Collections-of-Users)
* [Drive File Selection](Drive-File-Selection)


## Definitions
```
<DriveFileID> ::= <String>
<DriveFileURL> ::=
        https://docs.google.com/a/<DomainName>/document/d/<DriveFileID>/<String>
        https://drive.google.com/open?id=<DriveFileID>
        https://www.googleapis.com/drive/v2/files/<DriveFileID>
        https://www.googleapis.com/drive/v2/folders/<DriveFileID>
<DriveFileItem> ::= <DriveFileID>|<DriveFileURL>
<DriveFileName> ::= <String>
<DriveFileIDEntity> ::=
        <DriveFileItem> |
        (id <DriveFileItem>) | (id:<DriveFileItem>) |
        (ids <DriveFileList>) | (ids:<DriveFileList>)
<DriveFileNameEntity> ::=
        (name <DriveFileName>) | (name:<DriveFileName>) |
        (drivefilename <DriveFileName>) | (drivefilename:<DriveFileName>) |
        (anyname <DriveFileName>) | (anyname:<DriveFileName>) |
        (anydrivefilename <DriveFileName>) | (anydrivefilename:<DriveFileName>)
<TeamDriveIDEntity> ::=
        <DriveFileItem> |
        (teamdriveid <DriveFileItem>) | (teamdriveid:<DriveFileItem>)
<TeamDriveName> ::= <String>
<TeamDriveNameEntity> ::=
        (teamdrive <TeamDriveName>) | (teamdrive:<TeamDriveName>)
<TeamDriveEntity> ::=
        <TeamDriveIDEntity> |
        <TeamDriveNameEntity>
<TeamDriveFileNameEntity> ::=
        (teamdrivefilename <DriveFileName>) | (teamdrivefilename:<DriveFileName>)
<SheetEntity> ::= <String>|id:<Number>

<UserGoogleDoc> ::=
        <EmailAddress> <DriveFileIDEntity>|<DriveFileNameEntity>|(<TeamDriveEntity> <TeamDriveFileNameEntity>)
<UserGoogleSheet> ::=
        <EmailAddress> <DriveFileIDEntity>|<DriveFileNameEntity>|(<TeamDriveEntity> <TeamDriveFileNameEntity>) <SheetEntity>
```

## Required information
## User selection
To read data from a Google Doc or Google Sheet you need the email address of a user with at least read access to the document.

## File selection
You select the file containing the data with the following methods:
* `<DriveFileIDEntity>` - The ID of the file on a Drive or Shared Drive
* `<DriveFileNameEntity>` - The name of the file
* `<TeamDriveEntity> <TeamDriveFileNameEntity>` - A Shared Drive and the name of the file on that drive

If a file name is specified, it must resolve to a single file ID; otherwise an error is generated.

If a Shared Drive name is specified, it must resolve to a single Shared Drive ID; otherwise an error is generated.

## Sheet selection
You select a sheet with its ID or name; it is verified to exist within the Google Sheet.

## Get data from a Google Doc
To read data from a Google Doc, you need a user and a file.
The Google Doc is assumed to have a single column of data with no header row.
```
gdoc <UserGoogleDoc>
```

## Get data from a Google Sheet
To read data from a Google Sheet, you need a user, a file and a sheet. The Google Sheet will
typically have a header row, but if not you can specify the names of the columns.
```
gsheet <UserGoogleSheet>
gsheet(:<FieldName>)+ <UserGoogleSheet>
```
