**new**: Check out the [Rundeck Development Trello board](https://trello.com/board/rundeck-development/518942f94e39d7a36901490b), we are now actively tracking community requests for features, issues, and other work on this board.  Please *vote* and/or comment on any issue that interests you!

If you have a new feature request or question, please email the [rundeck-discuss](http://groups.google.com/group/rundeck-discuss) Google group.

If you have Rundeck bug to report, please file it in the [issue tracker](http://github.com/dtolabs/rundeck/issues).

This page contains high-level strategic project efforts.

## High level goals

Rundeck is focussed on being a simple workflow automation tool that via plugins allows you to integrate to a range of tools and sources of data.

## Features

User feedback is the primary driver to prioritizing features. The following lists describe what we have in mind for future releases.

### Plugins
* Plugin portal and browser
* Plugins that allow you to introduce new kinds of workflow steps. [Done]
* Plugins to integrate data sources about the resources in your environment [Done]
* Plugins to let you invoke remote actions across hosts over your chosen transport or execution mechanism [Done]

### Workflow
* Data share between steps [Done]
* Configurable queue and semaphore
* Retry (w/ threshold), pre-, post-condition workflows
* Job iteration and step concurrency

### Security 
* Graphical administration of the access control policy [Done - Rundeck PRO]

### Packaging and installation
* Debian, Solaris, Windows packaging and service management
* Chef, Puppet support for installation

### Technology updates
* Upgrade to Grails 2.x [old]
* Upgrade to Grails 3 [in-progress: <https://github.com/rundeck/rundeck/projects/1> ]
* JDK 10 support [in-progress]