MOD SECQRUITE

yum install httpd.686
service httpd start
chkconfig --level 2345 httpd on
yum install mysql.i686
Y
yum install mysql-server
Y
service mysql start
chkconfig --level 2345 mysql on
mysqladmin -u root password 123456
mysql -u root -p
create database dvwa;
show databases;
quit
yum install php.i686
Y
yum install php-pear php-pear-DB
Y
yum install php-mysql
cd /home/kiencao/Desktop
cp DVWA-1.0.7.zip /var/www/html/
cd /var/www/html
unzip DVWA-1.0.7.zip
cd dvwa/config/
cp config.inc.php config.inc.php.BKP
chmod 000 config.inc.php.BKP
vi config.inc.php =>Dbpassword =123456
service httpd resart
ifconfig
yum install httpd-devel libxml2-devel pcre-devel apr-devel
apr-util-devel curl-devel –y
yum install gcc
wget http://download.fedoraproject.org/pub/epel/6/i386/epel-release6-8.noarch.rpm
rpm -ivh epel-release-6-8.noarch.rpm
yum repolist
yum install mod_security
vi /etc/httpd/conf.d/mod_security.conf => secrule ON
wq
service httpd restart
( When starting the httpd process you may receive the following error : 

Starting httpd: httpd: Could not reliably determine the server's fully qualified domain name, using 127.0.0.1 for ServerName

You might get this error when restarting Apache. To resolve the issue add the following to your httpd.conf file :
 cd /etc/httpd/conf => vi httpd.conf
ServerName 127.0.0 )
vi /etc/host (Duoi' dong` 127.0.0.1..... them 1 dong` "127.")

 check sql: 3' and 1=0 union select null,database() -- -
 check XSS: <script>alert("XSS")</script>
tao tep tin touch /etc/httpd/conf.d/rule.conf va chen dong luat sau

SecRule REQUEST_COOKIES|!REQUEST_COOKIES:/__utm/|!REQUEST_COOKIES:/
_pk_ref/|REQUEST_COOKIES_NAMES|ARGS_NAMES|ARGS|XML:/*
"(/\*!?|\*/|[';]--|--[\s\r\n\v\f]|(?:--[^-]*?-)|([^\-&])#.*?[\s\r\n\v\f]|;?\\x00)"
"phase:2,deny,status:403,id:'1',msg:'SQL Inject',log

SecRule ARGS "(?i)(<script[^>]*>[\s\S]*?<\/script[^>]*>|<script[^>]*>[\s\S]*?<\/script[[\s\S]]*[\
s\S]|<script[^>]*>[\s\S]*?<\/script[\s]*[\s]|<script[^>]*>[\s\S]*?<\/script|<script[^
>]*>[\s\S]*?)" "phase:2,deny,status:403,id:'2',msg:'XSS Filter',log

service httpd restart

 DOS:
cd /sloworis.pl
perl sloworis.pl -dns xxxx

centos:
[root@webserver ~]# cd /etc/httpd/conf

vi httpd.conf
:set nu 
202 LoadModule reqtimeout_module modules/mod_reqtimeout.so
379  RequestReadTimeout header=20-40,MinRate=500 body=20,MinRate=500
:wq

service httpd restart

SURICATA:
(Cai`)
https://redmine.openinfosecfoundation.org/projects/suricata/wiki/CentOS_Installation
(Config)
https://blog.rapid7.com/2017/02/14/how-to-install-suricata-nids-on-ubuntu-linux/



