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

### Install AV/Anti-Spam software

    apt-get -y install spamassasin pyzor razor clamav 

## Setting up Maia_mailguard

