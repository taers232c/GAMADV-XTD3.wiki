# Users - People
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Display User People Profile](#display-user-people-profile)
- [Display User Contacts](#display-user-contacts)

## API documentation
* https://developers.google.com/people/api/rest/v1/people/get


## Definitions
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

## Display People User Profile
### Display as an indented list of keys and values.
```
gam <UserTypeEntity> show peopleprofile
        [allfields|(fields <PeopleFieldNameList>]) [peoplelookupuser <EmailAddress>]
        [formatjson]
```
By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam <UserTypeEntity> print peopleprofile [todrive <ToDriveAttribute>*]
        [allfields|(fields <PeopleFieldNameList>)] [peoplelookupuser <EmailAddress>]
        [formatjson [quotechar <Character>]]
```
By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

Data are not retrieved in all cases and success is dependent on what user is used to perform the retrievals.
* default - Use the administrator named in oauth2.txt to perform the retrievals
* `peoplelookupuser <EmailAddress>` - Use `<EmailAddress>` to perform the retrievals


## Display User Contacts
### Display as an indented list of keys and values.
```
gam <UserTypeEntity> show peoplecontacts
        [query <String>]
        [orderby firstname|lastname|(lastmodified asdending)|(lastnodified descending)
        [allfields|(fields <PeopleFieldNameList>)] [formatjson]
        [fields <PeopleFieldNameList>] [formatjson]
```
Use `query <String>` to select contacts based on the data in their fields;
a maximum of 10 contacts will be returned. `orderBy` is not used with `quwry`.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.

### Display as a CSV file.
```
gam <UserTypeEntity> print peoplecontacts [todrive <ToDriveAttribute>*]
        [query <String>]
        [orderby firstname|lastname|(lastmodified asdending)|(lastnodified descending)
        [allfields|(fields <PeopleFieldNameList>)] [formatjson]
```
Use `query <String>` to select contacts based on the data in their field;
a maximum of 10 contacts will be returned. `orderBy` is not used with `quwry`.

By default, Gam displays the information as columns of fields; the following option causes the output to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

