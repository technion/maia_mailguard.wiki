Installation script for Ubuntu 14.04 and Maia Mailguard 1.0.4. Based on a previous script written by mr88talent at yahoo dot com for Ubuntu 12.04, heavily modified by chris.boyle.1978@gmail.com.

Script Link [Updated 07/03/16]: http://pastebin.com/RsrxPkxG  
Script Link [OLD]: http://pastebin.com/WN5KD6ka

**Known Issues:**  
  
After installation, you may need to edit the following two files:  
/etc/postfix/mysql-transport.cf  
/etc/postfix/mysql-relay.cf  
  
Replace this line:  
host=localhost  
  
With this:  
hosts=127.0.0.1  
  
This will resolve an issue with Postfix's MySQL lookups. I'll be making some changes and preparing a new script for Ubuntu 16.04 as soon as time permits.