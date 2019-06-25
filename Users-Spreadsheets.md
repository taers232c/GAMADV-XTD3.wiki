# Users - Spreadsheets
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Create spreadsheets](#create-spreadsheets)
- [Update spreadsheets](#update-spreadsheets)
- [Display information about spreadsheets](#display-information-about-spreadsheets)
- [Append/update values in a spreadsheet](#appendupdate-values-in-a-spreadsheet)
- [Clear values in a spreadsheet](#clear-values-in-a-spreadsheet)
- [Display values in a spreadsheet](#display-values-in-a-spreadsheet)

## API documentation
* https://developers.google.com/sheets/api/reference/rest/
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets/create
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets/batchUpdate
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values#ValueRange
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/append
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/append#InsertDataOption
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/batchUpdate
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/batchClear
* https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/batchGet
* https://developers.google.com/sheets/api/reference/rest/v4/Dimension
* https://developers.google.com/sheets/api/reference/rest/v4/ValueRenderOption
* https://developers.google.com/sheets/api/reference/rest/v4/DateTimeRenderOption

## Definitions

* The following right-hand side characters are literal: `{}[],'":`
* The following right-hand side characters are part of the meta-syntax: `<>()*|`
```
<SpreadsheetRange> ::= <String>
<SpreadsheetValue> ::= "<String>"|<Number>|true|false
<SpreadsheetValueList> ::= [<SpreadsheetValue>(,<SpreadsheetValue>)*]
<SpreadsheetJSONRangeValues> ::=
        '{"range": <SpreadsheetRange>, "values": [<SpreadsheetValueList>(,<SpreadsheetValueList>)*],
          "majorDimension": "ROWS|COLUMNS"}'
<SpreadsheetJSONRangeValuesList> ::=
        '[<SpreadsheetJSONRangeValues>(,<SpreadsheetJSONRangeValues>)*]'
<SpreadsheetJSONCreateRequest> ::=
        '{"properties": {<SpreadsheetProperties>}, "sheets": [{<Sheet>}(,{<Sheet>})*],
          "namedRanges": [{<NamedRange>}(,{<NamedRange>})*],
          "developerMetadata": [{<DeveloperMetadata>}(,{DeveloperMetadata>})]}'
<SpreadsheetJSONUpdateRequest> ::=
        '{"requests": [{<Request>}(,{<Request>})], "includeSpreadsheetInResponse": true|false,
          "responseRanges": ["<SpreadsheetRange>"(,"<SpreadsheetRange>")],
          "responseIncludeGridData": true|false}
```
## Create spreadsheets
```
gam <UserTypeEntity> create sheet json <SpreadsheetJSONCreateRequest> [formatjson]
        ((parentid <DriveFolderID>)|
         (parentname <DriveFolderName>)|
         (anyownerparentname <DriveFolderName>))
```
The Google Sheets API creates the spreadheet in the user's root folder; use the following options to have Gam
assign the spreadsheet to a different location. If the assignment fails, the spreadsheet is left in the root folder.
* `parentid <DriveFolderID>` - Folder ID.
* `parentname <DriveFolderName>` - Folder name; the folder must be owned by `<UserTypeEntity>`.
* `anyownerparentname <DriveFolderName>` - Folder name; the folder can be owned by any user, `<UserTypeEntity>` must be able to write to the folder.

## Update spreadsheets
```
gam <UserTypeEntity> update sheet <DriveFileEntity> json <SpreadsheetJSONUpdateRequest> [formatjson]
```
## Display information about spreadsheets
```
gam <UserTypeEntity> info sheet <DriveFileEntity> (range <SpreadsheetRange>)* [includegriddata [<Boolean>]] [formatjson]
```
## Append/update values in a spreadsheet
```
gam <UserTypeEntity> append sheetrange <DriveFileEntity>
        json <SpreadsheetJSONRangeValues>|<SpreadsheetJSONRangeValuesList> [overwrite|insertrows]
        [raw|userentered] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [includevaluesinresponse [<Boolean>]] [formatjson]
gam <UserTypeEntity> update sheetrange <DriveFileEntity>
        (json <SpreadsheetJSONRangeValues>|<SpreadsheetJSONRangeValuesList>)+
        [raw|userentered] [formula|formattedvalue|unformattedvalue] [serialnumber|formattedstring]
        [includevaluesinresponse [<Boolean>]] [formatjson]
```
* `append` - Only one range can be specified.
* `update` - Multiple ranges can be specified.

Specify how data is to be appended to the spreadsheet; the default is `insertrows`.
* `overwrite` - The new data overwrites existing data in the areas it is written.
* `insertrows` - Rows are inserted for the new data.

Specify how the values in `<SpreadsheetValueList>` are to be parsed; the default is `userentered`.
* `raw` - The values the user has entered will not be parsed and will be stored as-is.
* `userentered` - The values will be parsed as if the user typed them into the UI. Numbers will stay as numbers, but strings may be converted to numbers, dates, etc. following the same rules that are applied when entering text into a cell via the Google Sheets UI.

Specify whether the response should include the values of the cells that were appended/updated; the default is false.
* `includevaluesinresponse [<Boolean>]`

Specify how values should be rendered in the output; the default is `formattedvalue`.
* `formula` - Values will not be calculated; the reply will include the formulas.
* `formattedvalue` - Values will be calculated and formatted in the reply according to the cell's formatting.
* `unformattedvalue` - Values will be calculated, but not formatted in the reply.

Specify how date and time values should be rendered in the output; the default is `formattedstring`.
* `serialnumber` - Instructs date, time, datetime, and duration fields to be output as doubles in "serial number" format, as popularized by Lotus 1-2-3.
* `formattedstring` - Instructs date, time, datetime, and duration fields to be output as strings in their given number format (which is dependent on the spreadsheet locale).

With `append` and `update`, the output is formatted for human readability. Use the following option to produce JSON output for program parsing.
* `formatjson` - Display output in JSON format.

### Example, read values from the command line
Linux/Mac OS
```
gam user testuser@domain.com update sheetranges drivefilename TestSheet json '[{"range": "A1:C1", "values": [[1, 2, 3]], "majorDimension": "ROWS"}, {"range": "A3:C3", "values": [["10/01/2017 10:30:00", true, 6]], "majorDimension": "ROWS"}]' userentered includevaluesinresponse
```
Windows PowerShell
```
gam user testuser@domain.com update sheetranges drivefilename TestSheet json '[{\"range\": \"A1:C1\", \"values\": [[1, 2, 3]], \"majorDimension\": \"ROWS\"}, {\"range\": \"A3:C3\", \"values\": [[\"10/01/2017 10:30:00\", true, 6]], \"majorDimension\": \"ROWS\"}]' userentered includevaluesinresponse
```
Windows Command Prompt
```
gam user testuser@domain.com update sheetranges drivefilename TestSheet json "[{\"range\": \"A1:C1\", \"values\": [[1, 2, 3]], \"majorDimension\": \"ROWS\"}, {\"range\": \"A3:C3\", \"values\": [[\"10/01/2017 10:30:00\", true, 6]], \"majorDimension\": \"ROWS\"}]" userentered includevaluesinresponse
```
### Example, read values from a CSV file
All platforms.

Assume the following CSV file UserSpreadsheetUpdate.csv
```
User,spreadsheetId,JSON
testuser1@rdschool.org,1MOq6umgWSM7NF8-CQ-Aj3_n1DIu_GvyCcuLxxxxxx,'[{"range": "Sheet1!A1:C1", "values": [["1", "2", "3"]], "majorDimension": "ROWS"}, {"range": "Sheet1!A3:C3", "values": [["10/01/2017 10:30:00", true, "6"]], "majorDimension": "ROWS"}]'
testuser2@rdschool.org,1Un109lubaCm7ggs07W-dUBvkCpTuuKs-WZUVxxxxx,'[{"range": "Sheet1!A1:C1", "values": [["4", "5", "6"]], "majorDimension": "ROWS"}, {"range": "Sheet1!A3:C3", "values": [["10/02/2017 10:30:00", false, "6"]], "majorDimension": "ROWS"}]'

gam csv UserSpreadsheetUpdate.csv quotechar "'" gam user ~User update sheetranges ~spreadsheetId json ~JSON userentered includevaluesinresponse
```
## Clear values in a spreadsheet
```
gam <UserTypeEntity> clear sheetrange <DriveFileEntity> (range <SpreadsheetRange>)+
        [formatjson]
```
Multiple ranges can be specified.

With `clear`, the output is formatted for human readability. Use the following option to produce JSON output for program parsing.
* `formatjson` - Display output in JSON format.

### Example
```
gam user testuser@domain.com clear sheetranges drivefilename TestSheet range A4:C5 range A9:C10
``` 
## Display values in a spreadsheet
```
gam <UserTypeEntity> print sheetrange <DriveFileEntity> [todrive <ToDriveAttribute>*]
        (range <SpreadsheetRange>)+ 
        [rows|columns] [formula|formattedvalue|unformattedvalue]
        [serialnumber|formattedstring] [formatjson] [quotechar <Character>]
gam <UserTypeEntity> show sheetrange <DriveFileEntity>
        (range <SpreadsheetRange>)+
        [rows|columns] [formula|formattedvalue|unformattedvalue]
        [serialnumber|formattedstring] [formatjson]
```
Multiple ranges can be specified.

Specify how the values are displayed; the default is `rows`.
* `rows` - Display rows of data
* `columns` - Display columns of data

Specify how values should be rendered in the output; the default is `formattedvalue`.
* `formula` - Values will not be calculated; the reply will include the formulas.
* `formattedvalue` - Values will be calculated and formatted in the reply according to the cell's formatting.
* `unformattedvalue` - Values will be calculated, but not formatted in the reply.

Specify how date and time values should be rendered in the output; the default is `formattedstring`.
* `serialnumber` - Instructs date, time, datetime, and duration fields to be output as doubles in "serial number" format, as popularized by Lotus 1-2-3.
* `formattedstring` - Instructs date, time, datetime, and duration fields to be output as strings in their given number format (which is dependent on the spreadsheet locale).

With `show`, the values output is formatted for human readability. With `print`, the values output is expanded into multiple columns.
* `formatjson` - Display values output in JSON format.

When `formatjson` is used with `print`, `"` is used to enclose data items in the values column; with the default `csv_output_quote_char = '"'`, all of the `"` in the data are doubled.
Use the following option to choose another quote character.
* `quotechar <Character>` - Use `<Character>` to surround the data in the values column. The default is the value of `gam.cfg/csv_output_quote_char`.

### Example
```
gam user testuser@domain.com show sheetranges drivefilename TestSheet range Sheet1 range A1:C1 range A3:C3
gam user testuser@domain.com print sheetranges drivefilename TestSheet range A1:C1 range A3:C3 formatjson quotechar "'"
```
