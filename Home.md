Welcome to the maia_mailguard wiki!

SELinux fixes:
chcon -R -t httpd_sys_rw_content_t themes/*
setsebool httpd_can_network_connect 1

Test environment:
CentOS 7 RTM
PHP 5.4.16
Smarty 3.1.9
Perl 5.16.3
