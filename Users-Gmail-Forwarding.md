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
<EmailAddressEntity> ::= <EmailAddressList>|<FileSelector>|<CSVkmdSelector>|<CSVDataSelector>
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

## Examples
Here's an example of how to get a list of all users with forwarding enabled and send that list to a Google Sheet, and to use multiprocessing to speed it up a little. Limiting the number of parallel threads to 5 to not be rate-limited by the API.

`gam config auto_batch_min 1 num_threads 5 redirect csv ./forwards.csv multiprocess all users print forwards enabledonly todrive`

Here's an example of getting the same type of list but instead based of a list of staff OUs, where the header in the local file StaffOUs.csv is OU.

`gam config auto_batch_min 1 num_threads 5 redirect csv ./StaffForwards.csv multiprocess csvdatafile ous_ns StaffOUs.csv:OU print forwards enabledonly todrive`
