# Users - Gmail - Forwarding
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Introduction](#introduction)
- [Manage forwarding addresses](#manage-forwarding-addresses)
- [Display forwarding addresses](#display-forwarding-addresses)
- [Manage forwarding](#manage-forwarding)
- [Display forwarding](#display-forwarding)

## API documentation
* https://developers.google.com/gmail/api/v1/reference/users/settings/forwardingAddresses
* https://developers.google.com/gmail/api/v1/reference/users/settings

## Definitions
```
<FalseValues>= false|off|no|disabled|0
<TrueValues> ::= true|on|yes|enabled|1
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<EmailAddressList> ::= "<EmailAddress>(,<EmailAddress>)*"
<EmailAddressEntity> ::= <EmailAddressList> | <FileSelector> | <CSVkmdSelector> | <CSVDataSelector>
```
## Introduction
An email address must be defined as a forwarding address before it can be used to forward.
A user can have multiple forwarding addresses, none or one of them can be active at a time.

## Manage forwarding addresses
```
gam <UserTypeEntity> add forwardingaddress|forwardingaddresses <EmailAddressEntity>
gam <UserTypeEntity> delete forwardingaddress|forwardingaddresses <EmailAddressEntity>
```
## Display forwarding addresses
```
gam <UserTypeEntity> info forwardingaddress|forwardingaddresses <EmailAddressEntity>
gam <UserTypeEntity> show forwardingaddress|forwardingaddresses
gam <UserTypeEntity> print forwardingaddress|forwardingaddresses [todrive <ToDriveAttribute>*]
```
## Manage forwarding
```
gam <UserTypeEntity> forward <FalseValues>
gam <UserTypeEntity> forward <TrueValues> keep|leaveininbox|archive|delete|trash|markread <EmailAddress>
```
## Display forwarding
```
gam <UserTypeEntity> show forward|forwards
gam <UserTypeEntity> print forward|forwards [enabledonly] [todrive <ToDriveAttribute>*]

```
* `enabledonly` - Do not display users with forwarding disabled.
