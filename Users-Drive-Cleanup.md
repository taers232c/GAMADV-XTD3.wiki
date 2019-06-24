# Users - Drive - Cleanup
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Delete empty folders on a Drive](#delete-empty-folders-on-a-drive)
- [Empty the trash on a Drive](#empty-the-trash-on-a-drive)
- [Delete empty folders on a Team Drive](#delete-empty-folders-on-a-team-drive)
- [Empty the trash on a Team Drive](#empty-the-trash-on-a-team-drive)

## API documentation
* https://developers.google.com/drive/v3/reference/files

## Definitions
```
<TeamDriveID> ::= <String>
<TeamDriveName> ::= <String>
<TeamDriveEntity> ::=
        <TeamDriveID>|(teamdriveid <TeamDriveID>)|(teamdriveid:<TeamDriveID>)|
        (teamdrive <TeamDriveName>)|(teamdrive:<TeamDriveName>)
```
## Delete empty folders on a Drive
```
gam <UserTypeEntity> delete|del emptydrivefolders
```
## Empty the trash on a Drive
```
gam <UserTypeEntity> empty drivetrash
```
## Delete empty folders on a Team Drive
```
gam <UserTypeEntity> delete emptydrivefolders <TeamDriveEntity>
```
## Empty the trash on a Team Drive
```
gam <UserTypeEntity> empty drivetrash <TeamDriveEntity>
```
