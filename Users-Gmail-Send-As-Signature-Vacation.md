# Users - Gmail - Send As/Signature/Vacation
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Manage sendas](#manage-sendas)
- [Display sendas](#manage-sendas)
- [Manage signature](#manage-signature)
- [Display signature](#manage-signature)
- [Manage vacation](#manage-vacation)
- [Display vacation](#manage-vacation)
- [User attribute `replace <Tag> <UserReplacement>` processing](Tag-Replace)

## API documentation
* https://developers.google.com/gmail/api/v1/reference/users/settings/sendAs
* https://developers.google.com/gmail/api/v1/reference/users/settings

## Definitions
```
<FalseValues>= false|off|no|disabled|0
<TrueValues> ::= true|on|yes|enabled|1
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<EmailAddressList> ::= "<EmailAddress>(,<EmailAddress>)*"
<EmailAddressEntity> ::= <EmailAddressList> | <FileSelector> | <CSVkmdSelector> | <CSVDataSelector>
<Charset> ::= ascii|mbcs|utf-8|utf-8-sig|utf-16|<String>
<Password> ::= <String>
<SMTPHostName> ::= <String>
<Tag> ::= <String>
<UserName> ::= <String>
<UserReplacement> ::= (field:<UserReplacementFieldName>)|(schema:<SchemaName>.<FieldName>)|<String>
```
## Manage sendas
```
gam <UserTypeEntity> [add] sendas <EmailAddress> <Name> [signature|sig <String>|(file <FileName> [charset <CharSet>]) (replace <Tag> <UserReplacement>)*]
        [html [<Boolean>]] [replyto <EmailAddress>] [default] [treatasalias <Boolean>]
        [smtpmsa.host <SMTPHostName> smtpmsa.port 25|465|587 smtpmsa.username <UserName> smtpmsa.password <Password> [smtpmsa.securitymode none|ssl|starttls]]
gam <UserTypeEntity> update sendas <EmailAddress> [name <Name>] [signature|sig <String>|(file <FileName> [charset <CharSet>]) (replace <Tag> <UserReplacement>)*]
        [html [<Boolean>]] [replyto <EmailAddress>] [default] [treatasalias <Boolean>]
gam <UserTypeEntity> delete sendas <EmailAddressEntity>
```
You can allow users to send mail through an external SMTP server when configuring a sendas address hosted outside your email domains. You must enable
this capability in Admin Console/Apps/G Suite/Gmail/Advanced settings/End User Access/Allow per-user outbound gateways.

## Display sendas
```
gam <UserTypeEntity> show sendas [compact|format|html]
gam <UserTypeEntity> info sendas <EmailAddressEntity> [compact|format|html]
gam <UserTypeEntity> print sendas [todrive <ToDriveAttribute>*]
```
These are the output formatting options:
* `compact` - Escape carriage returns as \r and newlines as \n in original HTML; this format produces output that can be used as input to Gam
* `format` - Strip HTML keywords leaving basic printable information
* `html` - Show original HTML; this is the default option; the output is human readable but cannot be used an input to Gam

## Manage signature
```
gam <UserTypeEntity> signature|sig <String>|(file <FileName> [charset <Charset>]) (replace <Tag> <UserReplacement>)*
        [html [<Boolean>]] [name <String>] [replyto <EmailAddress>] [default] [primary] [treatasalias <Boolean>]
```
## Display signature
```
gam <UserTypeEntity> show signature|sig [compact|format|html] [primary]
```
These are the output formatting options:
* `compact` - Escape carriage returns as \r and newlines as \n in original HTML; this format produces output that can be used as input to Gam
* `format` - Strip HTML keywords leaving basic printable information
* `html` - Show original HTML; this is the default option; the output is human readable but cannot be used an input to Gam

## Manage vacation
```
gam <UserTypeEntity> vacation <Boolean> subject <String> [message <String>|(file <FileName> [charset <CharSet>])] (replace <Tag> <UserReplacement>)*
        [html [<Boolean>]] [contactsonly] [domainonly] [start|startdate <Date>] [end|enddate <Date>]
```
## Display vacation
```
gam <UserTypeEntity> show vacation [compact|format|html] [enabledonly]
gam <UserTypeEntity> print vacation [enabledonly] [todrive <ToDriveAttribute>*]
```
These are the output formatting options:
* `compact` - Escape carriage returns as \r and newlines as \n in original HTML; this format produces output that can be used as input to Gam
* `format` - Strip HTML keywords leaving basic printable information
* `html` - Show original HTML; this is the default option; the output is human readable but cannot be used an input to Gam

* `enabledonly` - Do not display users with vacation autoreply disabled.
