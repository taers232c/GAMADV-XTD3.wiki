# Python Regular Expressions
- [Documentation](#documentation)
- [Match function](#match-function)
- [Sub function](#sub-function)
- [Search function](#search-function)

## Documentation
* https://docs.python.org/3/library/re.html
* https://www.regular-expressions.info/python.html

## Match function
When matching, Gam uses the match function which always looks for a match at the beginning of a string.
* "^Foo Bar$" - match the entire string "Foo Bar"
* "Foo Bar" - match a string that starts with "Foo Bar"
* ".*Foo Bar" - match a string that contains "Foo Bar"
* ".*Foo Bar$" - match a string that ends with "Foo Bar"

```
Aliases
aliasmatchpattern <RegularExpression>

Collections
matchfield|skipfield <FieldName> <RegularExpression>
keypattern <RegularExpression>

Groups
emailclearpattern <RegularExpression>
emailretainpattern <RegularExpression>
emailmatchpattern <RegularExpression>
namematchpattern <RegularExpression>
descriptionmatchpattern [not] <RegularExpression>
memberemaildisplaypattern <RegularExpression>
memberemailskippattern <RegularExpression>

Classroom
owneremailmatchpattern <RegularExpression>
regex:<RegularExpression>
attachmentnamepattern <RegularExpression>

Users
aliasmatchpattern <RegularExpression>

Users Contacts
emailclearpattern <RegularExpression>
emailmatchpattern <RegularExpression>

Users Drive Files
filenamematchpattern <RegularExpression>

Users Gmail Labels
labelmatchpattern <RegularExpression>
<LabelName>|regex:<RegularExpression>

Vault
bucketmatchpattern <RegularExpression>
objectmatchpattern <RegularExpression>
```

## Sub function
When substituting, Gam uses the sub function which looks for a match anywhere in a string.

* "^Foo Bar$"` - match the entire string "Foo Bar"
* "^Foo Bar"` - match a string that starts with "Foo Bar"
* "Foo Bar"` - match a string that contains "Foo Bar"
* "Foo Bar$"` - match a string that ends with "Foo Bar"

```
Collections
keypattern <RegularExpression> keyvalue <String>

Users Gmail Labels
search <RegularExpression> replace <LabelReplacement>

Users Drive
replacefilename <RegularExpression> <String>

Users
updateprimaryemail <RegularExpression> <EmailReplacement>
```

### Examples
* `search "^Foo Bar$" replace "Doodle"` - replace the entire string "Foo Bar" with "Doodle"
* `search "^(.+) (.+)$" replace "\2 \1"` - swap the two words separated by space, e.g. "Foo Bar" becomes "Bar Foo"
* `updateprimaryemail "^(.).*_(.+)@(.+)$" <\1\2@\3>` - replace "first_last@domain.com" with "flast@domain.com"

## Search function
When searching, Gam uses the search function which always looks for a match anywhere in a string.

* "^Foo Bar$"` - match the entire string "Foo Bar"
* "^Foo Bar"` - match a string that starts with "Foo Bar"
* "Foo Bar"` - match a string that contains "Foo Bar"
* "Foo Bar$"` - match a string that ends with "Foo Bar"

CSV input and output row filtering use the search function which looks for a match anywhere in a string.
```
<FieldNameFilter> :: = <RegularExpression>
<RowValueFilter> ::=
        [(any|all):]regex:<RegularExpression>|
        [(any|all):]regexcs:<RegularExpression>|
        [(any|all):]notregex:<RegularExpression>|
        [(any|all):]notregexcs:<RegularExpression>
```
Calendar event matchfields use the search function which looks for a match anywhere in a string.
```
<EventMatchProperty> ::=
        (matchfield attendees <EmailAddressEntity>)|
        (matchfield attendeespattern <RegularExpression>)|
        (matchfield attendeesstatus [<AttendeeAttendance>] [<AttendeeStatus>] <EmailAddressEntity>)|
        (matchfield creatoremail <RegularExpression>)|
        (matchfield creatorname <RegularExpression>)|
        (matchfield description <RegularExpression>)|
        (matchfield location <RegularExpression>)|
        (matchfield organizeremail <RegularExpression>)|
        (matchfield organizername <RegularExpression>)|
        (matchfield status <RegularExpression>)|
        (matchfield summary <RegularExpression>)|
        (matchfield transparency <RegularExpression>)|
        (matchfield visibility <RegularExpression>)
<EventSelectEntity> ::=
        (<EventSelectProperty>+ <EventMatchProperty>*)
```
Updating user primary email addresses uses the search function which looks for a match anywhere in a string.

```
gam <UserTypeEntity> update user <UserAttribute>* updateprimaryemail <RegularExpression> <EmailReplacement>
```
