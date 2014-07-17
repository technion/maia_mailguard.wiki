Welcome to the maia_mailguard wiki!
===================================

SELinux fixes
------------
<pre>
chcon -R -t httpd_sys_rw_content_t themes/*
setsebool httpd_can_network_connect 1
</pre>

Test environment
----------------
* CentOS 7 RTM
* PHP 5.4.16
* Smarty 3.1.9
* Perl 5.16.3

Using Maia Transport Routes
---------------------------
<pre>
main.cf:
transport_maps = mysql:/etc/postfix/mysql-transport.cf
relay_domains = mysql:/etc/postfix/mysql-relay.cf

MySQL-transport.cf:
host=localhost
dbname=maia
user=maia
password=password
query=SELECT transport FROM maia_domains WHERE routing_domain = '%s';[root@mx6 postfix]# more mysql-relay.cf

MySQL-relay.cf:
host=localhost
dbname=maia
user=maia
password=password
query=SELECT 'OK' FROM maia_domains WHERE routing_domain = '%s';
</pre>


