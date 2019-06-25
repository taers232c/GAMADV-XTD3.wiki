# Users - Gmail - S/MIME
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Manage Gmail S/MIME](#manage-gmail-smime)
- [Display Gmail S/MIME](#display-gmail-smime)

## API documentation
* https://developers.google.com/gmail/api/v1/reference/users/settings/sendAs/smimeInfo

## Definitions
```
<DomainName> ::= <String>(.<String>)+
<EmailAddress> ::= <String>@<DomainName>
<FileName> ::= <String>
<Password> ::= <String>
<S/MIMEID> ::= <String>
```
## Manage Gmail S/MIME
```
gam <UserTypeEntity> add smime file <FileName> [password <Password>]
        [sendas|sendasemail <EmailAddress>] [default]
gam <UserTypeEntity> update smime [id <S/MIMEID>]
        [sendas|sendasemail <EmailAddress>] [default]
gam <UserTypeEntity> delete smime [id <S/MIMEID>]
        [sendas|sendasemail <EmailAddress>]
```
## Display Gmail S/MIME
```
gam <UserTypeEntity> show smimes [primaryonly]
gam <UserTypeEntity> print smimes [todrive <ToDriveAttribute>*] [primaryonly]
```
