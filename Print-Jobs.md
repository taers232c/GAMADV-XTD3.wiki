# Print Jobs
- [API documentation](#api-documentation)
- [Collections of Users](Collections-of-Users)
- [Definitions](#definitions)
- [Access](#Access)
- [Manage print jobs](#manage-print-jobs)
- [Download print jobs](#download-print-jobs)
- [Display print jobs](#display-print-jobs)

## API documentation
* https://developers.google.com/cloud-print/docs/appInterfaces
* https://developers.google.com/cloud-print/docs/proxyinterfaces#fetch
* https://developers.google.com/cloud-print/docs/appInterfaces#jobs
* https://developers.google.com/cloud-print/docs/appInterfaces#parameters_3

## Definitions
```
<PrinterID> ::= <String>
<PrintJobID> ::= <String>
<PrintJobIDList> ::= "<PrintJobID>(,<PrintJobID>)*"
<PrintJobEntity> ::= <PrintJobIDList> | <FileSelector> | <CSVkmdSelector>

<QueryPrintJob> ::= <String>
        See: https://developers.google.com/cloud-print/docs/appInterfaces#parameters_3
<QueryPrintJobList> ::= "<QueryPrintJob>(,<QueryPrintJob>)*"
<PrintJobAge> ::= <Number>(m|h|d|w)
<PrintJobOrderByFieldName> ::=
        create_time|status|title
<PrintJobStatus> ::= done|error|held|in_progress|queued|submitted
```
## Access
By default, GAM uses client access and the user specified in `oauth2.txt` to access printers;
this limited you if multiple users own printers. To access printers owned by other users,
you had to make additional `oauth2.txt` files referencing other owners.
Now you can use `<UserTypeEntity>` to specifiy a printer owner and GAM will use service account access.

To use this option you must update your Service Account authentication:
* `gam user user@domain.com check serviceaccount`

## Manage print jobs
```
gam [<UserTypeEntity>] printjob <PrinterID> submit <FileName>|<URL> [name|title <String>] (tag <String>)*
gam [<UserTypeEntity>] printjob|printjobs <PrintJobEntity> cancel
gam [<UserTypeEntity>] printjob|printjobs <PrintJobEntity> delete
gam [<UserTypeEntity>] printjob|printjobs <PrintJobEntity> resubmit <PrinterID>
```
## Download print jobs
```
gam [<UserTypeEntity>] printjob|printjobs <PrinterID>|any fetch
        [(query <QueryPrintJob>)|(queries <QueryPrintJobList>)]
        [olderthan|newerthan <PrintJobAge>] [status <PrintJobStatus>]
        [orderby <PrintJobOrderByFieldName> [ascending|descending]]
        [owner|user <EmailAddress>]
        [limit <Number>] [drivedir|(targetfolder <FilePath>)]
```
## Display print jobs
```
gam [<UserTypeEntity>] print printjob|printjobs [todrive <ToDriveAttribute>*] [printer|printerid <PrinterID>]
        [(query <QueryPrintJob>)|(queries <QueryPrintJobList>)]
        [olderthan|newerthan <PrintJobAge>] [status <PrintJobStatus>]
        [orderby <PrintJobOrderByFieldName> [ascending|descending]]
        [owner|user <EmailAddress>]
        [limit <Number>] [delimiter <Character>]
```
