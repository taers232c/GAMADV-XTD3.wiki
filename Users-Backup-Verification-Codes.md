# Users - Backup Verification Codes
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Manage backup verification codes](#manage-backup-verification-codes)
- [Display backup verification codes](#display-backup-verification-codes)

## API documentation
* https://developers.google.com/admin-sdk/directory/v1/reference/verificationCodes

## Manage backup verification codes
```
gam <UserTypeEntity> update backupcodes|backupcode|verificationcodes
gam <UserTypeEntity> delete|del backupcodes|backupcode|verificationcodes
```
## Display backup verification codes
```
gam <UserTypeEntity> show backupcodes|backupcode|verificationcodes

```


Exit Status of 0 indicates no errors, and backup codes are sent to stdout.

Exit status of 60 indicates no errors, and that no backup codes are available for this user.