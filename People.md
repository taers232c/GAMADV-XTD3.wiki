# People
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Notes](#notes)
- [Definitions](#definitions)
- [Display Domain People](#display-domain-people)

## API documentation
* https://developers.google.com/contacts/v3/announcement
* https://developers.google.com/people/contacts-api-migration
* https://developers.google.com/people
* https://developers.google.com/people/api/rest/v1/people/listDirectoryPeople
* https://developers.google.com/people/api/rest/v1/people/searchDirectoryPeople

## Notes
To use these features you must add the `People API` to your project and authorize the appropriate scopes:
* `Client Access` - `People Directory API - read only`.
* `Service Account Access`
  * `People Directory API - read only`: https://www.googleapis.com/auth/directory.readonly
  * `OAuth2 API`: https://www.googleapis.com/auth/userinfo.profile
```
gam update project
gam oauth create
gam user user@domain.com check serviceaccount
```

## Definitions
```
<PeopleSourceName> ::=
        contact|
        profile
<PeopleSourceNameList> ::= "<PeopleSourceName>(,<PeopleSourceName>)*"

<PeopleMergeSourceName> ::=
        contact
<PeopleMergeSourceNameList> ::= "<PeopleMergeSourceName>(,<PeopleMergeSourceName>)*"

<PeopleFieldName> ::=
        addresses|
        ageranges|
        biographies|
        birthdays|
        calendarurls|
        clientdata|
        coverphotos|
        emailaddresses|
        events|
        externalids|
        genders|
        imclients|
        interests|
        locales|
        locations|
        memberships|
        metadata|
        misckeywords|
        names|
        nicknames|
        occupations|
        organizations|
        phonenumbers|
        photos|
        relations|
        sipaddresses|
        skills|
        urls|
        userdefined
<PeopleFieldNameList> ::= "<PeopleFieldName>(,<PeopleFieldName>)*"
```
## Display Domain People
### Display as an indented list of keys and values.
```
gam [<UserTypeEntity>] show people
        [query <String>]
        [sources <PeopleSourceNameList>]
        [mergesources <PeopleMergeSourceNameList>]
        [allfields|(fields <PeopleFieldNameList>)]
        [formatjson]
```
API access method:
* `<UserTypeEntity> present` - Service Account Access
* `<UserTypeEntity> omitted` - Client Access

Use `query <String>` to select people based on the data in their fields.

By default, GAM displays domain profiles; use `sources` to select data sources:
* `contact` - Domain shared contacts
* `profile` - Domain profiles

Google explanation of `mergesources`: Additional data to merge into the directory sources
if they are connected through verified join keys such as email addresses or phone numbers.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam [<UserTypeEntity>] print people [todrive <ToDriveAttribute>*]
        [query <String>]
        [sources <PeopleSourceNameList>]
        [mergesources <PeopleMergeSourceNameList>]
        [allfields|(fields <PeopleFieldNameList>)]
        [formatjson [quotechar <Character>]]
```
API access method:
* `<UserTypeEntity> present` - Service Account Access
* `<UserTypeEntity> omitted` - Client Access

Use `query <String>` to select people based on the data in their fields.

By default, GAM displays domain profiles; use `sources` to select data sources:
* `contact` - Domain shared contacts
* `profile` - Domain profiles

Google explanation of `mergesources`: Additional data to merge into the directory sources
if they are connected through verified join keys such as email addresses or phone numbers.

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.
