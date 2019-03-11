# Installation - Upgrading from a GAM version other than a prior version of GAMADV-X or GAMADVX-XTD or GAMADX-XTD3
Use these steps if you have used any version of GAM in your domain. They will update your GAM project
and all necessary authentications.

- [Downloads](Downloads)
- [GAM Configuration]
- [Linux and Mac OS](#linux-and-mac-os)
- [Windows](#windows)

## Linux and Mac OS

This example assumes that GAMADV-XTD3 has been installed in /usr/local/gamadv-xtd3.
Set environment variable OLDGAMPATH to point to the existing Gam directory; /usr/local/gam will be used in this example.
```
admin@server:/usr/local/gamadv-xtd3$ export OLDGAMPATH=/usr/local/gam
```
Verify that OLDGAMPATH points to the correct location.
```
admin@server:/usr/local/gamadv-xtd3$ ls -l $OLDGAMPATH/*.json
-rw-r-----@ 1 admin  staff   553 Feb 26 10:39 /usr/local/gam/client_secrets.json
-rw-r-----@ 1 admin  staff  2377 Feb 26 10:39 /usr/local/gam/oauth2service.json
admin@server:/usr/local/gamadv-xtd3$ 
```
### Initialize GAMADV-XTD3; this should be the first GAMADV-XTD3 command executed.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam config verify
Created: /Users/admin/.gam
Created: /Users/admin/.gam/gamcache
Copied: /usr/local/gam/oauth2service.json, To: /Users/admin/.gam/oauth2service.json
Copied: /usr/local/gam/oauth2.txt, To: /Users/admin/.gam/oauth2.txt
Copied: /usr/local/gam/client_secrets.json, To: /Users/admin/.gam/client_secrets.json
Config File: /Users/admin/.gam/gam.cfg, Initialized
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = /Users/admin/.gam/gamcache
  cache_discovery_only = true
  charset = utf-8
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; /Users/admin/.gam/client_secrets.json
  config_dir = /Users/admin/.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = my_customer
  debug_level = 0
  device_max_results = 500
  domain = ''
  drive_dir = /Users/admin/Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; /Users/admin/.gam/oauth2.txt
  oauth2service_json = oauth2service.json ; /Users/admin/.gam/oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500
admin@server:/usr/local/gamadv-xtd3$ 
```
### Verify initialization, this was a successful installation.
```
admin@server:/usr/local/gamadv-xtd3$ ls -l ~/.gam
total 48
-rw-r-----+ 1 admin  staff   553 Mar  3 09:23 client_secrets.json
-rw-r-----+ 1 admin  staff  1069 Mar  3 09:23 gam.cfg
drwxr-x---+ 2 admin  staff    68 Mar  3 09:23 gamcache
-rw-r-----+ 1 admin  staff    10 Mar  3 09:23 lastupdatecheck.txt
-rw-r-----+ 1 admin  staff  5104 Mar  3 09:23 oauth2.txt
-rw-rw-rw-+ 1 admin  staff     0 Mar  3 09:23 oauth2.txt.lock
-rw-r-----+ 1 admin  staff  2377 Mar  3 09:23 oauth2service.json
admin@server:/usr/local/gamadv-xtd3$ 
```
If the verification looks like this, then you'll have to copy client_secrets.json and oauth2service.json manually.
```
admin@server:/usr/local/gamadv-xtd3$ ls -l ~/.gam
total 40
-rw-r-----+  1 admin  admin  1427 Nov  1 11:38 gam.cfg
drwxr-x---+ 16 admin  admin   544 Nov  2 07:25 gamcache
-rw-r--r--+  1 admin  admin    10 Nov  2 15:31 lastupdatecheck.txt
-rw-rw-rw-+  1 admin  admin     0 Sep 19 17:28 oauth2.txt.lock

admin@server:/usr/local/gamadv-xtd3$ cp -p $OLDGAMPATH/client_secrets.json ~/.gam/
admin@server:/usr/local/gamadv-xtd3$ cp -p $OLDGAMPATH/oauth2service.json ~/.gam/
admin@server:/usr/local/gamadv-xtd3$ ls -l ~/.gam
total 40
-rw-r-----+ 1 admin  staff   553 Mar  3 09:23 client_secrets.json
-rw-r-----+ 1 admin  staff  1069 Mar  3 09:23 gam.cfg
drwxr-x---+ 2 admin  staff    68 Mar  3 09:23 gamcache
-rw-r-----+ 1 admin  staff    10 Mar  3 09:23 lastupdatecheck.txt
-rw-r-----+ 1 admin  staff  5104 Mar  3 09:23 oauth2.txt
-rw-rw-rw-+ 1 admin  staff     0 Mar  3 09:23 oauth2.txt.lock
-rw-r-----+ 1 admin  staff  2377 Mar  3 09:23 oauth2service.json
```
### Update your project to include the additional APIs that GAMADV-XTD3 uses.
```
admin@server:/usr/local/gamadv-xtd3$ gam update project

What is your G Suite admin email address? admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=...

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
API: admin.googleapis.com, already enabled...
API: appsactivity.googleapis.com, already enabled...
API: calendar-json.googleapis.com, already enabled...
API: classroom.googleapis.com, already enabled...
API: contacts.googleapis.com, already enabled...
API: drive.googleapis.com, already enabled...
API: gmail.googleapis.com, already enabled...
API: groupssettings.googleapis.com, already enabled...
API: licensing.googleapis.com, already enabled...
API: plus.googleapis.com, already enabled...
API: reseller.googleapis.com, already enabled...
API: siteverification.googleapis.com, already enabled...
API: vault.googleapis.com, already enabled...
Enable 3 APIs
  API: audit.googleapis.com, Enabled (1/3)
  API: groupsmigration.googleapis.com, Enabled (2/3)
  API: sheets.googleapis.com, Enabled (3/3)
```
### Enable GAMADV-XTD3 client access.

Create oauth2.txt; it must be deleted and recreated because it is in a different format than in basic Gam.
```
admin@server:/usr/local/gamadv-xtd3$ rm -f ~/.gam/oauth2.txt
admin@server:/usr/local/gamadv-xtd3$ ./gam version
WARNING: Config File: /Users/admin/.gam/gam.cfg, Section: DEFAULT, Item: oauth2_txt, Value: /Users/admin/.gam/oauth2.txt, Not Found
GAM 4.65.72 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 2.7.15 64-bit final
google-api-python-client 1.7.8
httplib2 0.12.1
auth2client 4.1.3
Darwin-16.7.0-x86_64-i386-64bit x86_64
Path: /usr/local/gamadv-xtd3

admin@server:/usr/local/gamadv-xtd3$ ./gam oauth create

Select the authorized scopes by entering a number.
Append an 'r' to grant read-only access or an 'a' to grant action-only access.

[*]  0)  Calendar API (supports readonly)
[*]  1)  Classroom API - Courses (supports readonly)
[*]  2)  Classroom API - Course Announcements (supports readonly)
[*]  3)  Classroom API - Course Work/Submissions (supports readonly)
[*]  4)  Classroom API - Student Guardians (supports readonly)
[*]  5)  Classroom API - Profile Emails
[*]  6)  Classroom API - Profile Photos
[*]  7)  Classroom API - Rosters (supports readonly)
[*]  8)  Cloudprint API
[*]  9)  Cloud Storage (Vault Export - read only)
[*] 10)  Contacts API - Domain Shared and Users and GAL
[*] 11)  Data Transfer API (supports readonly)
[*] 12)  Directory API - Chrome OS Devices (supports readonly)
[*] 13)  Directory API - Customers (supports readonly)
[*] 14)  Directory API - Domains (supports readonly)
[*] 15)  Directory API - Groups (supports readonly)
[*] 16)  Directory API - Mobile Devices Directory (supports readonly and action)
[*] 17)  Directory API - Notifications
[*] 18)  Directory API - Organizational Units (supports readonly)
[*] 19)  Directory API - Resource Calendars (supports readonly)
[*] 20)  Directory API - Roles (supports readonly)
[*] 21)  Directory API - User Schemas (supports readonly)
[*] 22)  Directory API - User Security
[*] 23)  Directory API - Users (supports readonly)
[*] 24)  Email Audit API
[*] 25)  Email Settings API - Users
[*] 26)  Groups Migration API
[*] 27)  Groups Settings API
[*] 28)  License Manager API
[*] 29)  People API (supports readonly)
[*] 30)  Reports API - Audit Reports
[*] 31)  Reports API - Usage Reports
[ ] 32)  Reseller API
[*] 33)  Site Verification API
[*] 34)  Sites API
[*] 35)  Vault API (supports readonly)

     s)  Select all scopes
     u)  Unselect all scopes
     e)  Exit without changes
     c)  Continue to authorization
