# Users - Drive - Activity/Settings
- [API documentation](#api-documentation)
- [Query documentation](#query-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Display drive activity](#display-drive-activity)
- [Display drive settings](#display-drive-settings)

## API documentation
* https://developers.google.com/drive/api/v3/reference/files
* https://developers.google.com/drive/activity/v1/reference/activities/list
* https://developers.google.com/drive/activity/v2/migrating

## Query documentation
* https://developers.google.com/drive/api/v3/search-files
* https://developers.google.com/drive/activity/v2/reference/rest/v2/activity/query

## Definitions
```
<Date> ::=
        <Year>-<Month>-<Day> |
        (+|-)<Number>(d|w|y) |
        never|
        today
<Time> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute>:<Second>[.<MilliSeconds>](Z|(+|-(<Hour>:<Minute>))) |
        (+|-)<Number>(m|h|d|w|y) |
        never|
        now|today

<DriveFileID> ::= <String>
<DriveFileName> ::= <String>
<DriveFolderID> ::= <String>
<DriveFolderName> ::= <String>

<DriveActivityAction> ::=
        comment|
        create|
        delete|trash|
        dlpchange|
        edit|
        emptytrash|
        move|
        permissionchange|
        reference|
        rename|
        restore|untrash|
        settingschange|
        upload
<DriveActivityActionList> ::= "<DriveActivityAction>(,<DriveActivityAction>)*"

<DriveSettingsFieldName> ::=
        appinstalled|
        drivethemes|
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
        usage|
        usageindrive|
        usageindrivetrash
<DriveSettingsFieldNameList> ::= "<DriveSettingsFieldName>(,<DriveSettingsFieldName>)*"
```

## Display drive activity
Google has introduced Drive Activity API v2; it adds time and action filtering and has reorganized the format of the data.
Drive Activity API v1 will be deprecated in December 2019.
* https://developers.google.com/drive/activity/v2/migrating

GAMADV-XTD can do local filtering when Drive Activity API v1 is used.
```
gam <UserTypeEntity> print|show driveactivity [v2] [todrive <ToDriveAttributes>*]
        [(fileid <DriveFileID>)|(folderid <DriveFolderID>)|
         (drivefilename <DriveFileName>)|(drivefoldername <DriveFolderName>)|
         (query <QueryDriveFile>)]
        [start|starttime <Date>|<Time>] [end|endtime <Date>|<Time>]
        [action|actions [not] <DriveActivityActionList>]
        [allevents|combinedevents|singleevents] [groupingstrategy driveui|none]
        [consolidationstrategy legacy|none]
        [idmapfile <FileName>|(gsheet <UserGoogleSheet>) [charset <String>] [columndelimiter <Character>] [quotechar <Character>]]
        [formatjson [quotechar <Character>]]
```
By default, Drive Activity API v1 is used; the `v2` option selects Drive Activity API v2.

By default, drive activity for all files in the top level of My Drive will be displayed.
* `fileid <DriveFileID>` - Display drive activity for file `<DriveFileID>`
* `folderid <DriveFolderID>` - Display drive activity for all files in folder `<DriveFolderID>`
* `drivefilename <DriveFileName>` - Display drive activity for the file with name `<DriveFolderID>`
* `drivefoldername <DriveFolderName>` - Display drive activity for all files in the folder  with name `<DriveFolderName>`
* `query`  - Display drive activity for all files/folders selected by the query

Activities can be filtered by time; with Drive Activity API v1, GAM does the filtering locally; with Drive Activity API v2
Google does the filtering.
* `start|starttime <Date>|<Time>` - Display activities that occur on or after the specifed `<Date>|<Time>`
* `end|endtime <Date>|<Time>` - Display activities that occur on or before the specifed `<Date>|<Time>`

Activities can be filtered by action; ; with Drive Activity API v1, GAM does the filtering locally; with Drive Activity API v2
Google does the filtering.
* `action|actions <DriveActivityVxActionList>` - Only display activities with the specified actions; by default, all actions are displayed
* `action|actions not <DriveActivityVxActionList>` - Only display activities without the specified actions; by default, all actions are displayed

### Drive Activity v1 API
In the v1 API, the style of response changed when a consolidation ("grouping") strategy was set.
Specifically, when consolidation was enabled, each activity contained the constituent singleEvents and a combinedEvent that summarized the common activity among those constituent events.
When consolidation was disabled, the combinedEvent field contained the original unconsolidated event for each activity.
Any of these events could, by itself, represent more than one action, such as a create along with a share.

By default, Gam calls the API to display `combinedevents` with a grouping strategy of `none`; use these options to alter that behavior.
* `allevents` - Display `combinedevents` and `singleevents`
* `combinedevents` - Display `combinedevents`; this is the default
* `singleevents` - Display `singleevents`
* `groupingstrategy driveui` - This must be used with `singleevents` and `allevents`
* `groupingstrategy none` - This is the default

The API only returns a permissionId and user name for each event but no user email address. To get an email address perform the
following command to generate a file that contains the email address and permissionId for all users. You can substitute for `all users` if desired.
```
gam config auto_batch_min 1 redirect csv DriveSettings.csv multiprocess all users print drive settings fields permissionid
```
Then, use the `idmapfile DriveSettings.csv` option to have Gam generate a `user.emailAddress` column. The columns `email' and `permissionId`
must be present in the file.

### Drive Activity v2 API
In the v2 API, the style of response does not change based on the consolidation strategy, as the returned DriveActivity always contains the full set of actors, targets, and actions.

By default, Gam calls the API with a consolidation strategy of `none`; use these options to alter that behavior
* `consolidationstrategy legacy` - 
* `consolidationstrategy none` - This is the default

The API only returns a userId for each event but no user name or  email address. To get a name and email address perform the
following command to generate a file that contains the email address and permissionId for all users. You can substitute for `all users` if desired.
```
gam redirect csv ./Users.csv print users fields primaryemail,id,name
```
Then, use the `idmapfile Users.csv` option to have Gam generate a `user.emailAddress` column. The columns `primaryEmail' and `id`
must be present in the file; the column `name.fullName` will be used if present.

If you don't use the `idmapfile` option, Gam makes an additional API call per user to get the name and email address.

By default, Gam displays the information as columns of fields; the following option causes the ouput to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Display drive settings
```
gam <UserTypeEntity> print drivesettings [todrive <ToDriveAttribute>*]
        [allfields|<DriveSettingsFieldName>*|(fields <DriveSettingsFieldNameList>)]
        [delimiter <Character>]
gam <UserTypeEntity> show drivesettings
        [allfields|<DriveSettingsFieldName>*|(fields <DriveSettingsFieldNameList>)]
        [delimiter <Character>]
```
If no fields are selected, these fields will be displayed:
    `name,appInstalled,largestChangeId,limit,maxUploadSize,permissionId,rootFolderId,usage,usageInDrive,usageInDriveTrash`
