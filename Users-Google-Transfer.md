# Users - Google+ - Transfer
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Transfer Google+ profile to another user](#transfer-google-profile-to-another-user)
- [Display data transfers](#display-data-transfers)

## API documentation
* https://developers.google.com/admin-sdk/data-transfer/v1/reference/transfers

## Definitions
```
<UniqueID> ::= uid:<String>
<UserItem> ::= <EmailAddress>|<UniqueID>|<String>
<OldOwnerID> ::= <UserItem>
<NewOwnerID> ::= <UserItem>
<TransferID> ::= <String>
```
## Transfer Google+ profile to another user
```
gam create datatransfer|transfer <OldOwnerID> gplus|googleplus|google+ <NewOwnerID>
```
A `<TransferID>` is returned which can be used to monitor the progress of the transfer.

## Display data transfers
```
gam info datatransfer|transfer <TransferID>
gam print datatransfers|transfers [todrive <ToDriveAttribute>*] [olduser|oldowner <UserItem>] [newuser|newowner <UserItem>]
        [status completed|failed|inprogress|pending] [delimiter <Character>]
```
By default, all data transfer operations are printed, use these options to select specific transfers.
* `olduser|oldowner <UserItem>`
* `newuser|newowner <UserItem>`
* `status completed|failed|inprogress|pending`
