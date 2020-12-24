# Licenses
- [API documentation](#api-documentation)
- [License Products and SKUs](#license-products-and-skus)
- [Definitions](#definitions)
- [Display license counts](#display-license-counts)
- [Display licenses](#display-licenses)

## API documentation
* https://developers.google.com/admin-sdk/licensing/v1/reference/licenseAssignments

## License Products and SKUs
* https://developers.google.com/admin-sdk/licensing/v1/how-tos/products

| License SKU              | Abbreviation  |
|--------------------------|---------------|
| Cloud Identity Free | cloudidentity |
| Cloud Identity Premium | cloudidentitypremium |
| G Suite Basic | gsuitebasic |
| G Suite Business | gsuitebusiness |
| G Suite Business Archived | gsuitebusinessarchived |
| G Suite Enterprise Archived | gsuiteenterprisearchived |
| G Suite Enterprise for Education | gsuiteenterpriseeducation |
| G Suite Enterprise for Education (Student) | gsuiteenterpriseeducationstudent |
| G Suite Free/Standard | standard |
| G Suite Government | gsuitegov |
| G Suite Lite | gsuitelite |
| G Suite Message Security | postini |
| Google Chrome Device Management | cdm |
| Google Drive Storage 20gb | 20gb |
| Google Drive Storage 50gb | 50gb |
| Google Drive Storage 200gb | 200gb |
| Google Drive Storage 400gb | 400gb |
| Google Drive Storage 1tb | 1tb |
| Google Drive Storage 2tb | 2tb |
| Google Drive Storage 4tb | 4tb |
| Google Drive Storage 8tb | 8tb |
| Google Drive Storage 16tb | 16tb |
| Google Vault | vault |
| Google Vault Former Employee | vfe |
| Google Voice Starter | voicestarter |
| Google Voice Standard | voicestandard |
| Google Voice Premier | voicepremier |
| Google Workspace Business Starter | wsbizstart |
| Google Workspace Business Standard | wsbizstan |
| Google Workspace Business Plus | wsbizplus |
| Google Workspace Enterprise Essentials | wsentess |
| Google Workspace Enterprise Standard | wsentstan |
| Google Workspace Enterprise Plus | wsentplus |
| Google Workspace Essentials | wsess |

## Definitions
```
<ProductID> ::=
        Google-Apps |
        Google-Chrome-Device-Management |
        Google-Coordinate |
        Google-Drive-storage |
        Google-Vault |
        101001 | 101005 | 101031 | 101033 | 101034
<ProductIDList> ::= "(<ProductID>|SKUID>)(,<ProductID>|SKUID>)*"

<SKUID> ::=
        cdm | chrome | googlechromedevicemanagement | Google-Chrome-Device-Management |
        cloudidentity | identity | 1010010001 |
        cloudidentitypremium | identitypremium | 1010050001 |
        drive20gb | 20gb | googledrivestorage20gb | Google-Drive-storage-20GB |
        drive50gb | 50gb | googledrivestorage50gb | Google-Drive-storage-50GB |
        drive200gb | 200gb | googledrivestorage200gb | Google-Drive-storage-200GB |
        drive400gb | 400gb | googledrivestorage400gb | Google-Drive-storage-400GB |
        drive1tb | 1tb | googledrivestorage1tb | Google-Drive-storage-1TB |
        drive2tb | 2tb | googledrivestorage2tb | Google-Drive-storage-2TB |
        drive4tb | 4tb | googledrivestorage4tb | Google-Drive-storage-4TB |
        drive8tb | 8tb | googledrivestorage8tb | Google-Drive-storage-8TB |
        drive16tb | 16tb | googledrivestorage16tb | Google-Drive-storage-16TB |
        free | standard | Google-Apps |
        gafb | gafw | basic | gsuitebasic | Google-Apps-For-Business |
        gafg | gsuitegovernment | gsuitegov | Google-Apps-For-Government |
        gal | gsl | lite | gsuitelite | Google-Apps-Lite |
        gams | postini | gsuitegams | gsuitepostini | gsuitemessagesecurity | Google-Apps-For-Postini |
        gau | gsb | unlimited | gsuitebusiness | Google-Apps-Unlimited |
        gsbau | businessarchived | gsuitebusinessarchived | 1010340002 |
        gseau | enterprisearchived | gsuiteenterprisearchived | 1010340001 |
        gsefe | e4e | gsuiteenterpriseeducation | 1010310002 |
        gsefes | e4es | gsuiteenterpriseeducationstudent | 1010310003 |
        gvstarter | voicestarter | googlevoicestarter | 1010330003 |
        gvstandard | voicestandard | googlevoicestandard | 1010330004 |
        gvpremier | voicepremier | googlevoicepremier | 1010330002 |
        vault | googlevault | Google-Vault |
        vfe | googlevaultformeremployee | Google-Vault-Former-Employee |
        wsbizstart | workspacebusinessstarter | 1010020027 |
        wsbizstan | workspacebusinessstandard | 1010020028 |
        wsbizplus | workspacebusinessplus | 1010020025 |
        wsentess | workspaceenterpriseessentials | 1010060003 |
        wsentstan | workspaceenterprisestandard | 1010020026 |
        wsentplus | workspaceenterpriseplus | gae | gse | enterprise | gsuiteenterprise | 1010020020 |
        wsess | workspaceesentials | gsuiteessentials | essentials | d4e | driveenterprise | drive4enterprise | 1010060001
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
