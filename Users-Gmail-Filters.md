# Users - Gmail - Filters
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Manage filters](#manage-filters)
- [Display filters](#display-filters)

## API documentation
* https://developers.google.com/gmail/api/v1/reference/users/settings/filters

## Definitions
```
<ByteCount> ::= <Number>[m|k|b]
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<LabelID> ::= <String>

<FilterID> ::= <String>
<FilterIDList> ::= "<FilterID>(,<FilterID>)*"
<FilterIDEntity> ::= <FilterIDList> | <FileSelector> | <CSVkmdSelector> | <CSVDataSelector>

<FilterCriteria> ::=
        excludechats|
        (from <EmailAddress>)|
        (haswords|query <List>)|
        (musthaveattachment|hasattachment)|
        (nowords|negatedquery <List>)|
        (size larger|smaller <ByteCount>)|
        (subject <String>)|
        (to <EmailAddress>)

<FilterAction> ::=
        archive|
        (forward <EmailAddress>)|
        (important|notimportant)|(star)|
        (label <LabelID>)|
        markread|
        neverspam|
        trash
```
## Manage filters
```
gam <UserTypeEntity> [add] filter <FilterCriteria>+ <FilterAction>+
gam <UserTypeEntity> delete filters <FilterIDEntity>
gam <UserTypeEntity> info filters <FilterIDEntity>
```
## Display filters
When you get a filter from Google, all labels mentioned in the filter are specified with their internal Id, not the label name the user sees.
Gam has to make an extra API call to get the labels so it can map from id to name so the output reflects the label names that are familiar to the user.
If you don't need to see the label names, you can eliminate the extra API call by specifying labelidsonly.
```
gam <UserTypeEntity> show filters [labelidsonly]
gam <UserTypeEntity> print filters [labelidsonly] [todrive <ToDriveAttribute>*]
```
