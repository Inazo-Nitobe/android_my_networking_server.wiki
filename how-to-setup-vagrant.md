from the url below.

https://app.vagrantup.com/bento/boxes/centos-7.4
```
yum install epel-release
rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
yum install httpd
yum install --enablerepo=remi-php71 php
```