Please enter 0-35[a|r] or s|u|e|c: 

What is your G Suite admin email address?admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcalendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.datatransfer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.chromeos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.customer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.domain+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.group+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.mobile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.notifications+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.orgunit+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.resource.calendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.rolemanagement+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.userschema+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user.security+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Femailsettings%2F2.0%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.licensing&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.courses+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.announcements+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.coursework.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.guardianlinks.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.emails+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.photos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.rosters+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloudprint+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdevstorage.read_only+https%3A%2F%2Fwww.google.com%2Fm8%2Ffeeds+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Fcompliance%2Faudit%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.migration+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.settings+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcontacts+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.audit.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.usage.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fsiteverification+https%3A%2F%2Fsites.google.com%2Ffeeds+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fediscovery&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
Client OAuth2 File: /Users/admin/.gam/oauth2.txt, Created
```
### Enable GAMADV-XTD3 service account access.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: FAIL (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: FAIL (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: FAIL (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: FAIL (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: FAIL (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: FAIL (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: FAIL (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: FAIL (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: FAIL (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: FAIL (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: FAIL (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: FAIL (20/20)
ERROR: Some scopes failed! Please go to:

https://admin.google.com/domain.com/AdminHome?#OGX:ManageOauthClients

and grant Service Account Client name: SVCACCTID access to scopes:

https://mail.google.com/,
https://sites.google.com/feeds,
https://www.google.com/m8/feeds,
https://www.googleapis.com/auth/activity,
https://www.googleapis.com/auth/calendar,
https://www.googleapis.com/auth/classroom.announcements,
https://www.googleapis.com/auth/classroom.coursework.students,
https://www.googleapis.com/auth/classroom.rosters,
https://www.googleapis.com/auth/contacts,
https://www.googleapis.com/auth/drive,
https://www.googleapis.com/auth/drive.activity,
https://www.googleapis.com/auth/gmail.modify,
https://www.googleapis.com/auth/gmail.settings.basic,
https://www.googleapis.com/auth/gmail.settings.sharing,
https://www.googleapis.com/auth/plus.me,
https://www.googleapis.com/auth/plus.profile.agerange.read,
https://www.googleapis.com/auth/plus.profile.language.read,
https://www.googleapis.com/auth/spreadsheets,
https://www.googleapis.com/auth/userinfo.email,
https://www.googleapis.com/auth/userinfo.profile
```
The link shown in the error message should take you directly to the authorization screen.
If not, in the Admin console, click `Security`, click `Show more`, click `Advanced settings`, click `Manage API client access`.
Paste SVCACCTID in the `Client Name` box and the complete list of scopes in the `One or More API Scopes` box, click `Authorize`.

### Verify GAMADV-XTD3 service account access.

