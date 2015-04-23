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
* [Capabilities](#Capabilities)
* [Installation](#Installation)
  *  [Updates](#Updates)
* [Plugins](#Plugins)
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

<a name="Capabilities"/>
### Capabilities
ELSA achieves n node scalability by allowing every log receiving node to operate completely independently of the others. Queries from a client through the API against the nodes are sent in parallel so the query will take only the amount of time the of the longest response. Query results are aggregated by the API before being sent to the client as a response. Response times vary depending on the number of query terms and their selectivity, but a given node on modest hardware takes about one half second per billion log entries.

Log reception rates greater than 50,000 events per second per node are achieved through the use of a fast pattern parser in Syslog-NG called PatternDB. The pattern parser allows Syslog-NG to normalize logs without resorting to computationally expensive regular expressions. This allows for sustained high log reception rates in Syslog-NG which are piped directly to a Perl program which further normalizes the logs and prepares large text files for batch inserting into MySQL. MySQL is capable of inserting over 100,000 rows per second when batch loading like this. After each batch is loaded, Sphinx indexes the newly inserted rows in temporary indexes, then again in larger batches every few hours in permanent indexes.

Sphinx can create temporary indexes at a rate of 50,000 logs per second consolidate these temporary indexes at around 35,000 logs per second, which becomes the terminal sustained rate for a given node. The effective bursting rate is around 100,000 logs per second, which is the upper bound of Syslog-NG on most platforms. If indexing cannot keep up, a backlog of raw text files will accumulate. In this way, peaks of several hours or more can be endured without log loss but with an indexing delay.

The overall flow diagram looks like this:

Live, continuously:

Network → Syslog-NG (PatternDB) → Raw text file

or

HTTP upload → Raw text file

Batch load (by default every minute):

Raw text file → MySQL → Sphinx

<a name="Installation"/>
### Installation
Installation is done by running the install.sh file obtained either by downloading from the sources online or grabbing from the install tarball featured on the ELSA Google Code home page. When install.sh runs, it will check for the existence of /etc/elsa_vars.sh to see if there are any local customizations, such as passwords, file locations, etc. to apply. The install.sh script will update itself if it finds a newer version online, so be sure to store any changes in /etc/elsa_vars.sh. The install.sh script should be run separately for a node install and a web install. You can install both like this: sh install.sh node && sh install.sh web. Installation will attempt to download and install all prerequisites and initialize databases and folders. It does not require any interaction.

Currently, Linux and FreeBSD 8.x are supported, with Linux distros based on Debian (including Ubuntu), RedHat (including CentOS), and SuSE tested. install.sh should run and succeed on these distributions, assuming that the defaults are chosen and that no existing configurations will conflict.

<a name="Updates"/>
## Updates
Updating an installation is done via the install.sh file (assuming your ELSA directory is /usr/local/elsa): sh /usr/local/elsa/contrib/install.sh node update && sh /usr/local/elsa/contrib/install.sh web update. This will check the web for any updates and apply them locally, taking into account local customizations in /etc/elsa_vars.sh.

<a name="Plugins"/>
### Plugins
ELSA ships with several plugins:

* Windows logs from [Eventlog-to-Syslog](https://code.google.com/p/eventlog-to-syslog/)
* Snort/Suricata logs
* Bro logs
* Url logs from [httpry_logger](https://enterprise-log-search-and-archive.googlecode.com/files/httpry_logger.pl)

These plugins tell the web server what to do when a user clicks the "Info" link next to each log. It can do anything, but it is designed for returning useful information in a dialog panel in ELSA with an actions menu. An example that ships with ELSA is that if a [StreamDB](https://code.google.com/p/streamdb/) URL is configured (or OpenFPC) any log that has an IP address in it will have a "getPcap" option which will autofill pcap request parameters for one-click access to the traffic related to the log being viewed.

New plugins can be added easily by subclassing the "Info" Perl class and editing the elsa_web.conf file to include them. Contributions are welcome!

### File Locations
The main ELSA configuration files are /etc/elsa_node.conf and /etc/elsa_web.conf. All configuration is controlled through these files, except for query permissions which are stored in the database and administrated through the web interface. Nodes read in the elsa_node.conf file every batch load, so changes may be made to it without having to restart Syslog-NG.

Most Linux distributions do not ship recent versions of Syslog-NG. Therefore, the install compiles it from source and installs it to $BASE_DIR/syslog-ng with the configuration file in $BASE_DIR/syslog-ng/etc/, where it will be read by default. By default, $BASE_DIR is /usr/local and $DATA_DIR is /data. Syslog-NG writes raw files to $DATA_DIR/elsa/tmp/buffers/<random file name> and loads them into the index and archive tables at an interval configured in the elsa_node.conf file, which is 60 seconds by default. The files are deleted upon successful load. When the logs are bulk inserted into the database, Sphinx is called to index the new rows. When indexing is complete, the loader notes the new index in the database which will make it available to the next query. Indexes are stored in $DATA_DIR/sphinx and comprise about as much space as the raw data stored in MySQL.

Archive tables typically compress at a 10:1 ratio, and therefore use only about 5% of the total space allocated to logs compared with the index tables and indexes themselves. The index tables are necessary because Sphinx searches return only the ID's of the matching logs, not the logs themselves, therefore a primary key lookup is required to retrieve the raw log for display. For this reason, archive tables alone are insufficient because they do not contain a primary key.

If desired, MySQL database files can be stored in a specified directory by adding the "mysql_dir" directive to elsa_node.conf and pointing it to a folder created which has proper permissions and SELinux/apparmor security settings.

# Hosting all files locally
If your ELSA web server will not have Internet access, you will need to host the Javascript for the web pages locally. To do this, after installing: