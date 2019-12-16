# Authorization
- [Introduction](#introduction)
- [API documentation](#api-documentation)
- [Python Regular Expressions](Python-Regular-Expressions)
- [Definitions](#definitions)
- [Notes](#notes)
- [Create a new project for GAM authorization](#create-a-new-project-for-gam-authorization)
- [Use an existing project for GAM authorization](#use-an-existing-project-for-gam-authorization)
- [Add additional Service Accounts to a project](#add-additional-service-accounts-to-a-project)
- [Update an existing project for GAM authorization](#update-an-existing-project-for-gam-authorization)
- [Delete an existing project for GAM authorization](#delete-an-existing-project-for-gam-authorization)
- [Display projects](#display-projects)
- [Create GAM Client credentials](#create-gam-client-credentials)
- [Update GAM Client credentials](#update-gam-client-credentials)
- [Delete GAM Client credentials](#delete-gam-client-credentials)
- [Verify GAM Client credentials](#verify-gam-client-credentials)
- [Export GAM Client credentials](#export-gam-client-credentials)
- [Import GAM Client credentials](#import-gam-client-credentials)
- [Full GAM Service Account access](#full-gam-service-account-access)
- [Selective GAM Service Account access](#selective-gam-service-account-access)
- [Configure Limited Access](#configure-limited-access)

## Introduction
GAM requires authorization to perform tasks on your domain; the tasks break down into two categories.
* Client - Manipulate objects in the domain; the Client acts on its own behalf to perform the tasks. Examples: add a user, update a group, delete a class, share a printer.
* Service Account - Manipulate objects that belong to users; the Service Account acts on behalf of the user to perform the tasks. Examples: view user files, calendars.

Important!!! If you are upgrading from a GAM version before 4.85.00, see: [Update GAM Client credentials](#update-gam-client-credentials)

## API documentation
* https://cloud.google.com/resource-manager/reference/rest/v1/projects/create
* https://cloud.google.com/resource-manager/reference/rest/v1/projects/list
* https://developers.google.com/identity/protocols/googlescopes

## Definitions
```
<APIScopeURL> ::= <String>
<APIScopeURLList> ::= "<APIScopeURL>(,<APIScopeURL>)*"
<ProjectID> ::= <String>
        Must match this Python Regular Expression: [a-z][a-z0-9-]{4,28}[a-z0-9]
<ServiceAccountName> ::= <String>
        Must match this Python Regular Expression: [a-z][a-z0-9-]{4,28}[a-z0-9]
```
## Notes

Gam's project commands use a special project from Jay to create/modify your projects. At the moment,
this project is awaiting verification from Google so it can prompt you for authorization; until that
verificayion os complete, use the following steps to authorize his project.

* Go to https://admin.google.com/AdminHome?hl=en#Oauth2ScopeManagement:subtab=trusted
* Click the yellow + Circle at bottom right.
* For app type select "Web Application"
* For OAuth2 Client ID put:
```
297408095146-fug707qsjv4ikron0hugpevbrjhkmsk7.apps.googleusercontent.com
```

If you are going to create a project from a Google Cloud Platform, verify the following steps:
* Access the admin console and go to Apps -> Additional Google Services 
* Look for the service "Google Cloud Platform" and click in the box next to it 
* In the top right corner click "ON"
* Confirm you want to turn it on in the pop-up box.

In all of the project commands, `<EmailAddress>` can be omitted; you will be prompted for a value. If you want to use
any of the options after `<EmailAddress>`, you must enter `""` as a placeholder. If you enter a value, it must be a
full address, i.e., user@domain.com.

## Create a new project for GAM authorization
Create a new project to create and download two files: `client_secrets.json` for the Client and `oauth2service.json` for the Service Account.
On-screen instructions lead you through the process.
```
gam create project [admin <EmailAddress>] [project <ProjectID>] [parent <String>]
```
* `admin <EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address
* `project <ProjectID>` - A Google API project ID; if omitted, a project ID will be created with the form: gam-project-abc-def-jki
* `parent <String>` - A Resource Manager folder name
```
gam create project [<EmailAddress>] [<ProjectID>]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address
* `<ProjectID>` - A Google API project ID; if omitted, a project ID will be created with the form: gam-project-abc-def-jki

## Use an existing project for GAM authorization
Use an existing project to create and download two files: `client_secrets.json` for the Client and `oauth2service.json` for the Service Account.
On-screen instructions lead you through the process.
```
gam use project [admin <EmailAddress>] [project <ProjectID>]
```
* `admin <EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address
* `project <ProjectID>` - A Google API project ID; if omitted, you will be prompted for the project ID
```
gam use project [<EmailAddress>] [<ProjectID>]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address
* `<ProjectID>` - A Google API project ID; if omitted, you will be prompted for the project ID

## Add additional Service Accounts to a project
You can add additional service accounts to a project and assign it specific access APIs. This command
creates a new `oauth2service.json` file; it will not overwrite an existing file so you must rename the existing
file or define a new section in `gam.cfg` that refrences a different `oauth2service_json` or `config_dir`.
```
gam addsvcacct project [<EmailAddress>] [gam|<ProjectID>|(filter <String>)]
        name <ServiceAccountName> [displayname <String>]
```
By default, the service account will be added to the project project referenced in `oauth2.txt`; use these options to select other projects.
* `gam` - Update projects accessible by the administrator that were created by Gam, i.e, their project ID begins with `gam-project-`
* `<ProjectID>` - A Google API project ID
* `filter <String>` - A filter to select projects accessible by the administrator; see the API documentation

The `name <ServiceAccountName>` option is required, `<ServiceAccountName>` must be unique within the project
and must consist of letters, digits and dashes.

After adding an additional service account, you can select specific access APIs for it.
[Selective GAM Service Account access](#selective-gam-service-account-access)

## Update an existing project for GAM authorization
This command is used when GAM has added new capabilities that require additional APIs to be added to your project.
```
gam update project [<EmailAddress>] [gam|<ProjectID>|(filter <String>)]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address

By default, the project referenced in `oauth2.txt` will be updated; use these options to select other projects.
* `gam` - Update projects accessible by the administrator that were created by Gam, i.e, their project ID begins with `gam-project-`
* `<ProjectID>` - A Google API project ID
* `filter <String>` - A filter to select projects accessible by the administrator; see the API documentation

## Delete an existing project for GAM authorization
```
gam delete project [<EmailAddress>] [gam|<ProjectID>|(filter <String>)]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address

By default, the project referenced in `oauth2.txt` will be deleted; use these options to select other projects.
* `gam` - Delete projects accessible by the administrator that were created by Gam, i.e, their project ID begins with `gam-project-`
* `<ProjectID>` - A Google API project ID
* `filter <String>` - A filter to select projects accessible by the administrator; see the API documentation

## Display projects
Display Google API projects.
```
gam show projects [<EmailAddress>] [all|gam|<ProjectID>|(filter <String>)]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address

By default, projects created by Gam will be displayed; use these options to select other projects.
* `all` - Display all projects accessible by the administrator
* `gam` - Display projects accessible by the administrator that were created by Gam, i.e, their project ID begins with `gam-project-`; this is the default
* `<ProjectID>` - A Google API project ID
* `filter <String>` - A filter to select projects accessible by the administrator; see the API documentation
```
gam print projects [<EmailAddress>] [all|gam|<ProjectID>|(filter <String>)] [todrive <ToDriveAttributes>*] [formatjson] [quotechar <Character>]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address

By default, projects created by Gam will be displayed; use these options to select other projects.
* `all` - Display all projects accessible by the administrator
* `gam` - Display projects accessible by the administrator that were created by Gam, i.e, their project ID begins with `gam-project-`; this is the default
* `<ProjectID>` - A Google API project ID
* `filter <String>` - A filter to select projects accessible by the administrator; see the API documentation

By default, Gam displays the information as columns of fields; the following option causes the ouput to be in JSON format,
* `formatjson` - Display the fields in JSON format.

By default, when writing CSV files, Gam uses a quote character of double quote `"`. The quote character is used to enclose columns that contain
the quote character itself, the column delimiter (comma by default) and new-line characters. Any quote characters within the column are doubled.
When using the `formatjson` option, double quotes are used extensively in the data resulting in hard to read/process output.
The `quotechar <Character>` option allows you to choose an alternate quote character, single quote for instance, that makes for readable/processable output.
`quotechar` defaults to `gam.cfg/csv_output_quote_char`.

## Create GAM Client credentials
```
gam oauth|oauth2 create|request [<EmailAddress>]
```
* `<EmailAddress>` - A G Suite administrator; if omitted, you will be prompted for the address

You select a list of APIs, GAM uses a browser to get final authorization from Google for these APIs and
writes the credentials into the file `oauth2.txt`.
Make sure that the logged in user in the browser matches the specified `<EmailAddress>`.

If the computer on which you are running GAM does not have access to a browser or if you are on a PC and
your default browser is Internet Explorer or Edge, issue this command:
```
gam config no_browser true oauth request [<EmailAddress>]
```
You will be given instructions on how to get the authorization on another computer and apply it locally.
Or, if you're on a PC and have Firefox or Chrome, you can perform the steps locally.

## Update GAM Client credentials
Due to an earlier Google limitation, GAM had to authorize Client access in two steps. That limitation has been eliminated and now GAM can authorize
Client access in one step. This change requires a one-time update of the client access file `oauth2.txt`. If you are running any Advanced GAM version before
`4.85.00`, perform the following command:
```
gam oauth update
```
If you have multiple sections in `gam.cfg` that reference different `oauth2.txt` files, perform an update on each section:
```
gam select aaa oauth update
gam select bbb oauth update
...
```
If the computer on which you are running GAM does not have access to a browser or if you are on a PC and
your default browser is Internet Explorer or Edge, issue this command:
```
gam config no_browser true oauth update
```
You will be given instructions on how to get the authorization on another computer and apply it locally.
Or, if you're on a PC and have Firefox or Chrome, you can perform the steps locally.

## Delete GAM Client credentials
```
gam oauth|oauth2 delete|revoke
```
Revoke the credentials in the file `oauth2.txt` and then delete the file.

## Verify GAM Client credentials
```
<AccessToken> ::= <String>
<IDToken> ::= <String>
gam oauth|oauth2 info|verify [showsecret] [accesstoken <AccessToken> idtoken <IDToken>] [showdetails]
```
The Client Secret is not shown by default, user `showsecret` to have it displayed.

These options are used for debugging: `accesstoken <AccessToken> idtoken <IDToken> showdetails`.

## Export GAM Client credentials

The client credentials are stored in a specially formatted `oauth2.txt` file that is base64 encoded.
GAM can export `oauth2.txt` into a JSON formatted file so its contents can be viewed.
```
gam oauth|oauth2 export [<FileName>]
```
If `<FileName>` is omitted, the JSON data is written to stdout.

## Import GAM Client credentials

GAM can import `oauth2.txt` files generated with the `gam oauth export` command.
```
gam oauth|oauth2 import <FileName>
```
## Full GAM Service Account access

Verify that the Service Account credentials have been authorized. If they have not, you will be given instructions
as to how to perform the authorization.
By default, the following scopes are verified:
```
https://mail.google.com/,
https://sites.google.com/feeds,
https://www.google.com/m8/feeds,
https://www.googleapis.com/auth/apps.alerts,
https://www.googleapis.com/auth/calendar,
https://www.googleapis.com/auth/classroom.announcements,
https://www.googleapis.com/auth/classroom.coursework.students,
https://www.googleapis.com/auth/classroom.rosters,
https://www.googleapis.com/auth/classroom.topics,
https://www.googleapis.com/auth/cloudprint,
https://www.googleapis.com/auth/contacts,
https://www.googleapis.com/auth/drive,
https://www.googleapis.com/auth/drive.activity,
https://www.googleapis.com/auth/gmail.modify,
https://www.googleapis.com/auth/gmail.readonly,
https://www.googleapis.com/auth/gmail.settings.basic,
https://www.googleapis.com/auth/gmail.settings.sharing,
https://www.googleapis.com/auth/spreadsheets,
https://www.googleapis.com/auth/userinfo.email
```
This scope is verified when `user_service_account_access_only = true` in `gam.cfg`.
```
https://www.googleapis.com/auth/apps.groups.migration
```
Verify/enable service account access for the default list of APIs.
```
gam user <EmailAddress> check serviceaccount (scope|scopes <APIScopeURLList>)*
```
* `<EmailAddress>` - A non-G Suite administrator.
* `scopes <APIScopeURLList>` - Verify/enable service account access for a set of specific scopes rather than the
default list.

## Selective GAM Service Account access

Verify/enable service account access for a selected list of APIs rather than the default list.
```
gam user <EmailAddress> update serviceaccount
```
* `<EmailAddress>` - A non-G Suite administrator.

## Configure Limited Access
You can configure GAM to allow users limited access to your domain via GAM.
You can limit both client and service account access.
You can repeat these steps if you want to configure multiple limited users;
substitute a unique value for `limited` in each of the steps.

On your computer, perform these initial steps:

Make a subdirectory `limited` under the directory specified in `gam.cfg config_dir`

Create a new section at the end of your `gam.cfg` file.
```
[limited]
config_dir = limited
```
Copy `client_secrets.json` to the `limited` subdirectory

Select the `limited` section
```
gam select limited save
```

### Limited Client Access
Perform these steps to allow limited client access:

Configure `todrive` to allow uploading of files to the limited user's Google Drive.
```
gam config todrive_user limited@domain.com save
```
If it is not possible to allow the limited user any service account access (this is not common),
perform the following command so that the user can upload files with `todrive` using client access.
```
gam config todrive_clientaccess true save
```

Authorize the desired client access APIs; this will create `oauth2.txt`.
If it is not possible to allow the limited user any service account access,
login as the limited user; you must have assigned Admin API Privileges to the limited user
in the Admin console under Admin roles,

If the limited user will have service account access, login as a Google admin.

```
gam oauth create
```

### No Client Access
Perform these steps to allow no client access:

Configure `todrive` to allow uploading of files to the limited user's Google Drive.
```
gam config todrive_user limited@domain.com todrive_clientaccess false save
```

Configure for service account access only.
```
gam config user_service_account_access_only true save
```

Make a `oauth2.txt` file in the 'limited` subdirectory with a single line as follows:
```
{"file_version": 2, "credentials": {"gam": ""}}
```
This will prevent the limited user from having any client access.

### Limited Service Account Access
Perform these steps:

Create a a new service account in your project that will be used for the limited user;
this will create `outh2service.json`.
```
gam addsvcacct project name "gam-limited" displayname "GAM Limited"
```

Authorize the  desired APIs; this will update `oauth2service.json` with the list of authorized APIs.
Follow the directions to authorize the APIs; remember, you will login to the Admin console as a current
Google administrator.
```
gam user limited@domain.com update serviceaccount
```
If you disable a scope that was previously enabled, all of the remaining APIs will pass.
However, you should still go to the Admin console and update the client so that only the APIs
you've enabled are authorized.

### todrive Service Account Access
If the limited user is going to use `todrive`, authorize these APIs:
```
Drive API - todrive
Gmail API - Send Messages - including todrive
Sheets API - todrive
```
These APIs are only used to process `todrive`, they do not grant access to other user's files/sheets.
If the limited user is allowed access to other user's files/sheets, authorize these APIs:
```
Drive API (supports readonly)
Sheets API (supports readonly)
```
### No Service Account Access possible
If it is not possible to allow the limited user any service account access (this is not common),
perform these steps:

Make a `oauth2service.json` file in the 'limited` subdirectory with a single line as follows:
```
{}
```

### Test Client and Service Account access on your computer

Issue various Gam commands to verify that the limited user has only the desired access.
Repeat previous steps as required. Once testing is complete, perform the following step
to prevent the limited user from creating/updating `oauth2.txt`.

Edit the `client_secrets.json` file in the 'limited` subdirectory to have a single line as follows:
```
{}
```

### Install GAM on the limited user's computer
Install GAM on the limited user's computer; it can be a different OS than your computer;
if asked by the installer, indicate:
* that you do not want to set up a project
* that you are performing an update

Make the necessary directories.
* Make the GAM configuration directory; this can be different than on your computer.
* Set the GAMCFGDIR environment variable to point to the GAM configuration directory.
* Make a subdirectory `gamcache` under the GAM configuration directory.
* Make a subdirectory `limited` under the GAM configuration directory.

Copy `gam.cfg` from your computer to the GAM configuration directory on the limited user's computer.
Edit `gam.cfg` 
* Remove any sections other than `[DEFAULT]` and `[limited]`
* If the GAM configuration directory on the limited users computer is different than that on yours, update these values in the [DEFAULT] section:
    * cache_dir
    * config_dir
* You may also want to update the GAM downloads directory:
    * drive_dir

Copy `client_secrets.json`, `oauth2.txt` and `oauth2service.json` from the `limited` subdirectory on your computer to the 'limited` subdirectory on the limited user's computer.

### Test Client and Service Account access on the con-administrator computer

Issue various Gam commands to verify that the limited user has only the desired access.
If you need to make changes, make them on your computer and then re-copy `client_secrets.json`, `oauth2.txt` and `oauth2service.json` to the limited user's computer.

### Unselect `limited` section on your computer.
Once you have finished setting up authorizations for the limited user, you need to reset your `gam.cfg` to point to your default section or another section.
```
gam select default save
gam select <Section> save
```
