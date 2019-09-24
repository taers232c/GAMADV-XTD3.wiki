# Email Auditing
- [API documentation](#api-documentation)
- [Definitions](#definitions)
- [Upload Public key](#upload-public-key)
- [Manage email export requests](#manage-email-export-requests)
- [Manage email monitoring](#manage-email-monitoring)

## API documentation
* https://developers.google.com/admin-sdk/email-audit/auth#uploading_the_public_key
* https://developers.google.com/admin-sdk/email-audit/

## Definitions
```
<DateTime> ::=
        <Year>-<Month>-<Day>(<Space>|T)<Hour>:<Minute> |
        (+|-)<Number>(m|h|d|w|y) |
        never|
        now|today
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<DestEmailAddress> ::= <EmailAddress>
<RequestID> ::= <String>
<QueryGmail> ::= <String> See: https://support.google.com/mail/answer/7190
```
## Upload Public key
```
gam audit uploadkey <FileName>
```
Do not base64 encode your public key file, Gam performs this operation for you.

## Manage email export requests
```
gam audit export request <EmailAddress> [begin <DateTime>] [end <DateTime>]
        [search <QueryGmail>] [headersonly] [includedeleted]
gam audit export delete <EmailAddress> <RequestID>
gam audit export download <EmailAddress> <RequestID> [targetfolder <FilePath>]
gam audit export status [<EmailAddress> <RequestID>]
gam audit export watch <EmailAddress> <RequestID>
```
## Manage email monitoring
```
gam audit monitor create <EmailAddress> <DestEmailAddress>
        [begin <DateTime>] [end <DateTime>]
        [incoming_headers] [outgoing_headers]
        [nochats] [nodrafts] [chat_headers] [draft_headers]
gam audit monitor delete <EmailAddress> <DestEmailAddress>
gam audit monitor list <EmailAddress>
```
`<DestEmailAddress>` is the email address to which the monitor data will be sent.
