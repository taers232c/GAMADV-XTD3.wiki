# Users - People
- [API documentation](#api-documentation)
- [Notes](#notes)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Display User People Profile](#display-user-people-profile)
- [Display User People Contacts](#display-user-people-contacts)
- [Display User Other Contacts](#display-user-other-contacts)
- [Display User Contact Groups](#display-user-contact-groups)

## API documentation
* https://developers.google.com/people/api/rest/v1/people/get

## Notes
To use these commands you must add the `People API` to your project and authorize the appropriate scopes:
* `Client Access` - `People Directory API - read only`.
* `Service Account Access`
  * `People API - Other Contacts - read only`: https://www.googleapis.com/auth/contacts.other.readonly
  * `People Directory API - read only`: https://www.googleapis.com/auth/directory.readonly
  * `OAuth2 API`: https://www.googleapis.com/auth/userinfo.profile
```
gam update project
gam oauth create
gam user user@domain.com check serviceaccount
```

## Definitions
<OtherContactFieldName> ::=
        emailaddresses|
        phonenumbers|
        names
<OtherContactFieldNameList> ::= "<OtherContactFieldName>(,<OtherContactFieldName>)*"

<PeopleContactGroupFieldName> ::=
        clientdata|
        grouptype|
        membercount|
        metadata|
        name
<PeopleContactGroupFieldNameList> ::= "<PeopleContactGroupFieldName>(,<PeopleContactGroupFieldName>)*"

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

## Display User People Profile
### Display as an indented list of keys and values.
```
gam <UserTypeEntity> show peopleprofile
        [allfields|(fields <PeopleFieldNameList>])
        [formatjson]
```
By defailt, Gam displays the fields `names,emailaddresses`.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam <UserTypeEntity> print peopleprofile [todrive <ToDriveAttribute>*]
        [allfields|(fields <PeopleFieldNameList>)]
        [formatjson [quotechar <Character>]]
```
By defailt, Gam displays the fields `names,emailaddresses`.

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Display User People Contacts
### Display as an indented list of keys and values.
```
gam <UserTypeEntity> show peoplecontacts
        [query <String>]
        [orderby firstname|lastname|(lastmodified asdending)|(lastnodified descending)
        [allfields|(fields <PeopleFieldNameList>)]
        [formatjson]
```
Use `query <String>` to select contacts based on the data in their fields;
a maximum of 10 contacts will be returned. `orderBy` is not used with `query`.

By defailt, Gam displays the fields `names,emailaddresses`.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam <UserTypeEntity> print peoplecontacts [todrive <ToDriveAttribute>*]
        [query <String>]
        [orderby firstname|lastname|(lastmodified asdending)|(lastnodified descending)
        [allfields|(fields <PeopleFieldNameList>)]
        [formatjson [quotechar <Character>]]
```
Use `query <String>` to select contacts based on the data in their fields;
a maximum of 10 contacts will be returned. `orderBy` is not used with `query`.

By defailt, Gam displays the fields `names,emailaddresses`.

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Display User Other Contacts
### Display as an indented list of keys and values.
```
gam <UserTypeEntity> show othercontacts
        [query <String>]
        [allfields|(fields <OtherContactFieldNameList>)]
        [formatjson]
```
Use `query <String>` to select other contacts based on the data in their fields;
a maximum of 10 contacts will be returned.

By defailt, Gam displays the fields `names,emailaddresses,phonenumbers`.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam <UserTypeEntity> print othercontacts [todrive <ToDriveAttribute>*]
        [query <String>]
        [allfields|(fields <OtherContactFieldNameList>)]
        [formatjson [quotechar <Character>]]
```
Use `query <String>` to select other contacts based on the data in their fields;
a maximum of 10 contacts will be returned.

By defailt, Gam displays the fields `names,emailaddresses,phonenumbers`.

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Display User Contact Groups
### Display as an indented list of keys and values.
```
gam <UserTypeEntity> show peoplecontactgroups
        [allfields|(fields <PeopleContactGroupFieldNameList>)]
        [formatjson]
```
By defailt, Gam displays the fields `name,metadata,grouptype,membercount`.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam <UserTypeEntity> print peoplecontactgroups [todrive <ToDriveAttribute>*]
        [allfields|(fields <PeopleContactGroupFieldNameList>)]
        [formatjson [quotechar <Character>]]
```
By defailt, Gam displays the fields `name,metadata,grouptype,membercount`.

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.
