# Chrome Policies

- [Chrome Policies](#chrome-policies)
  - [API documentation](#api-documentation)
  - [Definitions](#definitions)
  - [Update Chrome policy](#update-chrome-policy)
  - [Delete Chrome policy](#delete-chrome-policy)
  - [Display Chrome policies](#display-chrome-policies)
  - [Display Chrome policy schemas](#display-chrome-policy-schemas)

## API documentation

* https://developers.google.com/chrome/policy/guides/policy-api
* https://developers.google.com/chrome/policy/guides/policy-schemas

## Notes
To use these features you must add the `Chrome Policy API` to your project and authorize
the appropriate scope: `Chrome Policy API (supports readonly)`.
```
gam update project
gam oauth create
```

## Definitions
```
<AppID> ::= <String>
<OrgUnitID> ::= id:<String>
<OrgUnitPath> ::= /|(/<String>)+
<OrgUnitItem> ::= <OrgUnitID>|<OrgUnitPath>
<PrinterID> ::= <String>
<SchemaName> ::= <String>
```
## Update Chrome policy
You can update a policy for all printers/users within an OU or for a specific printer within an OU.
```
gam update chromepolicy (<SchemaName> (<Field> <Value>)+)+
        ou|org|orgunit <OrgUnitItem> [(printerid <PrinterID>)|(appid <AppID>)]
```
### Example
Restrict students from adding addittional printers and set default printing to black and white.
```
gam update chromepolicy chrome.users.UserPrintersAllowed userPrintersAllowed false chrome.users.DefaultPrintColor printingColorDefault MONOCHROME orgunit "/Students" 
```
## Delete Chrome policy
You can delete a policy for all printers/users within an OU or for a specific printer within an OU.
```
gam delete chromepolicy <SchemaName>+
        ou|org|orgunit <OrgUnitItem> [(printerid <PrinterID>)|(appid <AppID>)]
```
## Display Chrome policies
You can display a policy for all printers/users within an OU or for a specific` printer within an OU.
```
gam show chromepolicies
        ou|org|orgunit <OrgUnitItem> [(printerid <PrinterID>)|(appid <AppID>)]
```
## Display Chrome policy schemas
```
gam show chromeschemas
        [filter <String>]
```
By default, all Chrome policy schemas are displayed; use `filter <String>` to display a particular schema based on fields like its resource name, description and additionalTargetKeyNames.