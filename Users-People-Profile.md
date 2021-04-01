# Users - People - Profile
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Notes](#notes)
- [Definitions](#definitions)
- [Display People profile](#display-people-profile)

## API documentation
* https://developers.google.com/people/api/rest/v1/people/get

## Notes
The People API requires that data is retrieved by user ID, not email address. 
In these commands, an additional Directory API call is required per user to convert the user email address to the user ID.

## Definitions
<PeopleFieldName> ::=
        addresses|
        ageranges|
        biographies|
        birthdays|
        braggingrights|
        coverphotos|
        emailaddresses|
        events|
        genders|
        imclients|
        interests|
        locales|
        memberships|
        metadata|
        names|
        nicknames|
        occupations|
        organizations|
        phonenumbers|
        photos|
        relations|
        relationshipinterests|
        relationshipstatuses|
        residences|
        sipaddresses|
        skills|
        taglines|
        urls|
        userdefined
<PeopleFieldNameList> ::= "<PeopleFieldName>(,<PeopleFieldName>)*"

## Display People profile
```
gam <UserTypeEntity> show peopleprofile
        [allfields|(fields <PeopleFieldNameList>]) [peoplelookupuser <EmailAddress>]
        [formatjson]
```
By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the fields in JSON format.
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

