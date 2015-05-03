# Ubuntu 12.04 and maia_mailguard

Installation guide for `Ubuntu 12.04` and `maia_mailguard 1.0.4` using `postfix` and `LAMP`.  `maia_mailguard` will be configured with the _internal_ accounts.

Note: This guide will not cover setup or hardening of the `MTA`, `Mysql` or `SSH`
## OS install

**Note:** `Ubuntu 12.04` is [supported until 2017](http://www.ubuntu.com/info/release-end-of-life), if you want longer term support you may want to install `Ubuntu 14.04` which is supported until 2019.

1. Download the [Server ISO](http://releases.ubuntu.com/12.04/) from Ubunu. Unless you have reason for 32bit, get the 64bit version
2. Create bootable media with either a CD, DVD or USB
3. Boot from the install media
4. Walk through the installation, when prompted install `SSH server`, `LAMP server` and `mail server`
5. Once the install completes, reboot and install system updates  
`apt-get update`  
`apt-get upgrade`

## Installing dependencies

Where possible we will use Ubuntu packages to meed `maia_mailguard` dependencies, however there are a few instances where we will have to install other ways.

#### Install AV/Anti-Spam software

    apt-get -y install spamassasin pyzor razor clamav 

#### Install Perl modules

    apt-get -y install libarchive-zip-perl libberkeleydb-perl libconvert-tnef-perl libconvert-uulib-perl libcrypt-openssl-rsa-perl libdata-uuid-perl libencode-detect-perl libforks-perl libhtml-parser-perl libhttp-date-perl libmail-dkim-perl  libnet-cidr-lite-perl libnet-server-perl libtemplate-perl libunix-syslog-perl libtext-csv-perl

Additionally you will need to install a few modules via cpan

    perl -MCPAN -e shell
    install Digest::SHA1

#### Install PHP/PEAR modules

    apt-get -y install php5-dev php-pear php-mail-mime php-mail-mimedecode php-mdb2 php-mdb2-driver-mysql php-net-smtp php-auth-sasl php-net-socket php-pager php-log php-db php-mail php5-sqlite php-htmlpurifier php5-gd

Additionally you will need to install scrypt manually 

    pecl install scrypt

#### Install Smarty

    apt-get -y install smarty
    ln -s /usr/share/php/smarty/libs /usr/share/php/Smarty

## Setting up Maia_mailguard

We will now start to configure the server for maia.

1. Download the .zip or `git fech` this repo
2. Create a new user for maia:  
`adduser maia`
3. Create the required folders:  
`mkdir -p /etc/maia/templates`  
`mkdir -p /var/lib/maia/scripts`  
`mkdir /var/www/maia`

Now we have the directory structure setup we can copy the files in place

1. `cd` into the `maia_mailguard` repo you downloaded earlier
2. copy the maia and maiad conf files to /etc:  
`cp maia.conf.dist /etc/maia/maia.conf`  
`cp maiad.conf.dist /etc/maia/maiad.conf`
3. copy the scripts into their directory:  
`cp scripts/* /var/lib/maia/scripts/`
4. copy the templates into their directory:  
`cp templates/* /etc/maia/templates/`
5. copy the web files into their directory:  
`cp -R php/* /var/www/maia`
6. We need to create 3 additional directories in `/var/www/maia`:  
`mkdir /var/www/themes/desert_sand/compiled`  
`mkdir /var/www/themes/dgm/compiled`  
`mkdir /var/www/themes/ocean_surf/compiled`

Once all the files are set up we need to fix permissions and ownership of the files

`chown -R maia:maia /var/lib/maia /etc/maia`  
`chmod 750 /var/lib/maia/scripts/*.pl`  
`chmod 640 /etc/maia/templates/*.tpl`

