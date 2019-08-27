## How to install Nginx with GeoIP module

## Background
I want to filter the incoming requests from internet to my server by countries. So Nginx has a GeoIP modules can do the job. However, the GeoIP module is not build by default.

## Prerequisite

--with-http_geoip_module
--with-stream_geoip_module

## Intrduction

There is my nginx information in my ubuntu server.

```sh
tntadmin@tntauth:/etc/nginx/modules$ nginx -V
nginx version: nginx/1.17.3
built by gcc 7.4.0 (Ubuntu 7.4.0-1ubuntu1~18.04.1)
built with OpenSSL 1.1.1  11 Sep 2018
TLS SNI support enabled
configure arguments: --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --user=nginx --group=nginx --with-compat --with-file-aio --with-threads --with-http_addition_module --with-http_auth_request_module --with-http_dav_module --with-http_flv_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_mp4_module --with-http_random_index_module --with-http_realip_module --with-http_secure_link_module --with-http_slice_module --with-http_ssl_module --with-http_stub_status_module --with-http_sub_module --with-http_v2_module --with-mail --with-mail_ssl_module --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module --with-cc-opt='-g -O2 -fdebug-prefix-map=/data/builder/debuild/nginx-1.17.3/debian/debuild-base/nginx-1.17.3=. -fstack-protector-strong -Wformat -Werror=format-security -Wp,-D_FORTIFY_SOURCE=2 -fPIC' --with-ld-opt='-Wl,-Bsymbolic-functions -Wl,-z,relro -Wl,-z,now -Wl,--as-needed -pie'
```

There is no `--with-http_geoip_module` module.

There are two ways to make it. 
- First of all, the reinstall the nginx with source code and build the nginx with the modules, `--with-http_geoip_module` and `--with-stream_geoip_module`.
- Secondly, download the `nginx-module-geoip` module and load it as a dynamic module.

## Method 2, dynamic module

I am going to try method 2, dynamic module. With this approach, I won't reinstall nginx in my server.

So I am going to search if there is the geoip module on the ubuntu repository.

```sh
tntadmin@tntauth:/etc/nginx/modules$ sudo apt search nginx geoip
Sorting... Done
Full Text Search... Done
libnginx-mod-http-geoip/bionic-updates,bionic-security 1.14.0-0ubuntu1.6 amd64
  GeoIP HTTP module for Nginx

nginx-core/bionic-updates,bionic-security 1.14.0-0ubuntu1.6 amd64
  nginx web/proxy server (standard version)

nginx-extras/bionic-updates,bionic-security 1.14.0-0ubuntu1.6 amd64
  nginx web/proxy server (extended version)

nginx-full/bionic-updates,bionic-security 1.14.0-0ubuntu1.6 amd64
  nginx web/proxy server (standard version)

nginx-module-geoip/stable 1.17.3-1~bionic amd64
  nginx GeoIP dynamic modules

nginx-module-geoip-dbg/stable 1.17.3-1~bionic amd64
  debug symbols for the nginx-module-geoip
```

Fortunately, there are few options for the geoip module. The one, `nginx-module-geoip/stable 1.17.3-1~bionic amd64`, looks good and matches my nginx version. So check the information of the package.

```sh
tntadmin@tntauth:/etc/nginx/modules$ sudo apt show nginx-module-geoip
Package: nginx-module-geoip
Version: 1.17.3-1~bionic
Priority: optional
Section: httpd
Maintainer: Sergey Budnevitch <sb@nginx.com>
Installed-Size: 87.0 kB
Depends: libc6 (>= 2.14), libgeoip1, nginx (= 1.17.3-1~bionic)
Homepage: http://nginx.org/
Download-Size: 11.4 kB
APT-Sources: http://nginx.org/packages/mainline/ubuntu bionic/nginx amd64 Packages
Description: nginx GeoIP dynamic modules
 GeoIP dynamic modules for nginx

N: There are 17 additional records. Please use the '-a' switch to see them.
```
Looks good and the package is maintained by a guy from nginx. Should be reliable. So install the package.
```sh
tntadmin@tntauth:/etc/nginx/modules$ sudo apt install nginx-module-geoip
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following packages were automatically installed and are no longer required:
  linux-headers-4.15.0-45 linux-headers-4.15.0-45-generic linux-image-4.15.0-45-generic linux-modules-4.15.0-45-generic linux-modules-extra-4.15.0-45-generic
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  nginx-module-geoip
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 11.4 kB of archives.
After this operation, 87.0 kB of additional disk space will be used.
Get:1 http://nginx.org/packages/mainline/ubuntu bionic/nginx amd64 nginx-module-geoip amd64 1.17.3-1~bionic [11.4 kB]
Fetched 11.4 kB in 1s (13.8 kB/s)
Selecting previously unselected package nginx-module-geoip.
(Reading database ... 153630 files and directories currently installed.)
Preparing to unpack .../nginx-module-geoip_1.17.3-1~bionic_amd64.deb ...
Unpacking nginx-module-geoip (1.17.3-1~bionic) ...
Setting up nginx-module-geoip (1.17.3-1~bionic) ...
----------------------------------------------------------------------

The GeoIP dynamic modules for nginx have been installed.
To enable these modules, add the following to /etc/nginx/nginx.conf
and reload nginx:

    load_module modules/ngx_http_geoip_module.so;
    load_module modules/ngx_stream_geoip_module.so;

Please refer to the modules documentation for further details:
http://nginx.org/en/docs/http/ngx_http_geoip_module.html
http://nginx.org/en/docs/stream/ngx_stream_geoip_module.html

----------------------------------------------------------------------
```
Looks the Geoip module install at the NGINX_HOME/modules/ directory. So Let check it out.
```sh
tntadmin@tntauth:/etc/nginx/modules$ ls
ngx_http_geoip_module-debug.so  ngx_http_geoip_module.so  ngx_stream_geoip_module-debug.so  ngx_stream_geoip_module.so
```
As I expected, ngx_http_geoip_module.so and ngx_stream_geoip_module.so are in the directory.

### Load the module in nginx

Edit the nginx.conf file.
```sh
tntadmin@tntauth:/etc/nginx/modules$ sudo vim /etc/nginx/nginx.conf
```

Put the follow code in the *top* of the configuration file.
```sh
load_module modules/ngx_http_geoip_module.so;
```

Save and close the file. Check the syntax of nginx.
```sh
tntadmin@tntauth:/etc/nginx/modules$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Cool, let's restart nginx.
```sh
tntadmin@tntauth:/etc/nginx/modules$ sudo systemctl restart nginx
```
