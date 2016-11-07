Installation script for Ubuntu 14.04 and Maia Mailguard 1.0.4. Based on a previous script written by mr88talent at yahoo dot com for Ubuntu 12.04, heavily modified by chris.boyle.1978@gmail.com.

Script Link [Updated 07/03/16]: http://pastebin.com/RsrxPkxG  
Script Link [OLD]: http://pastebin.com/WN5KD6ka

**Known Issues:**  
  
**First:**  
  
When the Quarantine gets Processed, you may receive an email with errors like this:  
  
plugin: failed to parse plugin (from @INC): Can't locate Mail/SpamAssassin/Plugin/SpamCop.pm:   Permission denied at (eval 41) line 1.  
plugin: failed to parse plugin (from @INC): Can't locate Mail/SpamAssassin/Plugin/AutoLearnThreshold.pm:   Permission denied at (eval 42) line 1.  
plugin: failed to parse plugin (from @INC): Can't locate Mail/SpamAssassin/Plugin/WhiteListSubject.pm:   Permission denied at (eval 43) line 1.  
  
This is due to a change that's caused one of the Cron jobs to be interpreted slightly different. The script launches in the Current Working Directory of /root and fails all Directory access. So, we must change the Cron job to this (Adding the dash after /bin/su):  
  
/bin/su - maia -s /bin/bash -c '/var/lib/maia/scripts/process-quarantine.pl --learn --report'  
  
**Second:**  
  
After installation, you may need to edit the following two files:  
/etc/postfix/mysql-transport.cf  
/etc/postfix/mysql-relay.cf  
  
Replace this line:  
host=localhost  
  
With this:  
hosts=127.0.0.1  
  
This will resolve an issue with Postfix's MySQL lookups.  
  
**Third:**  
  
You will likely get an email with the following errors, regarding clamav-unofficial-sigs:  
  
curl: (6) Could not resolve host: clamav.securiteinfo.com  
  
The reason is that there has been some major changes to the package since the version included in the script was written. You'll have to download the new version and install it via the instructions in the INSTALL file. Don't forget to comment out or remove the entry for the old version from /etc/crontab:  
  
Link: https://github.com/extremeshok/clamav-unofficial-sigs  
    
I'll be making some changes and preparing a new script for Ubuntu 16.04 as soon as time permits.