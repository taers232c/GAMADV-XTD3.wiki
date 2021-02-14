# Version and Help

Print the current version of Gam with details
```
gam version
GAMADV-XTD3 5.31.24 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 3.9.1 64-bit final
google-api-python-client 1.9.3
httplib2 0.18.1
MacOS High Sierra 10.13.6 x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Config File: /Users/admin/GAMConfig/gam.cfg, Section: DEFAULT, customer_id: my_customer, domain.com
```

Print the current version of Gam with details and time offset information
```
gam version timeoffset
GAMADV-XTD3 5.31.24 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 3.9.1 64-bit final
google-api-python-client 1.9.3
httplib2 0.18.1
MacOS High Sierra 10.13.6 x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Config File: /Users/admin/GAMConfig/gam.cfg, Section: DEFAULT, customer_id: my_customer, domain.com
Your system time differs from www.googleapis.com by less than 1 second
```

Print the current version of Gam with details and SSL information
```
gam version extended
GAMADV-XTD3 5.31.24 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 3.9.1 64-bit final
google-api-python-client 1.9.3
httplib2 0.18.1
MacOS High Sierra 10.13.6 x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Config File: /Users/admin/GAMConfig/gam.cfg, Section: DEFAULT, customer_id: my_customer, domain.com
OpenSSL 1.1.1g  21 Apr 2020
www.googleapis.com connects using TLSv1.2 ECDHE-RSA-CHACHA20-POLY1305
Your system time differs from www.googleapis.com by less than 1 second
```

Print the current and latest versions of Gam; start the process to download the latest version if the current version is not the latest.
```
gam version check
GAMADV-XTD3 4.99.28 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 3.8.1. 64-bit final
google-api-python-client 1.7.11
httplib2 0.16.0
oauth2client 4.1.3
MacOS High Sierra 10.13.6 x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Config File: /Users/admin/GAMConfig/gam.cfg, Section: DEFAULT, customer_id: my_customer, domain.com
Version Check:
  Current: 4.99.28
   Latest: 5.31.24

GAMADV-XTD3 5.31.24 release notes:

If you are a first time Gam user:

https://github.com/taers232c/GAMADV-XTD3/wiki/How-to-Install-Advanced-GAM

If you are upgrading from standard Gam:

https://github.com/taers232c/GAMADV-XTD3/wiki/How-to-Upgrade-from-Standard-GAM

For changes in this version

https://github.com/taers232c/GAMADV-XTD3/wiki/GAM-Updates

Hit CTRL+C to visit the GAM website and download the latest release or wait 15 seconds continue with this boring old version. GAM won't bother you with this announcement for 1 week or you can turn off update checks by setting no_update_check = true in gam.cfg
^CGAM is now exiting so that you can overwrite this old version with the latest release

```

Print the current and latest versions of Gam and:
* set the return code to 0 if the current version is the latest version
* set the retrun code to 1 if the current version is not the latest
```
gam version checkrc
GAM 4.99.28 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 3.8.1 64-bit final
google-api-python-client 1.7.11
httplib2 0.16.0
oauth2client 4.1.3
MacOS High Sierra 10.13.6 x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Version Check:
  Current: 4.99.28
   Latest: 5.31.24
echo $?
1
```

Print the current version number without details
```
gam version simple
5.31.24
```
In Linux/MacOS you can do:
```
VER=`gam version simple`
echo $VER
```
Print the current version of Gam and address of this Wiki
```
gam help
GAM 5.31.24 - https://github.com/taers232c/GAMADV-XTD3
Ross Scroggs <ross.scroggs@gmail.com>
Python 3.9.1 64-bit final
google-api-python-client 1.9.3
httplib2 0.18.1
MacOS High Sierra 10.13.6 x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Config File: /Users/admin/GAMConfig/gam.cfg, Section: DEFAULT, customer_id: my_customer, domain.com
Help: Syntax in file /Users/Admin/bin/gamadv-xtd3/GamCommands.txt
Help: Documentation is at https://github.com/taers232c/GAMADV-XTD3/wiki
```
