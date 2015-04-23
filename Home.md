<a name="introduction"/>
### Introduction

Enterprise Log Search and Archive is a solution to achieve the following:

* Normalize, store, and index logs at unlimited volumes and rates
* Provide a simple and clean search interface and API
* Provide an infrastructure for alerting, reporting and sharing logs
* Control user actions with local or LDAP/AD-based permissions
* Plugin system for taking actions with logs
* Exist as a completely free and open-source project

ELSA accomplishes these goals by harnessing the highly-specialized strengths of other open-source projects: Perl provides the glue to asynchronously tie the log receiver (Syslog-NG) together with storage (MySQL) and indexing (Sphinx Search) and serves this over a web interface provided either by Apache or any other web server, including a standalone pure-Perl server for a lighter footprint.
<a name="TableofContents"/>
### Table of Contents
* [Introduction](#introduction)
* [Table of Contents] (#TableofContents)
* [Why ELSA?](#WhyELSA)
* Capabilities
* Installation
  *  Updates
* Plugins
* File Locations
  * Hosting all files locally
    * Caveats for Local File Hosting
* Web Server
* Configuration
  * elsa_web.conf:
  * elsa_node.conf:
  * Forwarding Logs
    * File Copy
    * SSH
    * URL
  * Low volume configuration tuning
    * Changing num_indexes
  * Making changes to syslog-ng.conf
  * Firewall Settings
  * API Keys
* Permissions
* Queries
  * Syntax
    * Boolean Operators
    * Range Operators
    * Transforms
    * Directives
    * Query examples
  * Ordering
  * Keywords
  * Search data flow
* Archive Queries
* Web Services API
  * Imports
    * Importer Plugins
* Alerts
* Scheduled Queries
* Command-line Interface and API
* Performance Tuning
  * Node
    * Hardware
    * Filesystem Considerations
    * MySQL
    * VMware Considerations
  * Web
* Monitoring
* Adding Parsers
* Transforms
  * Syntax
  * Current Plugins
* Subsearches
* OSSEC Integration
* Bro Integration
* Calculating Disk Requirements
* GeoIP Support
* Configuring IDS to Forward Logs
  * Snort
  * Suricata
  * Forwarding Local Logs to ELSA
    * rsyslog/Syslogd
    * Syslog-NG
* Eventlog-to-Syslog
* Dashboards
  * Creating
  * Authorization
  * Adding Charts
  * Adding Queries
  * Editing Charts
    * Advanced Chart Editing
  * Chart Types
  * Viewing Dashboards
* Performance Considerations
* Troubleshooting
	* Log Files
		* /data/elsa/log/node.log
		* /var/log/apache2/error.log
		* /data/elsa/log/web.log
		* /data/elsa/log/syslog-ng.log
		* /data/elsa/log/query.log
		* /data/elsa/log/searchd.log
	* Common Troubleshooting Symptoms
* Datasources
* Livetail
	* Starting a Livetail
	* Ending a Livetail
* Saved Searches (Macros)
	* Macros
	* Built-in Macros
* Importing Logs
* Host Checks
* Pcap/Stream/Block Integration
* Preferences
* Keyboard Shortcuts
* External Documentation

<a name="WhyELSA"/>
### Why ELSA?
I wrote ELSA because commercial tools were both lacking and cost prohibitive. The only tool that provided the features I needed was Splunk. Unfortunately, it was cost prohibitive and was too slow to receive the log volume I wanted on the hardware I had available. ELSA is inspired by Splunk but is focused on speed versus dashboards and presentation.

In designing ELSA, I tried the following components but found them too slow. Here they are ordered from fastest to slowest for indexing speeds (non-scientifically tested):

1. Tokyo Cabinet
1. MongoDB
1. TokuDB MySQL plugin
1. Elastic Search (Lucene)
1. Splunk
1. HBase
1. CouchDB
1. MySQL Fulltext


