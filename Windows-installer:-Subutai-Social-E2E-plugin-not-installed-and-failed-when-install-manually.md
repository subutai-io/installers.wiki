If You can not find "Subutai Social E2E" plugin after installation, try to install it manually. Sometimes This error message can appear:
 

You can find some information here:
http://infonion.ru/vladislav/texnika-i-internet/oshibka-download-interrupted-pri-ustanovke-rasshirenij-v-google-chrome

We recommend to check `hosts` file: `<SystemDrive:>\Windows\System32\drivers\etc\hosts`. If You find line containing `google.com` - delete it (make backup copy of `hosts` file first!)  and it will be possible to install E2E plugin (as well as any others plugins).

For example You can find:
`
# Copyright (c) 1993-2009 Microsoft Corp.
#
# This is a sample HOSTS file used by Microsoft TCP/IP for Windows.
#
# This file contains the mappings of IP addresses to host names. Each
# entry should be kept on an individual line. The IP address should
# be placed in the first column followed by the corresponding host name.
# The IP address and the host name should be separated by at least one
# space.
#
# Additionally, comments (such as these) may be inserted on individual
# lines or following the machine name denoted by a '#' symbol.
#
# For example:
#
#      102.54.94.97     rhino.acme.com          # source server
#       38.25.63.10     x.acme.com              # x client host

# localhost name resolution is handled within DNS itself.
#    127.0.0.1       localhost
#    ::1             localhost

127.0.0.1       activate.adobe.com
127.0.0.1       wwis-dubc1-vip60.adobe.com
127.0.0.1       ood.opsource.net
127.0.0.1       CRL.VERISIGN.NET
127.0.0.1       adobeereg.com
127.0.0.1       OCSP.SPO1.VERISIGN.COM
127.0.0.1       activate-sea.adobe.com127.0.0.1 clients2.google.com
`

