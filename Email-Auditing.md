# Email Auditing
- [API documentation](#api-documentation)
- [Definitions](#definitions)
- [Using GPG with Audits](#using-gpg-with-audits)
  - [Downloading GPG](#downloading-gpg)
    - [Windows Users](#windows-users)
    - [Linux Users](#linux-users)
    - [Mac Users](#mac-users)
  - [Creating/Uploading the Key](#creatinguploading-the-key)
  - [Uploading the GPG Key](#uploading-the-gpg-key)
- [Manage email export requests](#manage-email-export-requests)
- [Download email export requests](#download-email-export-requests)
- [Decrypt downloaded export requests with GPG](#decrypt-downloaded-export-requests-with-gpg)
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
## Using GPG with Audits

Google's Servers use GPG to encrypt files that you request via the Audit API for account activity and mailbox export. Before you can successfully request a user account activity log or mailbox export, you need to create a GPG and upload it to Google's Servers for their use.

### Downloading GPG
You need a 1.4.x version of GPG.

#### Windows Users
A Windows version of GPG can be downloaded [here](ftp://ftp.gnupg.org/gcrypt/binary/gnupg-w32cli-1.4.23.exe). I suggest installing it to an easy to remember location like C:\GPG.

#### Linux Users
GPG comes with many Linux distributions by default. Try opening a Terminal and typing:
```
gpg --version
```
if you get an error, visit your Linux Distributions website and search for instructions on installing GPG.

#### Mac Users
You can download a version of GPG for Macs [here](https://gpgtools.org/). Download the GPG Suite and run the package installer. The GUI suite will open. You can quit it and continue as below or use the GUI to generate your key.

### Creating/Uploading the Key
Run the command:
```
gpg --gen-key --expert
```
you will be prompted for the kind of key you want, choose "RSA and RSA (default)".

Next you'll be prompted for the keysize. This determines how strong the encryption is. If you're not paranoid about security, I suggest choosing a smaller key size as bigger keys will take longer to encrypt/decrypt your data thus greatly slowing down the process (especially for large exports), 1024 should be fine in most cases.

Next you'll be prompted for how long the key should be valid. Specify 0 so that the key does not expire.

Next you'll be prompted for your name, email address and a comment. Remember the name you enter, you'll need it for the next step. Google doesn't really use this information so feel free to make something up if you want.

Finally, you'll be prompted for a passphrase, you'll need this passphrase in order to decrypt activity logs and exports so make sure you remember what it is!

Do not base64 encode your public key file, Gam performs this operation for you.

### Uploading the GPG Key
You can now upload your key to Google's Servers with either of the following two ways:
```
gpg --export --armor -a "Your Name" | gam audit uploadkey
```
where "Your Name" is the name you entered for yourself in the `gpg --gen-key --expert` command. This will output the GPG key and "pipe" it into GAM, telling GAM to upload the key to Google.

```
gpg --export --armor -a "Your Name" > <FileName>
gam audit uploadkey <FileName>
```
where "Your Name" is the name you entered for yourself in the `gpg --gen-key --expert` command. This write the GPG key into `<FileName>`, which you then upload to Google.

## Manage email export requests
```
gam audit export request <EmailAddress> [begin <DateTime>] [end <DateTime>]
        [search <QueryGmail>] [headersonly] [includedeleted]
gam audit export delete <EmailAddress> <RequestID>
gam audit export status [<EmailAddress> <RequestID>]
gam audit export watch <EmailAddress> <RequestID>
```
## Download email export requests
Once the status of an export request is `COMPLETED`, it can be downloaded.
```
gam audit export download <EmailAddress> <RequestID> [targetfolder <FilePath>]
```
## Decrypt downloaded export requests with GPG
Once you've submitted export requests, the requests complete and you download requests, you can decrypt the data with GPG.
```
gpg --output <decrypted file> --decrypt <encrypted file> 
```
`<encrypted file>` is one of the files GAM downloaded from a completed activity or export request. In the case of exports, you may have multiple files to decrypt.
```
gpg --output export-testuser1-1023424336-0.mbox --decrypt export-testuser1-1023424336-0.mbox.gpg
```
this will create a file export-testuser1-1023424336-0.mbox with the decrypted results.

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
