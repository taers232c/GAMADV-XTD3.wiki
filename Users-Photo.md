# Users - Photo
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Upload a user's photo specifying full path](#upload-a-users-photo-specifying-full-path)
- [Upload a user's photo specifying separate path and filename](#upload-a-users-photo-specifying-separate-path-and-filename)
- [Download a user's photo](#download-a-users-photo)
- [Delete a user's photo](#delete-a-users-photo)

## API documentation
* https://developers.google.com/admin-sdk/directory/v1/reference/users/photos

## Upload a user's photo specifying full path
```
gam <UserTypeEntity> update photo <FileNamePattern>
```
* `<FileNamePattern>` should be a full file path and name
    * `#email#` and `#user#` will be replaced by the user's full email address
    * `#username#` will be replaced by the local part of the user's email address

## Upload a user's photo specifying separate path and filename
```
gam <UserTypeEntity> update photo
        [drivedir|(sourcefolder <FilePath>)] [filename <FileNamePattern>]
```
By default, the user's photo will be uploaded from the current working directory.
* `drivedir` - The photo will be uploaded from the directory specified by `drive_dir` in gam.cfg
* `sourcefolder <FilePath>` - The photo will be uploaded from `<FilePath>`

By default, the user's photo will be named `<UserEmailAddress>.jpg`
* `filename <FileNamePattern>` - The uploaded file name is `<FileNamePattern>`
    * `#email#` and `#user#` will be replaced by the user's full email address
    * `#username#` will be replaced by the local part of the user's email address

## Download a user's photo
```
gam <UserTypeEntity> get photo
        [drivedir|(targetfolder <FilePath>)] [filename <FileNamePattern>] [noshow]
```
By default, the user's photo will be downloaded into the current working directory.
* `drivedir` - The photo will be downloaded to the directory specified by `drive_dir` in gam.cfg
* `targetfolder <FilePath>` - The photo will be downloaded to `<FilePath>`

By default, the user's photo will be named `<UserEmailAddress>.jpg`
* `filename <FileNamePattern>` - The downloaded file name will be `<FileNamePattern>`
    * `#email#` and `#user#` will be replaced by the user's full email address
    * `#username#` will be replaced by the local part of the user's email address

By default, the dowloaded data is sumped to stdout.
* `noshow` suppresses dumping the photo data to stdout.

## Delete a user's photo
```
gam <UserTypeEntity> delete|del photo
```