Wait a moment and then perform the following command; it it still fails, wait a bit longer, it can sometimes take serveral minutes
for the authorization to complete.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: PASS (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: PASS (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: PASS (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: PASS (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: PASS (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: PASS (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: PASS (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: PASS (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: PASS (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: PASS (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: PASS (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: PASS (20/20)
All scopes passed!
Service Account Client name: SVCACCTID is fully authorized.
```
### Update gam.cfg to have your customer_id and domain.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam info domain
Customer ID: C01234567
Primary Domain: domain.com
Customer Creation Time: 2007-06-06T15:47:55.444Z
Primary Domain Verified: True
Default Language: en
...

admin@server:/usr/local/gamadv-xtd3$ ./gam config customer_id C01234567 domain domain.com save verify
Config File: /Users/admin/.gam/gam.cfg, Saved
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = /Users/admin/.gam/gamcache
  cache_discovery_only = true
  charset = mbcs
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; /Users/admin/.gam/client_secrets.json
  config_dir = /Users/admin/.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = C01234567
  debug_level = 0
  device_max_results = 500
  domain = domain.com
  drive_dir = /Users/admin/Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; /Users/admin/.gam/oauth2.txt
  oauth2service_json = oauth2service.json ; /Users/admin/.gam/oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500

admin@server:/usr/local/gamadv-xtd3$ 
```

## Windows

This example assumes that GAMADV-XTD3 has been installed in C:\GAMADV-XTD3.
Set environment variable OLDGAMPATH to point to the existing Gam directory; C:\GAM will be used in this example.
```
C:\GAMADV-XTD3>set OLDGAMPATH=C:\GAM
```
Verify that OLDGAMPATH points to the correct location.
```
C:\GAMADV-XTD3>dir %OLDGAMPATH%\*.json
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of C:\GAM

02/26/2017  10:39 AM               553 client_secrets.json
02/12/2017  09:22 AM            10,133 cloudprint-v2.json
02/12/2017  09:22 AM             3,448 email-settings-v2.json
02/26/2017  10:39 AM             2,377 oauth2service.json
               4 File(s)         16,511 bytes
               0 Dir(s)  434,214,162,432 bytes free
```
### Initialize GAMADV-XTD3; this should be the first GAMADV-XTD3 command executed.
```
C:\GAMADV-XTD3>gam config verify
Created: C:\Users\Administrator\.gam
Created: C:\Users\Administrator\.gam\gamcache
Copied: C:\GAM\oauth2service.json, To: C:\Users\Administrator\.gam\oauth2service.json
Copied: C:\GAM\oauth2.txt, To: C:\Users\administrator\.gam\oauth2.txt
Copied: C:\GAM\client_secrets.json, To: C:\Users\Administrator\.gam\client_secrets.json
Config File: C:\Users\Administrator\.gam\gam.cfg, Initialized
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = C:\Users\Administrator\.gam\gamcache
  cache_discovery_only = true
  charset = mbcs
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; C:\Users\Administrator\.gam\client_secrets.json
  config_dir = C:\Users\Administrator\.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = my_customer
  debug_level = 0
  device_max_results = 500
  domain = ''
  drive_dir = C:\Users\Administrator\Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; C:\Users\Administrator\.gam\oauth2.txt
  oauth2service_json = oauth2service.json ; C:\Users\Administrator\.gam\oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500
```
### Verify initialization, this was a successful installation.
```
C:\GAMADV-XTD3>dir %HOMEPATH%\.gam
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of c:\Users\Administrator\.gam

03/03/2017  10:16 AM    <DIR>          .
03/03/2017  10:16 AM    <DIR>          ..
03/03/2017  10:15 AM               553 client_secrets.json
03/03/2017  10:15 AM             1,125 gam.cfg
03/03/2017  10:15 AM    <DIR>          gamcache
03/03/2017  10:16 AM                10 lastupdatecheck.txt
03/03/2017  10:15 AM            11,704 oauth2.txt
03/03/2017  10:15 AM                 0 oauth2.txt.lock
03/03/2017  10:15 AM             2,377 oauth2service.json
               6 File(s)         15,769 bytes
               3 Dir(s)  110,532,562,944 bytes free
C:\GAMADV-XTD3>
```
If the verification looks like this, then you'll have to copy client_secrets.json and oauth2service.json manually.
```
C:\GAMADV-XTD3>dir %HOMEPATH%\.gam
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of c:\Users\Administrator\.gam

03/03/2017  10:19 AM    <DIR>          .
03/03/2017  10:19 AM    <DIR>          ..
03/03/2017  10:15 AM             1,125 gam.cfg
03/03/2017  10:15 AM    <DIR>          gamcache
03/03/2017  10:16 AM                10 lastupdatecheck.txt
03/03/2017  10:15 AM                 0 oauth2.txt.lock
               3 File(s)          1,135 bytes
               3 Dir(s)  110,532,562,944 bytes free

C:\GAMADV-XTD3>copy %OLDGAMPATH%\client_secrets.json %HOMEPATH%\.gam\
        1 file(s) copied.

C:\GAMADV-XTD3>copy %OLDGAMPATH%\oauth2service.json %HOMEPATH%\.gam\
        1 file(s) copied.

C:\GAMADV-XTD3>dir %HOMEPATH%\.gam
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of c:\Users\Administrator\.gam

03/03/2017  10:20 AM    <DIR>          .
03/03/2017  10:20 AM    <DIR>          ..
02/26/2017  10:39 AM               553 client_secrets.json
03/03/2017  10:15 AM             1,125 gam.cfg
03/03/2017  10:15 AM    <DIR>          gamcache
03/03/2017  10:16 AM                10 lastupdatecheck.txt
03/03/2017  10:15 AM                 0 oauth2.txt.lock
02/26/2017  10:39 AM             2,377 oauth2service.json
               5 File(s)          4,065 bytes
               3 Dir(s)  110,532,538,368 bytes free
```
### Update your project to include the additional APIs that GAMADV-XTD3 uses.
```
C:\GAMADV-XTD3>gam update project

What is your G Suite admin email address? admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=...

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
API: admin.googleapis.com, already enabled...
API: appsactivity.googleapis.com, already enabled...
API: calendar-json.googleapis.com, already enabled...
API: classroom.googleapis.com, already enabled...
API: contacts.googleapis.com, already enabled...
API: drive.googleapis.com, already enabled...
API: gmail.googleapis.com, already enabled...
API: groupssettings.googleapis.com, already enabled...
API: licensing.googleapis.com, already enabled...
API: plus.googleapis.com, already enabled...
API: reseller.googleapis.com, already enabled...
API: siteverification.googleapis.com, already enabled...
API: vault.googleapis.com, already enabled...
Enable 3 APIs
  API: audit.googleapis.com, Enabled (1/3)
  API: groupsmigration.googleapis.com, Enabled (2/3)
  API: sheets.googleapis.com, Enabled (3/3)
```
### Enable GAMADV-XTD3 client access.

Create oauth2.txt; it must be deleted and recreated because it is in a different format than in basic Gam.
```
C:\GAMADV-XTD3>del %HOMEPATH%\.gam\oauth2.txt
C:\GAMADV-XTD3>gam version
WARNING: Config File: C:\Users\Administrator\.gam\gam.cfg, Section: DEFAULT, Item: oauth2_txt, Value: C:\Users\Administrator\.gam\oauth2.txt, Not Found
GAM 4.65.72 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 2.7.15 64-bit final
google-api-python-client 1.7.8
httplib2 0.12.1
auth2client 4.1.3
Windows-10-10.0.17134 AMD64
Path: C:\GAMADV-XTD3

C:\GAMADV-XTD3>gam oauth create

Select the authorized scopes by entering a number.
Append an 'r' to grant read-only access or an 'a' to grant action-only access.

[*]  0)  Calendar API (supports readonly)
[*]  1)  Classroom API - Courses (supports readonly)
[*]  2)  Classroom API - Course Announcements (supports readonly)
[*]  3)  Classroom API - Course Work/Submissions (supports readonly)
[*]  4)  Classroom API - Student Guardians (supports readonly)
[*]  5)  Classroom API - Profile Emails
[*]  6)  Classroom API - Profile Photos
[*]  7)  Classroom API - Rosters (supports readonly)
[*]  8)  Cloudprint API
[*]  9)  Cloud Storage (Vault Export - read only)
[*] 10)  Contacts API - Domain Shared and Users and GAL
[*] 11)  Data Transfer API (supports readonly)
[*] 12)  Directory API - Chrome OS Devices (supports readonly)
[*] 13)  Directory API - Customers (supports readonly)
[*] 14)  Directory API - Domains (supports readonly)
[*] 15)  Directory API - Groups (supports readonly)
[*] 16)  Directory API - Mobile Devices Directory (supports readonly and action)
[*] 17)  Directory API - Notifications
[*] 18)  Directory API - Organizational Units (supports readonly)
[*] 19)  Directory API - Resource Calendars (supports readonly)
[*] 20)  Directory API - Roles (supports readonly)
[*] 21)  Directory API - User Schemas (supports readonly)
[*] 22)  Directory API - User Security
[*] 23)  Directory API - Users (supports readonly)
[*] 24)  Email Audit API
[*] 25)  Email Settings API - Users
[*] 26)  Groups Migration API
[*] 27)  Groups Settings API
[*] 28)  License Manager API
[*] 29)  People API (supports readonly)
[*] 30)  Reports API - Audit Reports
[*] 31)  Reports API - Usage Reports
[ ] 32)  Reseller API
[*] 33)  Site Verification API
[*] 34)  Sites API
[*] 35)  Vault API (supports readonly)

     s)  Select all scopes
     u)  Unselect all scopes
     e)  Exit without changes
     c)  Continue to authorization
Please enter 0-35[a|r] or s|u|e|c: 

What is your G Suite admin email address?admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcalendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.datatransfer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.chromeos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.customer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.domain+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.group+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.mobile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.notifications+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.orgunit+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.resource.calendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.rolemanagement+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.userschema+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user.security+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Femailsettings%2F2.0%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.licensing&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.courses+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.announcements+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.coursework.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.guardianlinks.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.emails+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.photos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.rosters+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloudprint+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdevstorage.read_only+https%3A%2F%2Fwww.google.com%2Fm8%2Ffeeds+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Fcompliance%2Faudit%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.migration+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.settings+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcontacts+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.audit.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.usage.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fsiteverification+https%3A%2F%2Fsites.google.com%2Ffeeds+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fediscovery&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
Client OAuth2 File: C:\Users\Administrator\.gam\oauth2.txt, Created
```
### Enable GAMADV-XTD3 service account access.
```
C:\GAMADV-XTD3>gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: FAIL (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: FAIL (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: FAIL (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: FAIL (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: FAIL (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: FAIL (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: FAIL (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: FAIL (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: FAIL (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: FAIL (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: FAIL (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: FAIL (20/20)
ERROR: Some scopes failed! Please go to:

https://admin.google.com/domain.com/AdminHome?#OGX:ManageOauthClients

and grant Service Account Client name: SVCACCTID access to scopes:

https://mail.google.com/,
https://sites.google.com/feeds,
https://www.google.com/m8/feeds,
https://www.googleapis.com/auth/activity,
https://www.googleapis.com/auth/calendar,
https://www.googleapis.com/auth/classroom.announcements,
https://www.googleapis.com/auth/classroom.coursework.students,
https://www.googleapis.com/auth/classroom.rosters,
https://www.googleapis.com/auth/contacts,
https://www.googleapis.com/auth/drive,
https://www.googleapis.com/auth/drive.activity,
https://www.googleapis.com/auth/gmail.modify,
https://www.googleapis.com/auth/gmail.settings.basic,
https://www.googleapis.com/auth/gmail.settings.sharing,
https://www.googleapis.com/auth/plus.me,
https://www.googleapis.com/auth/plus.profile.agerange.read,
https://www.googleapis.com/auth/plus.profile.language.read,
https://www.googleapis.com/auth/spreadsheets,
https://www.googleapis.com/auth/userinfo.email,
https://www.googleapis.com/auth/userinfo.profile
```
The link shown in the error message should take you directly to the authorization screen.
If not, in the Admin console, click `Security`, click `Show more`, click `Advanced settings`, click `Manage API client access`.
Paste SVCACCTID in the `Client Name` box and the complete list of scopes in the `One or More API Scopes` box, click `Authorize`.

### Verify GAMADV-XTD3 service account access.

Wait a moment and then perform the following command; it it still fails, wait a bit longer, it can sometimes take serveral minutes
for the authorization to complete.
```
C:\GAMADV-XTD3>gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: PASS (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: PASS (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: PASS (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: PASS (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: PASS (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: PASS (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: PASS (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: PASS (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: PASS (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: PASS (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: PASS (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: PASS (20/20)
All scopes passed!
Service Account Client name: SVCACCTID is fully authorized.
```
### Update gam.cfg to have your customer_id and domain.
```
C:\GAMADV-XTD3>gam info domain
Customer ID: C01234567
Primary Domain: domain.com
Customer Creation Time: 2007-06-06T15:47:55.444Z
Primary Domain Verified: True
Default Language: en
...

C:\GAMADV-XTD3>gam config customer_id C01234567 domain domain.com save verify
Config File: C:\Users\Administrator\.gam\gam.cfg, Saved
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = C:\Users\Administrator\.gam\gamcache
  cache_discovery_only = true
  charset = mbcs
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; C:\Users\Administrator\.gam\client_secrets.json
  config_dir = C:\Users\Administrator\.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = C01234567
  debug_level = 0
  device_max_results = 500
  domain = domain.com
  drive_dir = C:\Users\Administrator\Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; C:\Users\Administrator\.gam\oauth2.txt
  oauth2service_json = oauth2service.json ; C:\Users\Administrator\.gam\oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500

C:\GAMADV-XTD3>
```
# Installation - Upgrading from a GAM version other than a prior version of GAMADV-X or GAMADVX-XTD or GAMADV-XTD3
Use these steps if you have used any version of GAM in your domain. They will update your GAM project
and all necessary authentications.

- [Downloads](Downloads)
- [GAM Configuration](gam.cfg)
- [Linux and Mac OS](#linux-and-mac-os)
- [Windows](#windows)

## Linux and Mac OS

This example assumes that GAMADV-XTD3 has been installed in /usr/local/gamadv-xtd3.
Set environment variable OLDGAMPATH to point to the existing Gam directory; /usr/local/gam will be used in this example.
```
admin@server:/usr/local/gamadv-xtd3$ export OLDGAMPATH=/usr/local/gam
```
Verify that OLDGAMPATH points to the correct location.
```
admin@server:/usr/local/gamadv-xtd3$ ls -l $OLDGAMPATH/*.json
-rw-r-----@ 1 admin  staff   553 Feb 26 10:39 /usr/local/gam/client_secrets.json
-rw-r-----@ 1 admin  staff  2377 Feb 26 10:39 /usr/local/gam/oauth2service.json
admin@server:/usr/local/gamadv-xtd3$ 
```
### Initialize GAMADV-XTD3; this should be the first GAMADV-XTD3 command executed.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam config verify
Created: /Users/admin/.gam
Created: /Users/admin/.gam/gamcache
Copied: /usr/local/gam/oauth2service.json, To: /Users/admin/.gam/oauth2service.json
Copied: /usr/local/gam/oauth2.txt, To: /Users/admin/.gam/oauth2.txt
Copied: /usr/local/gam/client_secrets.json, To: /Users/admin/.gam/client_secrets.json
Config File: /Users/admin/.gam/gam.cfg, Initialized
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = /Users/admin/.gam/gamcache
  cache_discovery_only = true
  charset = utf-8
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; /Users/admin/.gam/client_secrets.json
  config_dir = /Users/admin/.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = my_customer
  debug_level = 0
  device_max_results = 500
  domain = ''
  drive_dir = /Users/admin/Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; /Users/admin/.gam/oauth2.txt
  oauth2service_json = oauth2service.json ; /Users/admin/.gam/oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500
admin@server:/usr/local/gamadv-xtd3$ 
```
### Verify initialization, this was a successful installation.
```
admin@server:/usr/local/gamadv-xtd3$ ls -l ~/.gam
total 48
-rw-r-----+ 1 admin  staff   553 Mar  3 09:23 client_secrets.json
-rw-r-----+ 1 admin  staff  1069 Mar  3 09:23 gam.cfg
drwxr-x---+ 2 admin  staff    68 Mar  3 09:23 gamcache
-rw-r-----+ 1 admin  staff    10 Mar  3 09:23 lastupdatecheck.txt
-rw-r-----+ 1 admin  staff  5104 Mar  3 09:23 oauth2.txt
-rw-rw-rw-+ 1 admin  staff     0 Mar  3 09:23 oauth2.txt.lock
-rw-r-----+ 1 admin  staff  2377 Mar  3 09:23 oauth2service.json
admin@server:/usr/local/gamadv-xtd3$ 
```
If the verification looks like this, then you'll have to copy client_secrets.json and oauth2service.json manually.
```
admin@server:/usr/local/gamadv-xtd3$ ls -l ~/.gam
total 40
-rw-r-----+  1 admin  admin  1427 Nov  1 11:38 gam.cfg
drwxr-x---+ 16 admin  admin   544 Nov  2 07:25 gamcache
-rw-r--r--+  1 admin  admin    10 Nov  2 15:31 lastupdatecheck.txt
-rw-rw-rw-+  1 admin  admin     0 Sep 19 17:28 oauth2.txt.lock

admin@server:/usr/local/gamadv-xtd3$ cp -p $OLDGAMPATH/client_secrets.json ~/.gam/
admin@server:/usr/local/gamadv-xtd3$ cp -p $OLDGAMPATH/oauth2service.json ~/.gam/
admin@server:/usr/local/gamadv-xtd3$ ls -l ~/.gam
total 40
-rw-r-----+ 1 admin  staff   553 Mar  3 09:23 client_secrets.json
-rw-r-----+ 1 admin  staff  1069 Mar  3 09:23 gam.cfg
drwxr-x---+ 2 admin  staff    68 Mar  3 09:23 gamcache
-rw-r-----+ 1 admin  staff    10 Mar  3 09:23 lastupdatecheck.txt
-rw-r-----+ 1 admin  staff  5104 Mar  3 09:23 oauth2.txt
-rw-rw-rw-+ 1 admin  staff     0 Mar  3 09:23 oauth2.txt.lock
-rw-r-----+ 1 admin  staff  2377 Mar  3 09:23 oauth2service.json
```
### Update your project to include the additional APIs that GAMADV-XTD3 uses.
```
admin@server:/usr/local/gamadv-xtd3$ gam update project

What is your G Suite admin email address? admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=...

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
API: admin.googleapis.com, already enabled...
API: appsactivity.googleapis.com, already enabled...
API: calendar-json.googleapis.com, already enabled...
API: classroom.googleapis.com, already enabled...
API: contacts.googleapis.com, already enabled...
API: drive.googleapis.com, already enabled...
API: gmail.googleapis.com, already enabled...
API: groupssettings.googleapis.com, already enabled...
API: licensing.googleapis.com, already enabled...
API: plus.googleapis.com, already enabled...
API: reseller.googleapis.com, already enabled...
API: siteverification.googleapis.com, already enabled...
API: vault.googleapis.com, already enabled...
Enable 3 APIs
  API: audit.googleapis.com, Enabled (1/3)
  API: groupsmigration.googleapis.com, Enabled (2/3)
  API: sheets.googleapis.com, Enabled (3/3)
```
### Enable GAMADV-XTD3 client access.

Create oauth2.txt; it must be deleted and recreated because it is in a different format than in basic Gam.
```
admin@server:/usr/local/gamadv-xtd3$ rm -f ~/.gam/oauth2.txt
admin@server:/usr/local/gamadv-xtd3$ ./gam version
WARNING: Config File: /Users/admin/.gam/gam.cfg, Section: DEFAULT, Item: oauth2_txt, Value: /Users/admin/.gam/oauth2.txt, Not Found
GAM 4.65.72 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 2.7.15 64-bit final
google-api-python-client 1.7.8
httplib2 0.12.1
auth2client 4.1.3
Darwin-16.7.0-x86_64-i386-64bit x86_64
Path: /usr/local/gamadv-xtd3

admin@server:/usr/local/gamadv-xtd3$ ./gam oauth create

Select the authorized scopes by entering a number.
Append an 'r' to grant read-only access or an 'a' to grant action-only access.

[*]  0)  Calendar API (supports readonly)
[*]  1)  Classroom API - Courses (supports readonly)
[*]  2)  Classroom API - Course Announcements (supports readonly)
[*]  3)  Classroom API - Course Work/Submissions (supports readonly)
[*]  4)  Classroom API - Student Guardians (supports readonly)
[*]  5)  Classroom API - Profile Emails
[*]  6)  Classroom API - Profile Photos
[*]  7)  Classroom API - Rosters (supports readonly)
[*]  8)  Cloudprint API
[*]  9)  Cloud Storage (Vault Export - read only)
[*] 10)  Contacts API - Domain Shared and Users and GAL
[*] 11)  Data Transfer API (supports readonly)
[*] 12)  Directory API - Chrome OS Devices (supports readonly)
[*] 13)  Directory API - Customers (supports readonly)
[*] 14)  Directory API - Domains (supports readonly)
[*] 15)  Directory API - Groups (supports readonly)
[*] 16)  Directory API - Mobile Devices Directory (supports readonly and action)
[*] 17)  Directory API - Notifications
[*] 18)  Directory API - Organizational Units (supports readonly)
[*] 19)  Directory API - Resource Calendars (supports readonly)
[*] 20)  Directory API - Roles (supports readonly)
[*] 21)  Directory API - User Schemas (supports readonly)
[*] 22)  Directory API - User Security
[*] 23)  Directory API - Users (supports readonly)
[*] 24)  Email Audit API
[*] 25)  Email Settings API - Users
[*] 26)  Groups Migration API
[*] 27)  Groups Settings API
[*] 28)  License Manager API
[*] 29)  People API (supports readonly)
[*] 30)  Reports API - Audit Reports
[*] 31)  Reports API - Usage Reports
[ ] 32)  Reseller API
[*] 33)  Site Verification API
[*] 34)  Sites API
[*] 35)  Vault API (supports readonly)

     s)  Select all scopes
     u)  Unselect all scopes
     e)  Exit without changes
     c)  Continue to authorization
