# Print Jobs
- [API documentation](#api-documentation)
- [Definitions](#definitions)
- [Manage print jobs](#manage-print-jobs)
- [Download print jobs](#download-print-jobs)
- [Display print jobs](#display-print-jobs)

## API documentation
* https://developers.google.com/cloud-print/docs/appInterfaces
* https://developers.google.com/cloud-print/docs/proxyinterfaces#fetch
* https://developers.google.com/cloud-print/docs/appInterfaces#jobs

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
## Manage print jobs
```
gam printjob <PrinterID> submit <FileName>|<URL> [name|title <String>] (tag <String>)*
gam printjob|printjobs <PrintJobEntity> cancel
gam printjob|printjobs <PrintJobEntity> delete
gam printjob|printjobs <PrintJobEntity> resubmit <PrinterID>
```
## Download print jobs
```
gam printjob|printjobs <PrinterID>|any fetch
        [(query <QueryPrintJob>)|(queries <QueryPrintJobList>)]
        [olderthan|newerthan <PrintJobAge>] [status <PrintJobStatus>]
        [orderby <PrintJobOrderByFieldName> [ascending|descending]]
        [owner|user <EmailAddress>]
        [limit <Number>] [drivedir|(targetfolder <FilePath>)]
```
## Display print jobs
```
gam print printjob|printjobs [todrive <ToDriveAttribute>*] [printer|printerid <PrinterID>]
        [(query <QueryPrintJob>)|(queries <QueryPrintJobList>)]
        [olderthan|newerthan <PrintJobAge>] [status <PrintJobStatus>]
        [orderby <PrintJobOrderByFieldName> [ascending|descending]]
        [owner|user <EmailAddress>]
        [limit <Number>] [delimiter <Character>]
```
