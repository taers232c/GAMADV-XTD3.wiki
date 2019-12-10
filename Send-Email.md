# Send Email
- [Definitions](#definitions)
- [Send an email](#send-an-email)
- [Send an email to notify a person of their new GSuite account](#send-an-email-to-notify-a-person-of-their-new-gsuite-account)
- [Send an email from multiple users](#send-an-email-from-multiple-users)
- [Simple `replace <Tag> <String>` processing](Tag-Replace)

## Definitions
```
<EmailAddress> ::= <String>@<DomainName>
<EmailAddressList> ::= "<Recipient>(,<Recipient>)*"
<EmailAddressEntity> ::= <EmailAddressList> | <FileSelector> | <CSVkmdSelector>
<RecipientEntity> ::= <EmailAddressEntity> | (select <UserTypeEntity>)
<UserItem> ::= <EmailAddress>|<UniqueID>|<String>
```
## Send an email
```
gam sendemail <RecipientEntity> [from <UserItem>] [replyto <EmailAddress>]
        [cc <RecipientEntity>] [bcc <RecipientEntity>] [singlemessage [<Boolean>]]
        [subject <String>] (message <String>)|(file <FileName> [charset <CharSet>])
        (replace <Tag> <String>)* [html [<Boolean>]] (attach <FileName> [charset <CharSet>])*
```
By default, emails will be sent from the admin user named in oauth2.txt, override this with the `from <UserItem>` option.
Gam gets no indication as to the status of the message delivery; the from user will get a non-delivery receipt if the message
could not be sent to the specified recipients.

By default, messages are sent as plain text, use `html` or `html true` to indicate that the message is HTML.

By default, a separate email is sent to each recipient; this isolates the recipient email addresses.
If any of these options are specified, a single email will be sent to all of the recipients:
* `cc <RecipientEntity>`
* `bcc <RecipientEntity>`
* `singlemessage True`

## Send an email to notify a person of their new GSuite account
You can send a message with account details to an email address when creating a user; this might be the user's secondary email address.
```
gam sendemail <EmailAddress> [from <UserItem>] [replyto <EmailAddress>]
        [subject <String>]
        (textmessage|message <String>)|(textfile|file <FileName> [charset <CharSet>])
        (htmlmessage <String>)|(htmlfile <FileName> [charset <CharSet>])
        (replace <Tag> <String>)* [html [<Boolean>]] (attach <FileName> [charset <CharSet>])
        [newuser <UserItem> firstname|givenname <String> lastname|familyname <string> password <Password>]
```

By default, emails will be sent from the admin user named in oauth2.txt, override this with the `from <UserItem>` option.
Gam gets no indication as to the status of the message delivery; the from user will get a non-delivery receipt if the message
could not be sent to the specified recipients.

By default, messages are sent as plain text, use `html` or `html true` to indicate that the message is HTML.

The `firstname|givenname`, `lastname|familyname` and `password` options are required when `newuser <UserItem>` is specified.

In the subject and message, these strings will be replaced with the specified values:
* `#givenname#` - first/given name
* `#familyname#` - last/family name
* `#email#` - user's email address
* `#user#` - user's email address
* `#username#` - portion of user's email address before @
* `#domain#` - portion of user's email after after @
* `#password#` - password

If `subject` is not specified, the following value will be used:
*    `Welcome to #domain#`

If `message` is not specified, the following value will be used:
*    `Hello #givenname# #familyname#,\n\nYou have a new account at #domain#\nAccount details:\n\nUsername\n#user#\n\nPassword\n#password#\n\n
    Start using your new account by signing in at\nhttps://www.google.com/accounts/AccountChooser?Email=#user#&continue=https://apps.google.com/user/hub\n`

If you want a language/organization specific message, use a template file: `message file <FileName> [charset <CharSet>]`

## Send an email from multiple users
```
gam <UserTypeEntity> sendemail [recipient|to <RecipientEntity>] [replyto <EmailAddress>]
        [cc <RecipientEntity>] [bcc <RecipientEntity>] [singlemessage [<Boolean>]]
        [subject <String>]
        (textmessage|message <String>)|(textfile|file <FileName> [charset <CharSet>])
        (htmlmessage <String>)|(htmlfile <FileName> [charset <CharSet>])
        (replace <Tag> <String>)* [html [<Boolean>]] (attach <FileName> [charset <CharSet>])*
        [newuser <EmailAddress> firstname|givenname <String> lastname|familyname <string> password <Password>]
```
Emails will be sent from the users in `<UserTypeEntity>`. If no `recipient` is specified, the email is sent
to each user in `<UserTypeEntity>`.

Gam gets no indication as to the status of the message delivery; the from user will get a non-delivery receipt if the message
could not be sent to the specified recipients.

By default, messages are sent as plain text, use `htmlmessage', 'htmlfile' or `html true` to indicate that the message is HTML.

By default, a separate email is sent to each recipient; this isolates the recipient email addresses.
If any of these options are specified, a single email will be sent to all of the recipients:
* `cc <RecipientEntity>`
* `bcc <RecipientEntity>`
* `singlemessage True`