Please enter 0-35[a|r] or s|u|e|c: 

What is your G Suite admin email address?admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcalendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.datatransfer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.chromeos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.customer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.domain+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.group+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.mobile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.notifications+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.orgunit+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.resource.calendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.rolemanagement+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.userschema+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user.security+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Femailsettings%2F2.0%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.licensing&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.courses+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.announcements+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.coursework.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.guardianlinks.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.emails+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.photos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.rosters+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloudprint+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdevstorage.read_only+https%3A%2F%2Fwww.google.com%2Fm8%2Ffeeds+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Fcompliance%2Faudit%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.migration+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.settings+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcontacts+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.audit.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.usage.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fsiteverification+https%3A%2F%2Fsites.google.com%2Ffeeds+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fediscovery&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
Client OAuth2 File: /Users/admin/.gam/oauth2.txt, Created
```
### Enable GAMADV-XTD3 service account access.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: FAIL (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: FAIL (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: FAIL (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: FAIL (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: FAIL (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: FAIL (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: FAIL (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: FAIL (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: FAIL (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: FAIL (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: FAIL (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: FAIL (20/20)
ERROR: Some scopes failed! Please go to:

https://admin.google.com/domain.com/AdminHome?#OGX:ManageOauthClients

and grant Service Account Client name: SVCACCTID access to scopes:

https://mail.google.com/,
https://sites.google.com/feeds,
https://www.google.com/m8/feeds,
https://www.googleapis.com/auth/activity,
https://www.googleapis.com/auth/calendar,
https://www.googleapis.com/auth/classroom.announcements,
https://www.googleapis.com/auth/classroom.coursework.students,
https://www.googleapis.com/auth/classroom.rosters,
https://www.googleapis.com/auth/contacts,
https://www.googleapis.com/auth/drive,
https://www.googleapis.com/auth/drive.activity,
https://www.googleapis.com/auth/gmail.modify,
https://www.googleapis.com/auth/gmail.settings.basic,
https://www.googleapis.com/auth/gmail.settings.sharing,
https://www.googleapis.com/auth/plus.me,
https://www.googleapis.com/auth/plus.profile.agerange.read,
https://www.googleapis.com/auth/plus.profile.language.read,
https://www.googleapis.com/auth/spreadsheets,
https://www.googleapis.com/auth/userinfo.email,
https://www.googleapis.com/auth/userinfo.profile
```
The link shown in the error message should take you directly to the authorization screen.
If not, in the Admin console, click `Security`, click `Show more`, click `Advanced settings`, click `Manage API client access`.
Paste SVCACCTID in the `Client Name` box and the complete list of scopes in the `One or More API Scopes` box, click `Authorize`.

