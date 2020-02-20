# Printers
- [API documentation](#api-documentation)
- [Query documentation](#query-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Access](#Access)
- [Manage printers](#manage-printers)
- [Display printers](#display-printers)
- [Add printer shares](#add-printer-shares)
- [Delete printer shares](#delete-printer-shares)
- [Synchronize printer shares](#synchronize-printer-shares)
- [Delete printer shares by role](#delete-printer-shares-by-role)
- [Display printer shares](#display-printer-shares)

## API documentation
* https://developers.google.com/cloud-print/docs/proxyinterfaces#list
* https://developers.google.com/cloud-print/docs/appInterfaces#extra_fields
* https://developers.google.com/cloud-print/docs/proxyinterfaces
* https://developers.google.com/cloud-print/docs/shareApi

## Query documentation
* https://developers.google.com/cloud-print/docs/appInterfaces#search

## Definitions
```
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>

<PrinterID> ::= <String>
<PrinterIDList> ::= "<PrinterID>(,<PrinterID>)*"
<PrinterIDEntity> ::= <PrinterIDList> | <FileSelector> | <CSVkmdSelector>
<QueryPrinter> ::= <String>
        See: https://developers.google.com/cloud-print/docs/appInterfaces#search
<QueryPrinterList> ::= "<QueryPrinter>(,<QueryPrinter>)*"

<PrinterAttribute> ::=
        (currentquota <Number>)|
        (dailyquota <Number>)|
        (defaultdisplayname <String>)|
        (description <String>)|
        (displayname <String>)|
        (firmware <String>)|
        (gcpversion <String>)|
        (istosaccepted <Boolean>)|
        (manufacturer <String>)|
        (model <String>)|
        (name <String>)|
        (ownerid <EmailAddress>)|
        (proxy <String>)|
        (public <Boolean>)|
        (quotaenabled <Boolean>)|
        (setupurl <URL>)|
        (status <Number>)|
        (supporturl <URL>)|
        (type <String>)|
        (updateurl <URL>)|
        (uuid <String>)
<PrinterExtraFields> ::=
        connectionstatus|
        semanticstate|
        uistate|
        queuedjobscount
<PrinterExtraFieldsList> ::= "<PrinterExtraFields>(,<PrinterExtraFields>)*"

<PrinterACLScope> ::=
        <EmailAddress>|
        user:<EmailAdress>|group:<EmailAddress>
        domain:<DomainName>|domain|
        public
<PrinterACLScopeList> ::= "<PrinterACLScope>(,<PrinterACLScope>)*"
<PrinterACLScopeEntity> ::= <PrinterACLScopeList>|<FileSelector>|<CSVkmdSelector>|<CSVDataSelector>
```
## Access
By default, GAM uses client access and the user specified in `oauth2.txt` to access printers;
this limited you if multiple users own printers. To access printers owned by other users,
you had to make additional `oauth2.txt` files referencing other owners.
Now you can use `<UserTypeEntity>` to specifiy a printer owner and GAM will use service account access.

To use this option you must update your Service Account authentication:
* `gam user user@domain.com check serviceaccount`

## Manage printers
```
gam [<UserTypeEntity>] update printer|printers <PrinterIDEntity> <PrinterAttribute>+
gam [<UserTypeEntity>] delete printer|printers <PrinterIDEntity>
```
## Display printers
```
gam [<UserTypeEntity>] info printer|printers <PrinterIDEntity>
        [everything] [extrafields <PrinterExtraFieldList>] 
gam [<UserTypeEntity>] show printer|printers
        [(query <QueryPrinter>)|(queries <QueryPrinterList>)]
        [type <String>] [status <String>]
        [include_save_to_google_docs [<Boolean>]]
        [extrafields <PrinterExtraFieldList>]
gam [<UserTypeEntity>] print printer|printers [todrive <ToDriveAttribute>*]
        [(query <QueryPrinter>)|(queries <QueryPrinterList>)]
        [type <String>] [status <String>]
        [include_save_to_google_docs [<Boolean>]]
        [extrafields <PrinterExtraFieldList>] [delimiter <Character>]
```
Users have a printer with id `__google__docs` and name `Save to Google Docs`. This printer will not
be displayed by default; to have it displayed, use the `include_save_to_google_docs` option.

## Add printer shares
```
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> create|add user|manager|owner
        [usersonly|groupsonly] <PrinterACLScopeEntity> [notify]
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> create|add print public
```
When `<PrinterACLScopeEntity>` specifies a group or groups:
* `usersonly` - Only the user members from the specified groups are added/deleted
* `groupsonly` - Only the group members from the specified groups are added/deleted

## Delete printer shares
```
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> delete [usersonly|groupsonly] <PrinterACLScopeEntity>
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> delete public
```
When `<PrinterACLScopeEntity>` specifies a group or groups:
* `usersonly` - Only the user members from the specified groups are added/deleted
* `groupsonly` - Only the group members from the specified groups are added/deleted

## Synchronize printer shares
A synchronize  operation gets the current shares for a printer and compares it to the `<PrinterACLScopeEntity>`.
```
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> sync user|manager|owner
        [usersonly|groupsonly] [addonly|removeonly] <PrinterACLScopeEntity> [notify]
```
When `<PrinterACLScopeEntity>` specifies a group or groups:
* `usersonly` - Only the user members from the specified groups are added/deleted
* `groupsonly` - Only the group members from the specified groups are added/deleted

Default:
* members in the `<PrinterACLScopeEntity>` that are not in the current shares will be added
* members in the current shares that are not in the `<PrinterACLScopeEntity>` will deleted

When the `addonly` option is specified:
* members in the `<PrinterACLScopeEntity>` that are not in the current shares will be added
* members in the current shares that are not in the `<PrinterACLScopeEntity>` will not be deleted

When the `removeonly` option is specified:
* members in the `<PrinterACLScopeEntity>` that are not in the current shares will not be added
* members in the current shares that are not in the `<PrinterACLScopeEntity>` will be deleted

## Delete printer shares by role
```
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> wipe user|manager|owner
```
## Display printer shares
```
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> showacls
gam [<UserTypeEntity>] printer|printers <PrinterIDEntity> printacls [todrive <ToDriveAttribute>*]
```
