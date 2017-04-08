# NAGIOS  

## Automation for creating cluster runs as follows:

(This is from the scripts contained in this repo https://github.com/jmcsagdc/Automation_NTI-310)  
* 1-flexible-creator.py  
  * is run on a gcloud sdk installed and authorized management system like a laptop or properly permissioned VM  
* 2-pre-install.sh  
  * is created by above script and passed into spawned instances as metadata to download REPO and kick off...  
* 3-machine-helper.py  
  * which examines the tags for the instance and calls supplemental scripts to configure according to purpose  
Nagios specific:  
* install-nagios-server-centos.sh  
  * runs on the server and does 90% of the configuration  
* install-nagios-client-centos.sh  
  * runs on each client machine and does 100% of the config with the help of imported helper script(s) like helper-get-nagios.py  
* utility-add-nagios-client-configs.py 
  * runs on the server and adds the appropriate client confirguration files for remaining 10% of the server install.  
  * This then reloads the nagios service to pick up the new configs.  
  * This script makes use of functions found in the imported helpers.py  

## configs:  
### SERVER:  
1. /etc/xinetd.d/nrpe  
1. /usr/local/nagios/etc/nagios.cfg  
1. /usr/local/nagios/etc/objects/contacts.cfg  
1. /usr/local/nagios/etc/objects/commands.cfg  
1. /usr/local/nagios/etc/htpasswd.users (indirectly via htpasswd)  
1. /usr/local/nagios/etc/servers/<client_hostname>.cfg  
1. ...httpd config seemed to be right as installed, oddly.  

### CLIENT:  
1. /etc/nagios/nrpe.cfg  
1. /etc/nrpe.d/op5_commands.cfg  

## NOTABLE ISSUES:  
setenforce 0 must be run on both client and server or errors show up, services don't start, annoying stuff.  

## ADDITIONALL RESOURCES:  

NAGIOS email lists:  
https://lists.sourceforge.net/lists/listinfo/nagios-announce  
To post a message to all the list members, send email to nagios-announce@lists.sourceforge.net  

https://lists.sourceforge.net/lists/listinfo/nagios-users  
To post a message to all the list members, send email to nagios-users@lists.sourceforge.net  