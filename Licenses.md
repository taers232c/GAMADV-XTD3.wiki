# Licenses
- [API documentation](#api-documentation)
- [Definitions](#definitions)
- [Display license counts](#display-license-counts)
- [Display licenses](#display-licenses)

## API documentation
* https://developers.google.com/admin-sdk/licensing/v1/reference/licenseAssignments

## Definitions
```
<ProductID> ::=
        Google-Apps|
        Google-Chrome-Device-Management|
        Google-Coordinate|
        Google-Drive-storage|
        Google-Vault|
        101001|101005|101031|101033|101034
<ProductIDList> ::= "(<ProductID>|SKUID>)(,<ProductID>|SKUID>)*"

<SKUID> ::=
        cloudidentity|identity|1010010001|
        cloudidentitypremium|identitypremium|1010050001|
        free|standard|Google-Apps|
        gafb|gafw|basic|gsuitebasic|Google-Apps-For-Business|
        gafg|gsuitegovernment|gsuitegov|Google-Apps-For-Government|
        gams|postini|gsuitegams|gsuitepostini|gsuitemessagesecurity|Google-Apps-For-Postini|
        gal|gsl|lite|gsuitelite|Google-Apps-Lite|
        gau|gsb|unlimited|gsuitebusiness|Google-Apps-Unlimited|
        wsentplus|workspaceenterpriseplus|gae|gse|enterprise|gsuiteenterprise|1010020020|
        wsbizplus|workspacebusinessplus|1010020025|
        wsentstan|workspaceenterprisestandard|'1010020026|
        wsbizstart|workspacebusinessstarter|1010020027|
        wsbizstan|workspacebusinessstandard|1010020028|
        gsefe|e4e|gsuiteenterpriseeducation|1010310002|
        gsefes|e4es|gsuiteenterpriseeducationstudent|1010310003|
        gsbau|businessarchived|gsuitebusinessarchived|1010340002|
        gseau|enterprisearchived|gsuiteenterprisearchived|1010340001|
        gvstarter|voicestarter|googlevoicestarter|1010330003|
        gvstandard|voicestandard|googlevoicestandard|1010330004|
        gvpremier|voicepremier|googlevoicepremier|1010330002|
        chrome|cdm|googlechromedevicemanagement|Google-Chrome-Device-Management|
        wsess|workspaceesentials|gsuiteessentials|essentials|d4e|driveenterprise|drive4enterprise|1010060001|
        wsentess|workspaceenterpriseessentials|1010060003|
        drive20gb|20gb|googledrivestorage20gb|Google-Drive-storage-20GB|
        drive50gb|50gb|googledrivestorage50gb|Google-Drive-storage-50GB|
        drive200gb|200gb|googledrivestorage200gb|Google-Drive-storage-200GB|
        drive400gb|400gb|googledrivestorage400gb|Google-Drive-storage-400GB|
        drive1tb|1tb|googledrivestorage1tb|Google-Drive-storage-1TB|
        drive2tb|2tb|googledrivestorage2tb|Google-Drive-storage-2TB|
        drive4tb|4tb|googledrivestorage4tb|Google-Drive-storage-4TB|
        drive8tb|8tb|googledrivestorage8tb|Google-Drive-storage-8TB|
        drive16tb|16tb|googledrivestorage16tb|Google-Drive-storage-16TB|
        vault|googlevault|Google-Vault|
        vfe|googlevaultformeremployee|Google-Vault-Former-Employee
<SKUIDList> ="<SKUID>(,<SKUID>)*"
```
## Display license counts
```
gam show licenses [(products|product <ProductIDList>)|(skus|sku <SKUIDList>)|allskus|gsuite]
```
By default, license counts are displayed for all Google products; use these options to select which producte/SKU license counts to display:
* `products|product <ProductIDList>` - Select specific products
* `skus|sku <SKUIDList>` - Select specific SKUs
* `allskus` - Select all Google product SKUs
* `gsuite` - Select GSuite products: Google-Apps and 101031

## Display licenses
```
gam print licenses [todrive <ToDriveAttributes>*]
        [(products|product <ProductIDList>)|(skus|sku <SKUIDList>)|allskus|gsuite]
        [countsonly]
```
By default, licenses are displayed for all Google products; use these options to select which producte/SKU licenses to display:
* `products|product <ProductIDList>` - Select specific products
* `skus|sku <SKUIDList>` - Select specific SKUs
* `allskus` - Select all Google product SKUs
* `gsuite` - Select GSuite products: Google-Apps and 101031

By default, users and their licenses are displayed; use the `countsonly` option to only display total license counts.
