# Version and Help

Print the current version of Gam with details
```
gam version
GAMADV-XTD3 4.94.00 - https://github.com/taers232c/GAMADV-XTD3
Admin Scroggs <ross.scroggs@gmail.com>
Python 3.7.4 64-bit final
google-api-python-client 1.7.8
httplib2 0.13.0
oauth2client 4.1.3
Darwin-14.5.0-x86_64-i386-64bit x86_64
Path: /Users/Admin/bin/gamadv-xtd3
```

Print the current version of Gam with details and time offset information
```
gam version
GAMADV-XTD3 4.94.00 - https://github.com/taers232c/GAMADV-XTD3
Admin Scroggs <ross.scroggs@gmail.com>
Python 3.7.4 64-bit final
google-api-python-client 1.7.8
httplib2 0.13.0
oauth2client 4.1.3
Darwin-14.5.0-x86_64-i386-64bit x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Your system time differs by less than 1 second from Google
```

Print the current version of Gam with details and SSL information
```
gam version extended
GAMADV-XTD3 4.94.00 - https://github.com/taers232c/GAMADV-XTD3
Admin Scroggs <ross.scroggs@gmail.com>
Python 3.7.4 64-bit final
google-api-python-client 1.7.8
httplib2 0.13.0
oauth2client 4.1.3
Darwin-14.5.0-x86_64-i386-64bit x86_64
Path: /Users/Admin/bin/gamadv-xtd3
OpenSSL 1.1.0j  20 Nov 2018
www.googleapis.com connects using TLSv1.2 ECDHE-RSA-CHACHA20-POLY1305
Your system time differs by less than 1 second from Google
```

Print the current and latest versions of Gam; start the process to download the latest version if the current version is not the latest.
```
gam version check
GAMADV-XTD3 4.93.02 - https://github.com/taers232c/GAMADV-XTD3
Admin Scroggs <ross.scroggs@gmail.com>
Python 3.7.4 64-bit final
google-api-python-client 1.7.8
httplib2 0.13.0
oauth2client 4.1.3
Darwin-14.5.0-x86_64-i386-64bit x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Version Check:
  Current: 4.93.02
   Latest: 4.94.00

GAMADV-XTD3 4.94.00 release notes:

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
GAM 4.94.00 - https://github.com/taers232c/GAMADV-XTD3
Admin Scroggs <ross.scroggs@gmail.com>
Python 3.7.4 64-bit final
google-api-python-client 1.7.8
httplib2 0.13.0
oauth2client 4.1.3
Darwin-14.5.0-x86_64-i386-64bit x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Version Check:
  Current: 4.94.00
   Latest: 4.82.08
echo $?
1
```

Print the current version number without details
```
gam version simple
4.94.00
```
In Linux/MacOS you can do:
VER=`gam version simple`
echo $VER

Print the current version of Gam and address of this Wiki
```
gam help
GAM 4.94.00 - https://github.com/taers232c/GAMADV-XTD3
Admin Scroggs <ross.scroggs@gmail.com>
Python 3.7.4 64-bit final
google-api-python-client 1.7.8
httplib2 0.13.0
oauth2client 4.1.3
Darwin-14.5.0-x86_64-i386-64bit x86_64
Path: /Users/Admin/bin/gamadv-xtd3
Help: Syntax in file /Users/Admin/bin/gamadv-xtd3/GamCommands.txt
Help: Documentation is at https://github.com/taers232c/GAMADV-XTD3/wiki
```

