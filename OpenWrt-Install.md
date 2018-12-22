First, run following command:

```
opkg update && opkg install wget ca-bundle
```

You will need to change to the temporary directory:
```
cd /tmp
```

It is also necessary to change 3 lines of code from port 80 to 82:
```
nano /etc/config/uhttpd
```
Change...
```
list listen_http	0.0.0.0:80
list listen_http	[::]:80
```
to...
```
list listen_http	0.0.0.0:82
list listen_http	[::]:82
```

and also:
```
nano /etc/lighttpd/lighttpd.conf
```
Change this...
```
server.port = 80
```
to this...
```
server.port = 82
```

Finally, run the following command to run the install:

    wget --no-check-certificate https://raw.githubusercontent.com/diyhue/diyHue/master/BridgeEmulator/easy_openwrt.sh && sh easy_openwrt.sh

The installation in OpenWrt needs a change in the configuration file of the graphical interface of luci since it runs in port 80, it must be fitted to port 82 (otherwise it does not work). Therefore to enter the OpenWrt configuration you must access: 192.168.8.1:82/cgi-bin/luci