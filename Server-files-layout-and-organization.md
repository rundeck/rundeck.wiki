## Requirements

* The layout follows the FHS - [[http://www.pathname.com/fhs/]] guidelines as reasonably possible.  Config goes in /etc, logs go in /var/log, runtime state is in /var/run, commands in /usr/local/bin and /usr/local/sbin, etc.
* There is a main rundeck package and a client subpackage.

## Files
### Application Code
* `/etc/init.d/rundeckd`
* `/var/lib/rundeck/<3rd-party>.jar`


### Configuration
* `/etc/rundeck/server`
* `/etc/rundeck/client`
* `/etc/rundeck/security/admin.aclpolicy`

### Instance Specific Configuration
* `/var/rundeck/projects.d`
* `/var/rundeck/jobs.d`

### Logs
* `/var/log/rundeck/...` top level directory for all logs
* `/var/log/rundeck/authorization.audit.log`
* `/var/log/rundeck/error.log`

### Runtime Data
* `/var/run/rundeck/data`

### Administrators Utilities
* `/usr/sbin/rundeck-*`

### User Utilities 
*Likely a subpackage*

* `/usr/bin/dispatch`
* `/usr/bin/run`
* `/usr/bin/rd-jobs`
* `/usr/bin/rd-queue`
* `/usr/bin/rd-project`
* `/usr/bin/rd-setup`
* `/usr/bin/rd-check`