### Verify GAMADV-XTD3 service account access.

Wait a moment and then perform the following command; it it still fails, wait a bit longer, it can sometimes take serveral minutes
for the authorization to complete.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: PASS (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: PASS (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: PASS (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: PASS (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: PASS (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: PASS (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: PASS (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: PASS (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: PASS (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: PASS (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: PASS (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: PASS (20/20)
All scopes passed!
Service Account Client name: SVCACCTID is fully authorized.
```
### Update gam.cfg to have your customer_id and domain.
```
admin@server:/usr/local/gamadv-xtd3$ ./gam info domain
Customer ID: C01234567
Primary Domain: domain.com
Customer Creation Time: 2007-06-06T15:47:55.444Z
Primary Domain Verified: True
Default Language: en
...

admin@server:/usr/local/gamadv-xtd3$ ./gam config customer_id C01234567 domain domain.com save verify
Config File: /Users/admin/.gam/gam.cfg, Saved
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = /Users/admin/.gam/gamcache
  cache_discovery_only = true
  charset = mbcs
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; /Users/admin/.gam/client_secrets.json
  config_dir = /Users/admin/.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = C01234567
  debug_level = 0
  device_max_results = 500
  domain = domain.com
  drive_dir = /Users/admin/Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; /Users/admin/.gam/oauth2.txt
  oauth2service_json = oauth2service.json ; /Users/admin/.gam/oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500

admin@server:/usr/local/gamadv-xtd3$ 
```

## Windows

This example assumes that GAMADV-XTD3 has been installed in C:\GAMADV-XTD3.
Set environment variable OLDGAMPATH to point to the existing Gam directory; C:\GAM will be used in this example.
```
C:\GAMADV-XTD3>set OLDGAMPATH=C:\GAM
```
Verify that OLDGAMPATH points to the correct location.
```
C:\GAMADV-XTD3>dir %OLDGAMPATH%\*.json
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of C:\GAM

02/26/2017  10:39 AM               553 client_secrets.json
02/12/2017  09:22 AM            10,133 cloudprint-v2.json
02/12/2017  09:22 AM             3,448 email-settings-v2.json
02/26/2017  10:39 AM             2,377 oauth2service.json
               4 File(s)         16,511 bytes
               0 Dir(s)  434,214,162,432 bytes free
```
### Initialize GAMADV-XTD3; this should be the first GAMADV-XTD3 command executed.
```
C:\GAMADV-XTD3>gam config verify
Created: C:\Users\Administrator\.gam
Created: C:\Users\Administrator\.gam\gamcache
Copied: C:\GAM\oauth2service.json, To: C:\Users\Administrator\.gam\oauth2service.json
Copied: C:\GAM\oauth2.txt, To: C:\Users\administrator\.gam\oauth2.txt
Copied: C:\GAM\client_secrets.json, To: C:\Users\Administrator\.gam\client_secrets.json
Config File: C:\Users\Administrator\.gam\gam.cfg, Initialized
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = C:\Users\Administrator\.gam\gamcache
  cache_discovery_only = true
  charset = mbcs
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; C:\Users\Administrator\.gam\client_secrets.json
  config_dir = C:\Users\Administrator\.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = my_customer
  debug_level = 0
  device_max_results = 500
  domain = ''
  drive_dir = C:\Users\Administrator\Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; C:\Users\Administrator\.gam\oauth2.txt
  oauth2service_json = oauth2service.json ; C:\Users\Administrator\.gam\oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500
```
### Verify initialization, this was a successful installation.
```
C:\GAMADV-XTD3>dir %HOMEPATH%\.gam
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of c:\Users\Administrator\.gam

03/03/2017  10:16 AM    <DIR>          .
03/03/2017  10:16 AM    <DIR>          ..
03/03/2017  10:15 AM               553 client_secrets.json
03/03/2017  10:15 AM             1,125 gam.cfg
03/03/2017  10:15 AM    <DIR>          gamcache
03/03/2017  10:16 AM                10 lastupdatecheck.txt
03/03/2017  10:15 AM            11,704 oauth2.txt
03/03/2017  10:15 AM                 0 oauth2.txt.lock
03/03/2017  10:15 AM             2,377 oauth2service.json
               6 File(s)         15,769 bytes
               3 Dir(s)  110,532,562,944 bytes free
C:\GAMADV-XTD3>
```
If the verification looks like this, then you'll have to copy client_secrets.json and oauth2service.json manually.
```
C:\GAMADV-XTD3>dir %HOMEPATH%\.gam
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of c:\Users\Administrator\.gam

03/03/2017  10:19 AM    <DIR>          .
03/03/2017  10:19 AM    <DIR>          ..
03/03/2017  10:15 AM             1,125 gam.cfg
03/03/2017  10:15 AM    <DIR>          gamcache
03/03/2017  10:16 AM                10 lastupdatecheck.txt
03/03/2017  10:15 AM                 0 oauth2.txt.lock
               3 File(s)          1,135 bytes
               3 Dir(s)  110,532,562,944 bytes free

C:\GAMADV-XTD3>copy %OLDGAMPATH%\client_secrets.json %HOMEPATH%\.gam\
        1 file(s) copied.

C:\GAMADV-XTD3>copy %OLDGAMPATH%\oauth2service.json %HOMEPATH%\.gam\
        1 file(s) copied.

C:\GAMADV-XTD3>dir %HOMEPATH%\.gam
 Volume in drive C has no label.
 Volume Serial Number is 663F-DA8B

 Directory of c:\Users\Administrator\.gam

03/03/2017  10:20 AM    <DIR>          .
03/03/2017  10:20 AM    <DIR>          ..
02/26/2017  10:39 AM               553 client_secrets.json
03/03/2017  10:15 AM             1,125 gam.cfg
03/03/2017  10:15 AM    <DIR>          gamcache
03/03/2017  10:16 AM                10 lastupdatecheck.txt
03/03/2017  10:15 AM                 0 oauth2.txt.lock
02/26/2017  10:39 AM             2,377 oauth2service.json
               5 File(s)          4,065 bytes
               3 Dir(s)  110,532,538,368 bytes free
```
### Update your project to include the additional APIs that GAMADV-XTD3 uses.
```
C:\GAMADV-XTD3>gam update project

What is your G Suite admin email address? admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=...

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
API: admin.googleapis.com, already enabled...
API: appsactivity.googleapis.com, already enabled...
API: calendar-json.googleapis.com, already enabled...
API: classroom.googleapis.com, already enabled...
API: contacts.googleapis.com, already enabled...
API: drive.googleapis.com, already enabled...
API: gmail.googleapis.com, already enabled...
API: groupssettings.googleapis.com, already enabled...
API: licensing.googleapis.com, already enabled...
API: plus.googleapis.com, already enabled...
API: reseller.googleapis.com, already enabled...
API: siteverification.googleapis.com, already enabled...
API: vault.googleapis.com, already enabled...
Enable 3 APIs
  API: audit.googleapis.com, Enabled (1/3)
  API: groupsmigration.googleapis.com, Enabled (2/3)
  API: sheets.googleapis.com, Enabled (3/3)
```
### Enable GAMADV-XTD3 client access.

Create oauth2.txt; it must be deleted and recreated because it is in a different format than in basic Gam.
```
C:\GAMADV-XTD3>del %HOMEPATH%\.gam\oauth2.txt
C:\GAMADV-XTD3>gam version
WARNING: Config File: C:\Users\Administrator\.gam\gam.cfg, Section: DEFAULT, Item: oauth2_txt, Value: C:\Users\Administrator\.gam\oauth2.txt, Not Found
GAM 4.65.72 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 2.7.15 64-bit final
google-api-python-client 1.7.8
httplib2 0.12.1
auth2client 4.1.3
Windows-10-10.0.17134 AMD64
Path: C:\GAMADV-XTD3

C:\GAMADV-XTD3>gam oauth create

Select the authorized scopes by entering a number.
Append an 'r' to grant read-only access or an 'a' to grant action-only access.

[*]  0)  Calendar API (supports readonly)
[*]  1)  Classroom API - Courses (supports readonly)
[*]  2)  Classroom API - Course Announcements (supports readonly)
[*]  3)  Classroom API - Course Work/Submissions (supports readonly)
[*]  4)  Classroom API - Student Guardians (supports readonly)
[*]  5)  Classroom API - Profile Emails
[*]  6)  Classroom API - Profile Photos
[*]  7)  Classroom API - Rosters (supports readonly)
[*]  8)  Cloudprint API
[*]  9)  Cloud Storage (Vault Export - read only)
[*] 10)  Contacts API - Domain Shared and Users and GAL
[*] 11)  Data Transfer API (supports readonly)
[*] 12)  Directory API - Chrome OS Devices (supports readonly)
[*] 13)  Directory API - Customers (supports readonly)
[*] 14)  Directory API - Domains (supports readonly)
[*] 15)  Directory API - Groups (supports readonly)
[*] 16)  Directory API - Mobile Devices Directory (supports readonly and action)
[*] 17)  Directory API - Notifications
[*] 18)  Directory API - Organizational Units (supports readonly)
[*] 19)  Directory API - Resource Calendars (supports readonly)
[*] 20)  Directory API - Roles (supports readonly)
[*] 21)  Directory API - User Schemas (supports readonly)
[*] 22)  Directory API - User Security
[*] 23)  Directory API - Users (supports readonly)
[*] 24)  Email Audit API
[*] 25)  Email Settings API - Users
[*] 26)  Groups Migration API
[*] 27)  Groups Settings API
[*] 28)  License Manager API
[*] 29)  People API (supports readonly)
[*] 30)  Reports API - Audit Reports
[*] 31)  Reports API - Usage Reports
[ ] 32)  Reseller API
[*] 33)  Site Verification API
[*] 34)  Sites API
[*] 35)  Vault API (supports readonly)

     s)  Select all scopes
     u)  Unselect all scopes
     e)  Exit without changes
     c)  Continue to authorization
