# Users - Drive - Cleanup
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Delete empty folders on a Drive](#delete-empty-folders-on-a-drive)
- [Empty the trash on a Drive](#empty-the-trash-on-a-drive)
- [Delete empty folders on a Shared Drive](#delete-empty-folders-on-a-shared-drive)
- [Empty the trash on a Shared Drive](#empty-the-trash-on-a-shared-drive)

## API documentation
* https://developers.google.com/drive/v3/reference/files

## Definitions
```
<SharedDriveID> ::= <String>
<SharedDriveName> ::= <String>
<SharedDriveEntity> ::=
        <SharedDriveID>|(teamdriveid <SharedDriveID>)|(teamdriveid:<SharedDriveID>)|
        (teamdrive <SharedDriveName>)|(teamdrive:<SharedDriveName>)
```
## Delete empty folders on a Drive
```
gam <UserTypeEntity> delete|del emptydrivefolders
```
## Empty the trash on a Drive
```
gam <UserTypeEntity> empty drivetrash
```
## Delete empty folders on a Shared Drive
```
gam <UserTypeEntity> delete emptydrivefolders <SharedDriveEntity>
```
## Empty the trash on a Shared Drive
```
gam <UserTypeEntity> empty drivetrash <SharedDriveEntity>
```
