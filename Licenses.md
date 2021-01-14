# Licenses
- [API documentation](#api-documentation)
- [License Products and SKUs](#license-products-and-skus)
- [Definitions](#definitions)
- [Display license counts](#display-license-counts)
- [Display licenses](#display-licenses)
- [Add licenses](#add-licenses)
- [Update licenses](#update-licenses)
- [Delete licenses](#delete-licenses)
- [Synchronize licenses](#synchronize-licenses)

## API documentation
* https://developers.google.com/admin-sdk/licensing/v1/reference/licenseAssignments

## License Products and SKUs
* https://developers.google.com/admin-sdk/licensing/v1/how-tos/products

| Product Name | Product ID |
|--------------|------------|
| Cloud Identity Free | 101001 |
| Cloud Identity Premium | 101005 |
| G Suite Archived | 101034 |
| G Suite Enterprise for Education | 101031 |
| Google Chrome Device Management | Google-Chrome-Device-Management |
| Google Drive Storage | Google-Drive-storage |
| Google Vault |Google-Vault |
| Google Voice | 101033 |
| Google Workspace | Google-Apps |

| License Name | License SKU | Abbreviation  |
|--------------|-------------|---------------|
| Cloud Identity Free | 1010010001 | cloudidentity |
| Cloud Identity Premium | 1010050001 | cloudidentitypremium |
| G Suite Basic | Google-Apps-For-Business | gsuitebasic |
| G Suite Business Archived | 1010340002 | gsuitebusinessarchived |
| G Suite Business | Google-Apps-Unlimited | gsuitebusiness |
| G Suite Enterprise Plus Archived | 1010340001 | gsuiteenterprisearchived |
| G Suite Enterprise for Education (Student) | 1010310003 | gsuiteenterpriseeducationstudent |
| G Suite Enterprise for Education | 1010310002 | gsuiteenterpriseeducation |
| G Suite Free/Standard | Google-Apps | standard |
| G Suite Government | Google-Apps-For-Government | gsuitegov |
| G Suite Lite | Google-Apps-Lite | gsuitelite |
| G Suite Message Security | Google-Apps-For-Postini | postini |
| Google Chrome Device Management | Google-Chrome-Device-Management | cdm |
| Google Drive Storage 20gb | Google-Drive-storage-20GB | 20gb |
| Google Drive Storage 50gb | Google-Drive-storage-50GB | 50gb |
| Google Drive Storage 200gb | Google-Drive-storage-200GB | 200gb |
| Google Drive Storage 400gb | Google-Drive-storage-400GB | 400gb |
| Google Drive Storage 2TB | Google-Drive-storage-2TB | 2tb |
| Google Drive Storage 4TB | Google-Drive-storage-4TB | 4tb |
| Google Drive Storage 8TB | Google-Drive-storage-8TB | 8tb |
| Google Drive Storage 16TB | Google-Drive-storage-16TB | 16tb |
| Google Vault Former Employee | Google-Vault-Former-Employee | vfe |
| Google Vault | Google-Vault | vault |
| Google Voice Premier | 1010330002 | voicepremier |
| Google Voice Standard | 1010330004 | voicestandard |
| Google Voice Starter | 1010330003 | voicestarter |
| Google Workspace Business Plus | 1010020025 | wsbizplus |
| Google Workspace Business Standard | 1010020028 | wsbizstan |
| Google Workspace Business Starter | 1010020027 | wsbizstart |
| Google Workspace Enterprise Essentials | 1010060003 | wsentess |
| Google Workspace Enterprise Plus | 1010020020 | wsentplus |
| Google Workspace Enterprise Standard | 1010020026 | wsentstan |
| Google Workspace Essentials | 1010060001 | wsess |
| Google Drive Storage 1TB | Google-Drive-storage-1TB | 1tb |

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

## Add licenses
```
gam <UserTypeEntity> add license <SKUID> [product|productid <ProductID>]
        [preview] [actioncsv]
```
If `preview` is specified, the changes will be previewed but not executed.

If `actioncsv` is specified, a CSV file with columns `user,productId,skuId,action,message` is generated
that shows the actions performed when adding the licenses.

## Update licenses
```
gam <UserTypeEntity> update license <SKUID> [product|productid <ProductID>] [from] <SKUID>
        [preview] [actioncsv]
```
If `preview` is specified, the changes will be previewed but not executed.

If `actioncsv` is specified, a CSV file with columns `user,productId,oldskuId,skuId,action,message` is generated
that shows the actions performed when updating the licenses.

## Delete licenses
```
gam <UserTypeEntity> delete|del license <SKUID> [product|productid <ProductID>]
         [preview] [actioncsv]
```
If `preview` is specified, the changes will be previewed but not executed.

If `actioncsv` is specified, a CSV file with columns `user,productId,skuId,action,message` is generated
that shows the actions performed when deleting the licenses.

## Synchronize licenses
```
gam <UserTypeEntity> sync license <SKUID> [product|productid <ProductID>]
        [addonly|removeonly] [preview] [actioncsv]
```
* GAM determines which users currently hold a license for `<SKUID>`.

Default:
* The license will be deleted for all current license holders that are not in `<UserTypeEntity>`.
* The license will be added for all users in `<UserTypeEntity>` that are not current license holders.

When the `addonly` option is specified:
* The license will not be deleted for all current license holders that are not in `<UserTypeEntity>`.
* The license will be added for all users in `<UserTypeEntity>` that are not current license holders.

When the `removeonly` option is specified:
* The license will be deleted for all current license holders that are not in `<UserTypeEntity>`.
* The license will not be added for all users in `<UserTypeEntity>` that are not current license holders.

If `preview` is specified, the changes will be previewed but not executed.

If `actioncsv` is specified, a CSV file with columns `user,productId,skuId,action,message` is generated
that shows the actions performed when adding and deleting the licenses.