Please enter 0-35[a|r] or s|u|e|c: 

What is your G Suite admin email address?admin@domain.com

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcalendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.datatransfer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.chromeos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.customer+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.domain+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.group+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.device.mobile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.notifications+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.orgunit+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.resource.calendar+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.rolemanagement+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.userschema+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user.security+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.directory.user+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Femailsettings%2F2.0%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.licensing&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.

Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/v2/auth?redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=CLIENTID&scope=email+profile+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.courses+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.announcements+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.coursework.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.guardianlinks.students+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.emails+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.profile.photos+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fclassroom.rosters+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloudprint+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdevstorage.read_only+https%3A%2F%2Fwww.google.com%2Fm8%2Ffeeds+https%3A%2F%2Fapps-apis.google.com%2Fa%2Ffeeds%2Fcompliance%2Faudit%2F+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.migration+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fapps.groups.settings+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcontacts+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.audit.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fadmin.reports.usage.readonly+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fsiteverification+https%3A%2F%2Fsites.google.com%2Ffeeds+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fediscovery&login_hint=admin%40domain.com&access_type=offline

If your browser is on a different machine then press CTRL+C,
set no_browser = true in gam.cfg and re-run this command.

Authentication successful.
Client OAuth2 File: C:\Users\Administrator\.gam\oauth2.txt, Created
```
### Enable GAMADV-XTD3 service account access.
```
C:\GAMADV-XTD3>gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: FAIL (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: FAIL (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: FAIL (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: FAIL (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: FAIL (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: FAIL (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: FAIL (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: FAIL (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: FAIL (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: FAIL (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: FAIL (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: FAIL (20/20)
ERROR: Some scopes failed! Please go to:

https://admin.google.com/domain.com/AdminHome?#OGX:ManageOauthClients

and grant Service Account Client name: SVCACCTID access to scopes:

https://mail.google.com/,
https://sites.google.com/feeds,
https://www.google.com/m8/feeds,
https://www.googleapis.com/auth/activity,
https://www.googleapis.com/auth/calendar,
https://www.googleapis.com/auth/classroom.announcements,
https://www.googleapis.com/auth/classroom.coursework.students,
https://www.googleapis.com/auth/classroom.rosters,
https://www.googleapis.com/auth/contacts,
https://www.googleapis.com/auth/drive,
https://www.googleapis.com/auth/drive.activity,
https://www.googleapis.com/auth/gmail.modify,
https://www.googleapis.com/auth/gmail.settings.basic,
https://www.googleapis.com/auth/gmail.settings.sharing,
https://www.googleapis.com/auth/plus.me,
https://www.googleapis.com/auth/plus.profile.agerange.read,
https://www.googleapis.com/auth/plus.profile.language.read,
https://www.googleapis.com/auth/spreadsheets,
https://www.googleapis.com/auth/userinfo.email,
https://www.googleapis.com/auth/userinfo.profile
```
The link shown in the error message should take you directly to the authorization screen.
If not, in the Admin console, click `Security`, click `Show more`, click `Advanced settings`, click `Manage API client access`.
Paste SVCACCTID in the `Client Name` box and the complete list of scopes in the `One or More API Scopes` box, click `Authorize`.

### Verify GAMADV-XTD3 service account access.

Wait a moment and then perform the following command; it it still fails, wait a bit longer, it can sometimes take serveral minutes
for the authorization to complete.
```
C:\GAMADV-XTD3>gam user testuser1@domain.com check serviceaccount
User: testuser1@domain.com, Check 20 Scopes
  Scope: https://mail.google.com/                                      , Checked: PASS (1/20)
  Scope: https://sites.google.com/feeds                                , Checked: PASS (2/20)
  Scope: https://www.google.com/m8/feeds                               , Checked: PASS (3/20)
  Scope: https://www.googleapis.com/auth/activity                      , Checked: PASS (4/20)
  Scope: https://www.googleapis.com/auth/calendar                      , Checked: PASS (5/20)
  Scope: https://www.googleapis.com/auth/classroom.announcements       , Checked: PASS (6/20)
  Scope: https://www.googleapis.com/auth/classroom.coursework.students , Checked: PASS (7/20)
  Scope: https://www.googleapis.com/auth/classroom.rosters             , Checked: PASS (8/20)
  Scope: https://www.googleapis.com/auth/contacts                      , Checked: PASS (9/20)
  Scope: https://www.googleapis.com/auth/drive                         , Checked: PASS (10/20)
  Scope: https://www.googleapis.com/auth/drive.activity                , Checked: PASS (11/20)
  Scope: https://www.googleapis.com/auth/gmail.modify                  , Checked: PASS (12/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.basic          , Checked: PASS (13/20)
  Scope: https://www.googleapis.com/auth/gmail.settings.sharing        , Checked: PASS (14/20)
  Scope: https://www.googleapis.com/auth/plus.me                       , Checked: PASS (15/20)
  Scope: https://www.googleapis.com/auth/plus.profile.agerange.read    , Checked: PASS (16/20)
  Scope: https://www.googleapis.com/auth/plus.profile.language.read    , Checked: PASS (17/20)
  Scope: https://www.googleapis.com/auth/spreadsheets                  , Checked: PASS (18/20)
  Scope: https://www.googleapis.com/auth/userinfo.email                , Checked: PASS (19/20)
  Scope: https://www.googleapis.com/auth/userinfo.profile              , Checked: PASS (20/20)
All scopes passed!
Service Account Client name: SVCACCTID is fully authorized.
```
### Update gam.cfg to have your customer_id and domain.
```
C:\GAMADV-XTD3>gam info domain
Customer ID: C01234567
Primary Domain: domain.com
Customer Creation Time: 2007-06-06T15:47:55.444Z
Primary Domain Verified: True
Default Language: en
...

C:\GAMADV-XTD3>gam config customer_id C01234567 domain domain.com save verify
Config File: C:\Users\Administrator\.gam\gam.cfg, Saved
Section: DEFAULT
  activity_max_results = 100
  auto_batch_min = 0
  batch_size = 50
  cache_dir = C:\Users\Administrator\.gam\gamcache
  cache_discovery_only = true
  charset = mbcs
  classroom_max_results = 0
  client_secrets_json = client_secrets.json ; C:\Users\Administrator\.gam\client_secrets.json
  config_dir = C:\Users\Administrator\.gam
  contact_max_results = 100
  csv_input_column_delimiter = ,
  csv_output_column_delimiter = ,
  csv_output_convert_cr_nl = false
  csv_output_field_delimiter = ' '
  csv_output_users_audit = false
  customer_id = C01234567
  debug_level = 0
  device_max_results = 500
  domain = domain.com
  drive_dir = C:\Users\Administrator\Downloads
  drive_max_results = 1000
  drive_v3_native_names = false
  email_batch_size = 100
  extra_args = ''
  member_max_results = 200
  message_batch_size = 1000
  message_max_results = 1000
  never_time = Never
  no_browser = false
  no_cache = false
  no_update_check = false
  no_verify_ssl = false
  num_threads = 5
  oauth2_txt = oauth2.txt ; C:\Users\Administrator\.gam\oauth2.txt
  oauth2service_json = oauth2service.json ; C:\Users\Administrator\.gam\oauth2service.json
  section = ''
  show_convert_cr_nl = false
  show_counts_min = 1
  show_gettings = true
  show_multiprocess_info = false
  timezone = utc
  todrive_conversion = true
  todrive_localcopy = false
  todrive_parent = root
  todrive_timestamp = false
  todrive_user = ''
  user_max_results = 500

C:\GAMADV-XTD3>
```
[GAM Configuration]: https://github.com/taers232c/GAMADV-XTD/wiki/gam.cfg
