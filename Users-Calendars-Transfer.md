# Users - Calendars - Transfer
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Google background transfers](#google-background-transfers)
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
## Google background transfers
```
gam create datatransfer|transfer <OldOwnerID> calendar <NewOwnerID> [release_resources]
```
There an option to indicate whether to release resources for future events; if the option is not specified, resources will not be released.
* `release_resources` - Release resources for future events.

A `<TransferID>` is returned which can be used to monitor the progress of the transfer.

NOTE: The behavour is not sufficiently defined in the API documentation. As of 2020-06-10, background transfers only transfer future non-private events with at least one guest/resource.

## Display data transfers
```
gam info datatransfer|transfer <TransferID>
gam print datatransfers|transfers [todrive <ToDriveAttribute>*]
        [olduser|oldowner <UserItem>] [newuser|newowner <UserItem>]
        [status completed|failed|inprogress|pending] [delimiter <Character>]
```
By default, all data transfer operations are printed, use these options to select specific transfers.
* `olduser|oldowner <UserItem>`
* `newuser|newowner <UserItem>`
* `status completed|failed|inprogress|pending`
