All current feature requests are tracked [here](http://rundeck.lighthouseapp.com/projects/59277-development/overview) but this page contains strategic project efforts.

## High level goals

Rundeck is meant to be an operations console to define and manage automation in a cloud(y) environment.

## Features

User feedback is the primary driver to prioritizing features. The following lists describe what we have in mind for future releases.

* Monitoring, statistics and logging
    * Forward job execution data to a stats collection agent
    * Consume operational state about nodes from monitoring collection stations
    * Alarm responses trigger Rundeck action (execute job or ad hoc command)
    * Log event forwarder plugins

* Snippets
    * Bundles of boiler plate command strings searchable by description, too
    * Command completion in Run and Job composition pages
    * Snippets can come from ad hoc command history

* Workflow
    * Workflow step plugin - Exposes new types of actions along w/ needed widgetry
    * Data share between steps
    * Configurable queue and semaphore
    * Retry (w/ threshold), pre-, post-condition workflows
    * Job iteration and step concurrency

* Node execution
    * Part of project setup, configures to the compute service remote command execution capability
    * Highlight filtered console output
    * Execution search include all output

* Node provider
    * Part of project setup
    * Plugin system to resource model source
    * Merging and mapping multiple sources
    * Columnar, filterable resource listings
    * Job-history generated tags
    * Tag predicates

* Standalone
    * “headless” mode – “dispatch” and “run” tools – requires support for exec’ing workflows outside of a running server context. Eases integration inside closed virtual environments like Vagrant

* Security 
    * Simplified access control policy

* Help
    * Contextual help system in GUI

* Packaging and installation
    * Debian, Solaris, Windows packaging and service management
    * Chef, Puppet support for installation

* Build
    * Simplified (and unified) build process and tooling