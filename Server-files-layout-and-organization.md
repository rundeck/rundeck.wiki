## Requirements

* The layout follows the FHS - [[http://www.pathname.com/fhs/]] guidelines as reasonably possible.  Config goes in /etc, logs go in /var/log, runtime state is in /var/run, commands in /usr/local/bin and /usr/local/sbin, etc.
* There is a main rundeck package and a client subpackage.

## Files
### Application Code
* `/var/lib/rundeck/rundeck.war`
* `/var/lib/rundeck/<3rd-party>.jar`
* `/etc/init.d/rundeck`

### Configuration
* `/etc/rundeck/server`
* `/etc/rundeck/client`
* `/etc/rundeck/security/admin.aclpolicy`

### Logs
* `/var/log/rundeck/authorization.audit.log`
* `/var/log/rundeck/error.log`

### Runtime Data
* `/var/run/rundeck/data`

### Administrators Utilities
* `/usr/sbin/rundeck-*`

### User Utilities 
*Likely a subpackage*

* `/usr/bin/dispatch`
* `/usr/bin/resources`