Installation script for Ubuntu 14.04 and Maia Mailguard 1.0.4. Based on a previous script written by mr88talent at yahoo dot com for Ubuntu 12.04, heavily modified by chris.boyle.1978@gmail.com.

Script Link [Updated 07/03/16]: http://pastebin.com/RsrxPkxG  
Script Link [OLD]: http://pastebin.com/WN5KD6ka


**I believe the following issues have been resolved already but it's unverified:**

There's an associated group of files "maia_files.tar.gz" that I have to find a place to host for download. Besides that, it appears to produce a functional installation of Maia Mailguard. There are some issues with Smarty 3 but I'm hoping that they'll be resolved soon.

Example issue:

When going to the Statistics page of Maia Mailguard, the following error is in the Apache log:

[Tue Aug 18 11:51:36.161877 2015] [:error] [pid 1915] [client 10.0.20.10:53098] PHP Fatal error:  Uncaught exception 'SmartyCompilerException' with message 'Syntax Error in template &quot;/var/www/mail/themes/ocean_surf/templates/stats.tpl&quot;  on line 59 &quot;{$lang.text_efficiency}  {$eff_pct*100|string_format:&amp;quot;%.2f&amp;quot;}%&quot; unknown modifier &quot;string_format&quot;' in /usr/share/php/smarty3/sysplugins/smarty_internal_templatecompilerbase.php:665\nStack trace:\n#0 /usr/share/php/smarty3/sysplugins/smarty_internal_compile_private_modifier.php(132): Smarty_Internal_TemplateCompilerBase->trigger_template_error('unknown modifie...', 59)\n#1 /usr/share/php/smarty3/sysplugins/smarty_internal_templatecompilerbase.php(473): Smarty_Internal_Compile_Private_Modifier->compile(Array, Object(Smarty_Internal_SmartyTemplateCompiler), Array, NULL, NULL)\n#2 /usr/share/php/smarty3/sysplugins/smarty_internal_templatecompilerbase.php(257): Smarty_Internal_TemplateCompilerBase->callTagCompiler('private_modifie...', Array, Array)\n#3 /usr/share/php/smarty3/sysplugins/smarty_internal_templateparser.php(2577 in /usr/share/php/smarty3/sysplugins/smarty_internal_templatecompilerbase.php on line 665, referer: http://10.0.20.191/welcome.php?