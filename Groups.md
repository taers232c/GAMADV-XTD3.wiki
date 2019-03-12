# Groups
- [API documentation](#api-documentation)
- [Python Regular Expressions](Python-Regular-Expressions)
- [Collaborative Inbox](#collaborative-inbox)
- [Definitions](#definitions)
- [Manage groups](#manage-groups)
- [Display information about individual groups](#display-information-about-individual-groups)
- [Display information about multiple groups](#display-information-about-multiple-groups)

## API documentation
* https://developers.google.com/admin-sdk/directory/v1/reference/groups
* https://developers.google.com/admin-sdk/groups-settings/v1/reference/groups
* https://developers.google.com/admin-sdk/directory/v1/guides/search-groups

## Collaborative Inbox
* https://support.google.com/a/answer/167430?hl=en

## Definitions
```
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<UniqueID> ::= uid:<String>
<GroupItem> ::= <EmailAddress>|<UniqueID>|<String>
<GroupList> ::= "<GroupItem>(,<GroupItem>)*"
<GroupEntity> ::= <GroupList> | <FileSelector> | <CSVkmdSelector> | <CSVDataSelector>
<QueryGroup> ::= <String> See: https://developers.google.com/admin-sdk/directory/v1/guides/search-groups

<GroupAttribute> ::=
        (allowexternalmembers <Boolean>)|
        (allowgooglecommunication <Boolean>)|
        (allowwebposting <Boolean>)|
        (archiveonly <Boolean>)|
        (collaborative all_members|owners_and_managers|managers_only|owners_only|none)|
        (customfootertext <String>)|
        (customreplyto <EmailAddress>)|
        (defaultmessagedenynotificationtext <String>)|
        (description <String>)|
        (favoriterepliesontop <Boolean>)|
        (gal|includeInGlobalAddressList <Boolean>)|
        (includecustomfooter <Boolean>)|
        (isarchived <Boolean>)|
        (maxmessagebytes <ByteCount>)|
        (memberscanpostasthegroup <Boolean>)|
        (messagedisplayfont default_font|fixed_width_font)|
        (messagemoderationlevel moderate_all_messages|moderate_non_members|moderate_new_members|moderate_none)|
        (name <String>)|
        (primarylanguage <Language>)|
        (replyto reply_to_custom|reply_to_sender|reply_to_list|reply_to_owner|reply_to_ignore|reply_to_managers)|
        (sendmessagedenynotification <Boolean>)|
        (showingroupdirectory <Boolean>)|
        (spammoderationlevel allow|moderate|silently_moderate|reject)|
        (whocanadd all_members_can_add|all_managers_can_add|none_can_add)|
        (whocanaddreferences all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanassigntopics all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocancontactowner anyone_can_contact|all_in_domain_can_contact|all_members_can_contact|all_managers_can_contact)|
        (whocanenterfreeformtags all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocaninvite all_members_can_invite|all_managers_can_invite|none_can_invite)|
        (whocanjoin anyone_can_join|all_in_domain_can_join|invited_can_join|can_request_to_join)|
        (whocanleavegroup all_managers_can_leave|all_members_can_leave|none_can_leave)|
        (whocanmarkduplicate all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanmarkfavoritereplyonanytopic all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanmarkfavoritereplyonowntopic all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanmarknoresponseneeded all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanmodifytagsandcategories all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocantaketopics all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanpostmessage none_can_post|all_managers_can_post|all_members_can_post|all_in_domain_can_post|anyone_can_post)|
        (whocanunassigntopic all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanunmarkfavoritereplyonanytopic all_members|owners_and_managers|managers_only|owners_only|none)|
        (whocanviewgroup anyone_can_view|all_in_domain_can_view|all_members_can_view|all_managers_can_view)|
        (whocanviewmembership all_in_domain_can_view|all_members_can_view|all_managers_can_view)

<GroupFieldName> ::=
        admincreated|
        aliases|
        allowexternalmembers|
        allowgooglecommunication|
        allowwebposting|
        archiveonly|
        collaborative|
        customreplyto|
        defaultmessagedenynotificationtext|
        description|
        directmemberscount|
        email|
        favoriterepliesontop|
        id|
        includeinglobaladdresslist|gal|
        isarchived|
        maxmessagebytes|
        memberscanpostasthegroup|
        messagedisplayfont|
        messagemoderationlevel|
        name
        primarylanguage|
        replyto|
        sendmessagedenynotification|
        showingroupdirectory|
        spammoderationlevel|
        whocanadd|
        whocanaddreferences|
        whocanassigntopics|
        whocancontactowner|
        whocanenterfreeformtags|
        whocaninvite|
        whocanjoin|
        whocanleavegroup|
        whocanmarkduplicate|
        whocanmarkfavoritereplyonanytopic|
        whocanmarkfavoritereplyonowntopic|
        whocanmarknoresponseneeded|
        whocanmodifytagsandcategories|
        whocantaketopics|
        whocanpostmessage|
        whocanunassigntopic|
        whocanunmarkfavoritereplyonanytopic
        whocanviewgroup|
        whocanviewmembership
<GroupFieldNameList> ::= "<GroupFieldName>(,<GroupFieldName>)*"
```
## Manage groups

These commands allow you to create, update and delete groups.
```
gam create group <EmailAddress> [copyfrom <GroupItem>] <GroupAttribute>*
gam update group|groups <GroupEntity> [admincreated <Boolean>] [email <EmailAddress>] [copyfrom <GroupItem>] <GroupAttribute>*
gam delete group|groups <GroupEntity>
```
The `copyfrom <GroupItem>` allows copying of group attributes from one group to another.
The following attributes are not copied: name, description, email, admincreated, aliases, noneditablealiases.
Any `<GroupAttribute>` specified will override the copied attributes.

Setting the `collaborative` attribute value assigns that value to the following attributes:
`whocanaddreferences`, `whocanassigntopics`, `whocanenterfreeformtags`, `whocanmarkduplicate`,
`whocanmarkfavoritereplyonanytopic`, `whocanmarkfavoritereplyonowntopic`, `whocanmarknoresponseneeded`,
`whocanmodifytagsandcategories`, `whocantaketopics`, `whocanunassigntopic`, `whocanunmarkfavoritereplyonanytopic`.

## Display information about individual groups
This command displays information as an indented list of keys and values.
```
gam info group|groups <GroupEntity> [members] [managers] [owners] [nousers] [quick] [noaliases] [groups]
        <GroupFieldName>* [fields <GroupFieldNameList>] [formatjson]
```
By default, all members, managers and owners in the group are displayed; these options modify that behavior:
* `members` - Display members
* `managers` - Display managers
* `owners` - Display owners
* `nousers` or `quick` - Do not display any members, managers or owners

By default, all group aliases are displayed, these options modify that behavior:
* `noaliases` or `quick` - Do not display group aliases

By default, the groups of which this group is a member are not displayed, this option enables that display
* `groups` - Display groups of which this group is a member

These options specify what group fields to display:
* `<GroupFieldName>*` - Individual field names
* `fields <GroupFieldNameList>` - A comma separated list of field names

Specifying the `collaborative` field selects the following fields for display:
`whocanaddreferences`, `whocanassigntopics`, `whocanenterfreeformtags`, `whocanmarkduplicate`,
`whocanmarkfavoritereplyonanytopic`, `whocanmarkfavoritereplyonowntopic`, `whocanmarknoresponseneeded`,
`whocanmodifytagsandcategories`, `whocantaketopics`, `whocanunassigntopic`, `whocanunmarkfavoritereplyonanytopic`.

By default, Gam displays the information as an indented list of keys and values.
* `formatjson` - Display the output in JSON notation

## Display information about multiple groups
This command displays information in CSV format.
```
gam print groups [todrive <ToDriveAttribute>*] ([domain <DomainName>] ([member <UserItem>]|[query <QueryGroup>]))|[select <GroupEntity>]
        [emailmatchpattern <RegularExpression>] [namematchpattern <RegularExpression>] [descriptionmatchpattern <RegularExpression>] (matchsetting [not] <GroupAttribute>)*
        [maxresults <Number>] [allfields|([settings] <GroupFieldName>* [fields <GroupFieldNameList>])]
        [members|memberscount] [managers|managerscount] [owners|ownerscount] [countsonly]
        [convertcrnl] [delimiter <Character>] [sortheaders] [formatjson] [quotechar <Character>]
```
By default, all groups in the account are displayed, these options allow selection of subsets of groups:
* `domain <DomainName>` - Limit display to groups in the domain `<DomainName>`
* `member <UserItem>` - Limit display to groups that contain `<UserItem>` as a member; mutually exclusive with `query <QueryGroup>`
* `query <QueryGroup>` - Limit display to groups that match <QueryGroup>, matching is done at Google; mutually exclusive with `member <UserItem>`
* `select <GroupEntity>` - Limit display to the groups specified in `<GroupEntity>`

When using `query <QueryGroup>` with the `name:{PREFIX}*` query, `PREFIX` must contain at least three characters.

These options further limit the list of groups selected above:
* `emailmatchpattern <RegularExpression>` - Limit display to groups whose email address matches `<RegularExpression>`
* `namematchpattern <RegularExpression>` - Limit display to groups whose name matches `<RegularExpression>`
* `descriptionmatchpattern <RegularExpression>` - Limit display to groups whose description matches `<RegularExpression>`
* `matchsetting <GroupAttribute>` - Limit display to groups that have `<GroupAttribute>`
* `matchsetting not <GroupAttribute>` - Limit display to groups that do not have `<GroupAttribute>`

* You can specify multiple `matchsetting` options, all of them must match for the group to be displayed.
* You can specify multiple `matchsetting` options for the same `<GroupAttribute>`, it is a match if the group has any of the `<GroupAttribute>` values.
* You can specify multiple `matchsetting not` options for the same `<GroupAttribute>`, it is a match if the group has none of the `<GroupAttribute>` values.

By default, only the group email address is displayed, these options specify what group fields to display:
* `allfields` - All group fields are displayed
* `settings` - All group settings fields are displayed
* `<GroupFieldName>*` - Individual field names
* `fields <GroupFieldNameList>` - A comma separated list of field names

Some text fields may contain carriage returns or line feeds, displayin fields containing these characters will make processing the CSV file with a script hard; this option converts those characters to a text form.
The default value is `csv_output_convert_cr_nl` from `gam.cfg`
* `convertcrnl` - Convert carriage return to \r and line feed to \n

When lists of items are displayed, the delimiter between items defaults to the `csv_output_column_delimiter` value in gam.cfg; you can specify a different delimiter:
* `delimiter <Character>` - Use `<Character>` as the list item delimiter, `<Character>` must be a single character after processing any escape character

By default, no members, managers or owners in the group are displayed; these options modify that behavior:
* `members` - Display list of members
* `memberscount` - Display count of members but not individual members
* `managers` - Display list of managers
* `managerscount` - Display count of managers but not individual managers
* `owners` - Display list of owners
* `ownerscount` - Display count of owners but not individual owners
* `countsonly` - Change any `members`, `managers` or `owners` options to `memberscount`, `managerscount` or `ownerscount`

The column headings depend on the value of `gam.cfg/print_native_names`;
* `False` - Admin_Created,Aliases,NonEditableAliases,Description,DirectMembersCount,Email,ID,Name
* `True` - adminCreated,aliases,nonEditableAliases,description,directMembersCount,email,id,name

By default, Gam displays the information as columns of fields; the following option causes the ouput to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.
