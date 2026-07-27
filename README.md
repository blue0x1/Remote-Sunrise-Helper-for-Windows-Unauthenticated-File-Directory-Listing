## Remote Sunrise Helper for Windows 2026.14 - Unauthenticated File/Directory Listing
Remote Sunrise Helper for Windows 2026.14 - Unauthenticated File/Directory Listing

```
# Exploit Title: Remote Sunrise Helper for Windows 2026.14 - Unauthenticated File/Directory Listing
# Date: 2026-04-20
# Exploit Author: Chokri Hammedi
# Software: https://rs.ltd/latest.php?os=win
# Vendor: https://rs.ltd/
# Version: 2026.14
# Tested on: Windows 10 / Windows 11
```
# Identification:
```
# nmap -p- -T4 <target> --script ssl-cert
# Look for SSL cert with subject: CN=SecureHTTPServer/O=Evgeny Cherpak/C=US
# for the new versions is: 
# ssl-cert: Subject: commonName=SecureHTTPServer/organizationName=Remote Sunrise LTD/countryName=US
# Issuer: commonName=SecureHTTPServer/organizationName=Remote Sunrise LTD/countryName=US
```
## Syntax:
```
Usage: poc.py <target_ip> [path]
```

<img width="771" height="884" alt="image" src="https://github.com/user-attachments/assets/64af8772-8dc0-4d28-9d56-3d20e0359d04" />
