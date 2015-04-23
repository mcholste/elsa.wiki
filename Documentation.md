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
* [File Locations](#FileLocations)
  * [Hosting all files locally](#Hostingallfileslocally)
 * [Caveats for Local File Hosting](#CaveatsforLocalFileHosting)
* [Web Server](#WebServer)
* [Configuration](#Configuration)
  * [elsa_web.conf:](#elsawebconf)
  * [elsa_node.conf:](#elsanodeconf)
  * [Forwarding Logs](#ForwardingLogs)
    * [File Copy](#FileCopy)
    * [SSH](#SSH)
    * [URL](#URL)
  * [Low volume configuration tuning](#Lowvolumeconfigurationtuning)
    * [Changing num_indexes](#Changingnumindexes)
  * [Making changes to syslog-ng.conf](#Makingchangestosyslogngconf)
  * [Firewall Settings](#FirewallSettings)
  * [API Keys](#APIKeys)
* [Permissions](#Permissions)
* [Queries](#Queries)
  * [Syntax](#Syntax)
    * [Boolean Operators](#BooleanOperators)
    * [Range Operators](#RangeOperators)
    * [Transforms](#Transforms)
    * [Directives](#Directives)
    * [Query examples](#Queryexamples)
  * [Ordering](#Ordering)
  * [Keywords](#Keywords)
  * [Search data flow](#Searchdataflow)
* [Archive Queries](#ArchiveQueries)
* [Web Services API](#WebServicesAPI)
  * [Imports](#Imports)
    * [Importer Plugins](#ImporterPlugins)
* [Alerts](#Alerts)
* [Scheduled Queries](#ScheduledQueries)
* [Command-line Interface and API](#CommandlineInterfaceandAPI)
* [Performance Tuning](#PerformanceTuning)
  * [Node](#Node)
    * [Hardware](#Hardware)
    * [Filesystem Considerations](#FilesystemConsiderations)
    * [MySQL](#MySQL)
    * [VMware Considerations](#VMwareConsiderations)
  * [Web](#Web)
* [Monitoring](#Monitoring)
* [Adding Parsers](#AddingParsers)
* [Transforms](#Transforms)
  * [Syntax](#Syntax)
  * [Current Plugins](#CurrentPlugins)
* [Subsearches](#Subsearches)
* [OSSEC Integration](#OSSECIntegration)
* [Bro Integration](#BroIntegration)
* [Calculating Disk Requirements](#CalculatingDiskRequirements)
* [GeoIP Support](#GeoIPSupport)
* [Configuring IDS to Forward Logs](#ConfiguringIDStoForwardLogs)
  * [Snort](#Snort)
  * [Suricata](#Suricata)
  * [Forwarding Local Logs to ELSA](#ForwardingLocalLogstoELSA)
    * [rsyslog/Syslogd](#rsyslogSyslogd)
    * [Syslog-NG](#SyslogNG)
* [Eventlog-to-Syslog](#EventlogtoSyslog)
* [Dashboards](#Dashboards)
  * [Creating](#Creating)
  * [Authorization](#Authorization)
  * [Adding Charts](#AddingCharts)
  * [Adding Queries](#AddingQueries)
  * [Editing Charts](#EditingCharts)
    * [Advanced Chart Editing](#AdvancedChartEditing)
  * [Chart Types](#ChartTypes)
  * [Viewing Dashboards](#ViewingDashboards)
* [Performance Considerations](#PerformanceConsiderations)
* [Troubleshooting](#Troubleshooting)
	* [Log Files](#LogFiles)
		* [/data/elsa/log/node.log](#dataelsalognodelog)
		* [/var/log/apache2/error.log](#varlogapache2errorlog)
		* [/data/elsa/log/web.log](#dataelsalogweblog)
		* [/data/elsa/log/syslog-ng.log](#dataelsalogsyslognglog)
		* [/data/elsa/log/query.log](#dataelsalogquerylog)
		* [/data/elsa/log/searchd.log](#dataelsalogsearchdlog)
	* [Common Troubleshooting Symptoms](#CommonTroubleshootingSymptoms)
* [Datasources](#Datasources)
* [Livetail](#Livetail)
	* [Starting a Livetail](#StartingaLivetail)
	* [Ending a Livetail](#EndingaLivetail)
* [Saved Searches (Macros)](#SavedSearchesMacros)
	* [Macros](#Macros)
	* [Built-in Macros](#BuiltinMacros)
* [Importing Logs](#ImportingLogs)
* [Host Checks](#HostChecks)
* [Pcap/Stream/Block Integration](#PcapStreamBlockIntegration)
* [Preferences](#Preferences)
* [Keyboard Shortcuts](#KeyboardShortcuts)
* [External Documentation](#ExternalDocumentation)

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
### Updates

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

<a name="FileLocations"/>
### File Locations
The main ELSA configuration files are /etc/elsa_node.conf and /etc/elsa_web.conf. All configuration is controlled through these files, except for query permissions which are stored in the database and administrated through the web interface. Nodes read in the elsa_node.conf file every batch load, so changes may be made to it without having to restart Syslog-NG.

Most Linux distributions do not ship recent versions of Syslog-NG. Therefore, the install compiles it from source and installs it to $BASE_DIR/syslog-ng with the configuration file in $BASE_DIR/syslog-ng/etc/, where it will be read by default. By default, $BASE_DIR is /usr/local and $DATA_DIR is /data. Syslog-NG writes raw files to $DATA_DIR/elsa/tmp/buffers/<random file name> and loads them into the index and archive tables at an interval configured in the elsa_node.conf file, which is 60 seconds by default. The files are deleted upon successful load. When the logs are bulk inserted into the database, Sphinx is called to index the new rows. When indexing is complete, the loader notes the new index in the database which will make it available to the next query. Indexes are stored in $DATA_DIR/sphinx and comprise about as much space as the raw data stored in MySQL.

Archive tables typically compress at a 10:1 ratio, and therefore use only about 5% of the total space allocated to logs compared with the index tables and indexes themselves. The index tables are necessary because Sphinx searches return only the ID's of the matching logs, not the logs themselves, therefore a primary key lookup is required to retrieve the raw log for display. For this reason, archive tables alone are insufficient because they do not contain a primary key.

If desired, MySQL database files can be stored in a specified directory by adding the "mysql_dir" directive to elsa_node.conf and pointing it to a folder created which has proper permissions and SELinux/apparmor security settings.

<a name="Hostingallfileslocally"/>
### Hosting all files locally
If your ELSA web server will not have Internet access, you will need to host the Javascript for the web pages locally. To do this, after installing:

    cd /usr/local/elsa/web/inc
    wget "http://yuilibrary.com/downloads/yui2/yui_2.9.0.zip"
    unzip yui_2.9.0.zip

Edit the elsa_web.conf file and set yui/local to be "inc" and comment out "version" and "modifier."

<a name="CaveatsforLocalFileHosting"/>
### Caveats for Local File Hosting
If Internet access is not available, some plugins will not function correctly. In particular the whois plugin uses an external web service to do lookups, and these will not be possible without Internet connectivity. In addition, dashboards will not work if the client's browser does not have connectivity to Google to pull down their graphing library.

<a name="WebServer"/>
### Web Server
The web frontend is typically served with Apache, but the Plack Perl module allows for any web server to be used, including a standalone server called Starman which can be downloaded from CPAN. Any implementation will still have all authentication features available because they are implemented in the underlying Perl.

The server is backended on the ELSA web database, (elsa_web by default), which stores user information including permissions, query log, stored results, and query schedules for alerting.

Admins are designated by configuration variables in the elsa_web.conf file, either by system group when using local auth, or by LDAP/AD group when using LDAP auth. To designate a group as an admin, add the group to the array in the configuration. Under the “none” auth mode, all users are admins because they are all logged in under a single pseudo-username.

The web server is required for both log collectors and log searchers (node and web) because searches query nodes (peers) using a web services API.

<a name="Configuration"/>
### Configuration
Most settings in the elsa_web.conf and elsa_node.conf files should be fine with the defaults, but there are a few important settings which need to be changed depending on the environment.

<a name="elsawebconf"/>
### elsa_web.conf:
* Nodes: Contains the connection information to the log node databases which hold the actual data.
* Auth_method: Controls how authentication and authorization occurs. For LDAP, the ldap settings must also be filled out.
* Link_key: should be changed to something other than the default. It is used to salt the auth hashes for permalinks.
* Email: For alerts and archive query notifications, you need to setup the email server to use. If you wish to get the actual results from an alert, in addition to a link to the results, add the following config to the email section:

		 "email": {
				"include_data": 1
			}

* Meta_db: Should point to the database which stores the web management information. This can reside on a node, but probably shouldn't. The performance won't be much of a factor, so running this locally on the web server should be fine.
* Excluded_classes: If you want to remove some classes from the menus and searches altogether, configure the config entry for excluded_classes like this:

		"excluded_classes": {
			"BRO_SSL": 1
		},
APIKeys: The "apikeys" hash holds all known username/apikey combinations, such as:

		"apikeys": { "elsa": "abc" }

		
Peers: Configuration for how this ELSA node will talk to other ELSA nodes. Note that a configuration for itself (127.0.0.1) is required for any query to complete. An example configuration is:

		"peers": {
			"127.0.0.1": {
				"url": "http://127.0.0.1/",
				"user": "elsa",
				"apikey": "abc"
			}
		}
    
* Default OR: By default, all search terms are required to be found in the event to constitute a match (AND). If you wish, you can set the config value "default_or" to a true value to change the default behavior to making the search match if any of the given values are true:

		"default_or": 1
		
		
<a name="elsanodeconf"/>
### elsa_node.conf:
* Database: Edit the connection settings for the local database, if non-default.
* Log_size_limit: Total size in bytes allowed for all logs and indexes.
* Sphinx/perm_index_size: This setting must be tweaked so that perm_index_size number of logs come into the system before (num_indexes * sphinx/index_interval) seconds pass.
* Archive/percentage: Percentage of log_size_limit reserved for archive.
* Archive/days: Max number of days to retain logs for in the archive
* Sphinx/days: Max number of days to retain logs for in the indexes
* forwarding/forward_only: This node will only forward logs and not index them.
* forwarding/destinations: An array of hashes of forwarders, as detailed in the Forwarding section.

<a name="ForwardingLogs"/>
### Forwarding Logs
ELSA can be setup to forward (replicate) logs to an unlimited number of destinations in several ways:

| Method    | Config Directive |
|-----------|------------------|
| File Copy | cp               |
| SSH       | scp              |
| HTTP/S    | url              |

### File Copy
Configuration options:

| Option | Meaning                                                                                                 | Required |
|--------|---------------------------------------------------------------------------------------------------------|----------|
| dir    | Directory to copy the file to. This can be a destination where backup agent reads from or an NFS mount. | Yes      |

### SSH
Configuration options:

| Option   | Meaning                               | Required       |
|----------|---------------------------------------|----------------|
| user     | Username for SSH                      | Yes            |
| password | Password for the user                 | If no key_path |
| key_path | Path for RSA/DSA keypair files (.pub) | If no password |
| host     | IP or DNS name of host to forward to  | Yes            |
| dir      | Remote directory to copy to           | Yes            |

### URL
Configuration items:

| Option      | Meaning                                                                                                                                                                                                      | Required |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| url         | Full URL, (including https://), of where to send logs                                                                                                                                                        | Yes      |
| verify_mode | Boolean indicating whether strict SSL certificate checking is to be enforced. Use zero for certificates that don't have a trusted certificate authority on the forwarder (default self-signed, for instance) | No       |
| timeout     | Number of seconds to issue a timeout on. Defaults to zero (no timeout)                                                                                                                                       | No       |
| ca_file     | SSL certificate authority file to use to verify the remote server's certificate                                                                                                                              | No       |
| cert_file   | Client-side SSL certificate the server may require to verify the client's identity                                                                                                                           | No       |
| key_file    | Key corresponding with cert_file                                                                                                                                                                             | No       |

An example forwarding configuration may look like this:

		"forwarding": {
			"forward_only": "1",
			"destinations": [
				{ "method": "url", "url": "http://example.com/API/upload" },
				{ "method": "url", "url": "https://secure.example.com/API/upload", "ca_file": "/etc/mycafile.pem" }
			]
		}

### Low volume configuration tuning
If your ELSA node isn't receiving many logs (less than a few hundred per minute), you may need to tune your setup so that permanent indexes aren't underutilized. There are at most num_indexes number of permanent indexes, and if there isn't a free one available, the oldest one will be overwritten. If this happens before the log_size_limit has been reached, then it means that you rolled logs before you wanted to. This means you need to tweak some settings in elsa_node.conf:

* Increase num_indexes to something larger like 400
* Increase allowed_temp_percent to 80
This should give you .8 x 400 x 60 seconds of time before temp indexes get rolled into a perm index, and should give you more perm indexes before they get rolled. With 400 perm indexes, that should be more than 88 days of possible index time. If that's still not enough, move index_interval up from 60 seconds to something larger (this will extend the "lifetime" of a temp index).

If you set num_indexes to be larger than 200, you should increase the open files limit for searchd (Sphinx). You can do this on Linux by editing /etc/security/limits.conf and adding:

		root soft nofile 100000
		root hard nofile 200000

Then logout, login, and restart searchd.

### Changing num_indexes
If you change the num_indexes setting in /etc/elsa_node.conf, you will need to regenerate the /usr/local/etc/sphinx.conf file. To do so, either delete or move the existing sphinx.conf file and then run:

		echo "" | perl /usr/local/elsa/node/elsa.pl -on
		pkill searchd
		/usr/local/sphinx/bin/searchd --config /usr/local/etc/sphinx.conf

This will regenerate the config file using the new num_indexes value. There is one last step that needs to be taken, and that is to instantiate the actual Sphinx files by running indexer on these previously non-existent files. This step depends on what the new value of num_indexes is. In this example, we have changed num_indexes from 200 to 400, so we need to instantiate indexes 201 through 400. We do this thusly:

               for COUNTER in `seq 201 400`; do /usr/local/sphinx/bin/indexer --config /usr/local/etc/sphinx.conf temp_$COUNTER perm_$COUNTER; done

Now, restart searchd and the new indexes should be available.

### Making changes to syslog-ng.conf
install.sh will use /usr/local/elsa/node/conf/syslog-ng.conf as a template, using /etc/elsa_syslog-ng.conf (if it exists) as a reference for any persistent changes, and write the combination to /usr/local/syslog-ng/etc/syslog-ng.conf which is what is actually run. So, put any local changes in /etc/elsa_syslog-ng.conf to make sure they survive an update. Keep in mind that the file is included before the log {} statements, so you can redefine sources and destinations there, or put in additional log {} statements.

### Firewall Settings

| Source      | Destination    | Port                                |
|-------------|----------------|-------------------------------------|
| Web Clients | Web Node       | TCP 80/443                          |
| Web Node    | LDAP/AD Server | TCP 389/636                         |
| Web Node    | Log Node       | TCP 3306 deprecated                 |
| Web Node    | Log Node       | TCP 9306 (formerly 3307) deprecated |
| Web Node    | Log Node       | TCP 80/443                          |
| Log Clients | Log Node       | TCP/UDP 514                         |

### API Keys
The literal structure of an APIKey as it is transmitted is in the form of an HTTP Authorization header. The format is this: Authorization: ApiKey <username>:<current epoch timestamp>:<SHA512 hex digest of timestamp concatenated with configured API key>

As an example, if the API key were "abc," then the request would look like this for a user of "myuser" and a timestamp of 1364322947 would be:

Authorization: ApiKey myuser:1364322947:05e84771a03cf3aaf88e947e915f73b4ef3685a382f8ca603b787168eb464a06eb178a908b868832af6ff913ca9b096880c4f4089bc4e0585fe6ac40e29f061d
To revoke an API key, simply remove that username from the list of "apikeys" in elsa_web.conf or change the key for that username to reset it.

### Permissions
Log access is permitted by allowing certain groups either universal access (admins) or a whitelist of attributes. The attributes can be log hosts (the hosts that initially generate the logs), ranges of hosts (by IP), log classes, or log nodes (the nodes that store the logs). Groups can be either AD groups or local system groups, as per the configuration. Those in the admins group have the "Admin" drop-down menu next to the "ELSA" drop down menu in the web interface which has a "Manage Permissions" item which opens a new window for administrating group privileges.

### Queries
### Syntax
Query syntax is loosely based on Google search syntax. Terms are searched as whole keywords (no wildcards). Searches may contain boolean operations specifying that a term is required using the plus sign, negating using the minus sign, or no sign indicating that it is an “OR.” Parenthesis may be used to group terms. Numeric fields, including hosts, may have greater than or less than (and equal to) operators combined with the boolean operators.

### Boolean Operators

| Operator   | Meaning                            |
|------------|------------------------------------|
| keyword    | Query MUST include the keyword     |
| -keyword   | Query MUST NOT include the keyword |
| OR keyword | Query MAY include the keyword      |

### Range Operators
Range operators can only be used to filter search results, not provide the results to be filtered. That is, you must include a keyword in addition to the range operator. You can provide a single range operator; they do not need to be in pairs.

| Operator          | Meaning                                              |
|-------------------|------------------------------------------------------|
| attribute>value   | Attribute MAY be greater than value                  |
| attribute<value   | Attribute MAY be less than value                     |
| attribute>=value  | Attribute MAY be greater than or equal to value      |
| attribute<=value  | Attribute MAY be less than or equal to value         |
| +attribute>value  | Attribute MUST be greater than value                 |
| +attribute<value  | Attribute MUST be less than value                    |
| +attribute>=value | Attribute MUST be greater than or equal to value     |
| +attribute<=value | Attribute MUST be less than or equal to value        |
| -attribute>value  | Attribute MUST NOT be greater than value             |
| -attribute<value  | Attribute MUST NOT be less than value                |
| -attribute>=value | Attribute MUST NOT be greater than or equal to value |
| -attribute<=value | Attribute MUST NOT be less than or equal to value    |

### Transforms

Queries can have transforms applied to them. Transforms are covered later in the documentation. The syntax for using transforms is represented below.

| Term           | Meaning                                                    |
|----------------|------------------------------------------------------------|
| search clause  | Any combination of keywords and filters, as defined above  |
| transform name | Name of the transform as defined in the transform plugin   |
| param          | Parameter supplied to the transform to direct its behavior |


<search clause> [ | <transform name>([param1,param2,paramN]) ] [ | <transform name>([param1,param2,paramN]) ]

Directives
Queries have a number of modifiers in the form of directives which instruct ELSA how to query.

| Term        | Meaning                                                                                                                                                                                                       | Default Value                                                                   | Query can Batch                                                                | Example                   |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|--------------------------------------------------------------------------------|---------------------------|
| limit       | Return this number of results. A limit of zero means return an unlimited number, which constitutes a bulk query and forces the query to run in batch mode, with results delivered via a link in an email.     | 100                                                                             | Batch can occur when limit set to 0 or > Max matches (default is 1000)         | limit:1000                |
| cutoff      | Like limit, except it tells ELSA to stop searching after finding this many records, which is valuable when searching a common term and the total number of hits (as opposed to total returned) is irrelevant. | undefined                                                                       | No                                                                             | cutoff:100                |
| offset      | Partners with limit to indicate how far into a result set to go before returning results. Meaningless unless a limit larger than the default 100 is used.                                                     | 0                                                                               | No                                                                             | offset:900                |
| orderby     | Order results by this attribute.                                                                                                                                                                              | Technically, undefined, but effectively timestamp, ascending in most scenarios. | No                                                                             | orderby:host              |
| orderby_dir | Direction to order results. Must be used in conjunction with orderby.                                                                                                                                         | asc                                                                             | No                                                                             | orderby_dir:desc          |
| start       | Quoted value representing the earliest timestamp to return. Valid values are almost any date representation. See details for the complete documentation here.                                                 | undefined                                                                       | No                                                                             | end:"2013-01-01 00:00:00" |
| end         | Quoted value representing the latest timestamp to return. Valid values are as with start.                                                                                                                     | undefined                                                                       | No                                                                             | end:"2013-01-01 00:00:00" |
| groupby     | Similar to SQL GROUP BY, returns the unique values for a given attribute and the count of the distinct values.                                                                                                | undefined                                                                       | No                                                                             | groupby:host              |
| node        | Apply a filter for results only from this node (subject to boolean representations as detailed above.                                                                                                         | undefined                                                                       | No                                                                             | node:192.168.1.1          |
| datasource  | Query the given datasource as configured in the elsa_web.conf file.                                                                                                                                           | undefined                                                                       | No                                                                             | datasource:hr             |
| timeout     | Stop querying and return any results found after this number of seconds.                                                                                                                                      | 300                                                                             | No                                                                             | timeout:10                |
| archive     | If set to a true value, query will be run on archived data instead of indexed data, batching if the estimated query time exceeds the configured value (with a default of 30 seconds).                         | 0                                                                               | Yes, if estimated time is > query_time_batch_threshold (30 seconds by default) | archive:1                 |
| analytics   | If set to a true value, the query will automatically be batched and have no limit set. Results will be saved to a bulk result file, with a link to that file emailed.                                         | 0                                                                               | Yes, always                                                                    | analytics:1               |
| nobatch     | Run the query in the foreground, regardless of the estimated time it will take.                                                                                                                               | 0                                                                               | No, never                                                                      | nobatch:1                 |
| livetail    | Deprecated                                                                                                                                                                                                    |                                                                                 |                                                                                |                           |

### Query examples
Queries can be very simple, like looking for any mention of an IP address:

    10.0.20.1
Or a website

    site:www.google.com
Here is an example query for finding Symantec Anti-Virus alerts on Windows logs on ten hosts that does not contain the keyword “TrackingCookie”

    eventid:51 host>10.0.0.10 host<10.0.0.20 -TrackingCookie
One could also look for account lockouts that do not come from certain hosts:

    class:windows locked -host>10.0.0.10 -host<10.0.0.20
To see what hosts have had lockout events, one could run:

    class:windows ”locked out”
and choose the ANY.host field from the “Report On” menu. Here's an example showing hits from website example.com or website bad.com:

    site:example.com OR site.bad.com

### Ordering
You can change the column used to order your query as well as the direction using the orderby and orderby_dir keywords. For instance, to order a query by host in reverse order, use: orderby:host orderby_dir:desc. The default is orderby:timestamp orderby_dir:ASC.

### Keywords
Keywords are the words indexed and available for searching. Note that you cannot search for a partial keyword, it must be complete. Also note that keywords are comprised of not only alpha-numeric words, but also hyphens, dots, and at-signs. So, these are all complete keywords:

    1.1.1.1
    this-example.com
    me@example.com
    mal.form.ed-.ip.addr

Searches for 1.1 or example.com or ip.addr would all fail to find these terms. If you need to perform searches on partial keywords, you need to switch from an index query to an archive query by clicking the "Index" pull-down menu and choosing archive. Keep in mind that archive searches are slow, so narrowing down a time period will help significantly.

### Search data flow
When the API issues the query, it is parsed and sent to Sphinx. It then receives the log ID's that match and the API queries MySQL for those ID's:

Query → Parse → Authorize → Log → Sphinx → MySQL → Aggregation → Presentation

### Archive Queries
Queries for logs in the archive tables take much longer than indexed queries. For this reason, they are run in the background and the requester is notified via email when the query results are ready. The results are viewed through the link in the email or through the web interface menu for “Saved Results.” Archive queries are run exactly like normal queries except that the “Index” toggle button is changed to “Archive.” They may be performed on the same time range available in the indexed logs as a way of performing wildcard searches not restricted to a keyword. For example, if it was necessary to find a log matching a partial word, one could run an archive search with a narrow time selection. A user may only run a single archive query at a time to prevent system overload. In addition, there is a configuration variable specifying how many concurrent users may run an archive query (the default is four). Most systems can search about 10 million logs per minute per node from the archive. The overall flow looks like this:

Archive Query → Parse → Authorize → Log → Batch message to user

(then in background)	→ MySQL → Store in web MySQL → Email
### Web Services API
Web services currently expose three URL's for use in external apps or between nodes:

* /API/query
* /API/stats
* /API/upload

/API/query parameters:

* q: The literal query JSON object comprised of query_string and query_meta_params
* permissions: The literal JSON object containing ELSA permissions
* peer_label: The optional label to assign results from this peer (so they aren't "127.0.0.1")

/API/stats parameters:

* start: Start date of stats
* end: End date of stats

/API/upload parameters:

f* ilename: Name of the file being uploaded. Must have the header "Content-disposition" with "attachment; filename=" in the client request.
* start: Client declared start of the log data
* end: Client declared end of the log data
* md5: Client calculated MD5 of the entire file. This must match what the server calculates.
* count: declared count of records by the client
* total_errors: (optional) error count
* batch_time: (optional) time period over which the records were collected, in seconds (e.g. 60)
Required headers in addition to Authorization:
* Content-type: form-data

### Imports
You can also use /API/upload to invoke imports which allows you to POST arbitrary, unparsed files and have them imported properly. To do so, you need to set the above parameters for /API/upload, plus:

* name: (required) Arbitrary name to give this upload, filename works well, does not have to be unique.
* description: Arbitrary description, can include original client IP, etc.
* format: Specific format to use for parsing this file (optional in some cases)
* program: Optional syslog program name to assign, necessary for certain parsers.

### Importer Plugins
You can add custom importer plugins for parsing log messages. Plugins do any necessary data preparation as well as the actual loading or queueing of data. They declare what formats they parse (to allow for an exact match with a provided "format" POST parameter), as well as an optional heuristic method which will assign a score for that parser as to what priority it should be given when ELSA determines the best parser to use for an imported log which doesn't declare its format. See the plugins in elsa/web/lib/Importer/ for examples.

### Alerts
Any query that has been run may be turned into an alert by clicking the “Results...” menu button and choosing “alert.” This will execute the exact same search after every new batch of logs is loaded, and will notify the user via email of new hits in a manner similar to the archive search results.

### Scheduled Queries
Any query may be scheduled to run at a specified interval. This can be useful for creating daily or hourly reports. Creating the scheduled query is similar to creating the alert in that you choose the option from the “Results...” button after performing a search you wish to create a report from.

### Command-line Interface and API
ELSA ships with a command-line interface, elsa/web/cli.pl, which can be run when logged in on the web frontend from the shell. This can be helpful for testing or piping results to other programs. However, the Perl API provides a much more comprehensive method for accessing ELSA in a scripted fashion. You can use the included cli.pl as an example for using the API.

### Performance Tuning
### Node
### Hardware
For very high logging levels, there are many factors which can affect overall throughput and search response times. Hardware is a major factor, and disk speed is the biggest consideration. ELSA should only ever use a maximum of three CPU's at a time (during index consolidation) and usually uses only one. However, Sphinx is a threaded application, and will happily scale to as many CPU's are on the box for running queries in parallel. For this reason, four CPU's is recommended for production systems with a high load. RAM is also a factor, but less so. 2-4 GB should be enough. Searchd, the Sphinx daemon, will consume most of the RAM with its temporary indexes.

### Filesystem Considerations
Ext4 is currently the default filesystem on most recent Linux distributions. It is a happy medium between ReiserFS which is good for small files and XFS which excels at large files. ELSA deals mostly with large files, so it is recommended to create a dedicated partition for your $DATA_DIR and format it with XFS, but ext4 should not hinder performance much.

### MySQL
ELSA batch loads files using "LOAD DATA INFILE" and so it benefits from a few configuration file changes to enlarge the batch loading buffer:

    [mysqld]
    bulk_insert_buffer_size = 100M

In addition, MySQL 5.5 in general offers significant performance increases over previous versions in many areas, though those optimizations will be more apparent on the database serving the web interface versus the log node databases.

### VMware Considerations
If you are running ELSA as a VM, you should set the disk to the "high" setting to get the best performance.

### Web
The web server itself should not need any special performance tuning. Web clients, however, are highly encouraged to use either Firefox or Chrome for browsers because of the heavy use of Javascript on the page.

### Monitoring
You can use the "Stats" page under the "Admin" menu on the web interface to see what ELSA's usage looks like. To diagnose problems, refer to the $DATA_DIR/elsa/log directory, especially the node.log and web.log files, respectively.

You may also want to look for network problems on nodes, especially kernel drops. You can errors like this with this command:

    netstat -s | grep -i errors

Look at the whole output of "netstat -s" for context if you see errors.

It may also be a good idea to establish a log that you know should periodically occur. Then do a query on the web interface and report on a time value, such as hour or day, and look for any fluctuations in that value that could indicate log loss.

### Adding Parsers
In order to add parsers, you need to add patterns to the patterndb.xml file. If you need to create new log classes and fields, it's not too hard, but right now there is no web interface (that's planned in the future). You'll need to add classes to the "classes" table, fields to the "fields" table, then use the offsets listed under $Field_order in web/lib/Fields.pm to create the right entries in "fields_classes_map." Please note that the class name MUST be upper-case. Other than those few database entries, adding the pattern and restarting syslog-ng and apache is all you have to do. The new fields will show up in the web interface, etc. If you can, try to create patterns which re-use existing classes and fields, then just dropping them into the patterndb.xml file will instantly make them parse correctly-no DB work or restarts needed. I plan on making a blog post on how to do this soon, but let me know if you run into any troubles. Here's an example to get you started:

Example log program: test_prog message: source_ip 1.1.1.1 sent 50 bytes to destination_ip 2.2.2.2 from user joe Pick a class_id greater than 10000 for your own custom classes. Let's say this is the first one, so your new class_id will be 10000. What to insert into syslog database on log node:

   INSERT INTO classes (id, class) VALUES (10000, "NEWCLASS");
Our fields will be conn_bytes, srcip, and dstip, which already exist in the "fields" table as well as "myuser" which we will create here for demonstration purposes:

		INSERT INTO fields (field, field_type, pattern_type) VALUES ("myuser",
		"string", "QSTRING");
		
		INSERT INTO fields_classes_map (class_id, field_id, field_order)
		VALUES ((SELECT id FROM classes WHERE class="NEWCLASS"), (SELECT
		id FROM fields WHERE field="srcip"), 5);
		INSERT INTO fields_classes_map (class_id, field_id, field_order)
		VALUES ((SELECT id FROM classes WHERE class="NEWCLASS"), (SELECT
		id FROM fields WHERE field="conn_bytes"), 6);
		INSERT INTO fields_classes_map (class_id, field_id, field_order)
		VALUES ((SELECT id FROM classes WHERE class="NEWCLASS"), (SELECT
		id FROM fields WHERE field="dstip"), 7);

Now the string field "myuser" at field_order 11, which maps to the first string column "s0":

		INSERT INTO fields_classes_map (class_id, field_id, field_order)
		VALUES ((SELECT id FROM classes WHERE class="NEWCLASS"), (SELECT
		id FROM fields WHERE field="myuser"), 11);

5, 6, and 7 correspond to the first integer columns in the schema "i0," "i1," and "i2." In the pattern below, we're extracting the data and calling it i0-i2 so that it goes into the log database correctly. The above SQL maps the names of these fields in the context of this class to those columns in the raw database when performing searches.

Example pattern:

		<ruleset name="does_not_matter" id='does_not_matter_either'>
										<pattern>test_prog</pattern>
										<rules>
														<rule provider="does_not_matter" class='21' id='21'>
																		<patterns>
																						<pattern>source_ip @IPv4:i0:@ sent @ESTRING:i1: @bytes to destination_ip @IPv4:i2:@ from user @ANYSTRING:s0:@</pattern>
																		</patterns>
																		<examples>
																			<example>
																				<test_message program="test_prog">source_ip 1.1.1.1 sent 50 bytes to destination_ip 2.2.2.2 from user joe</test_message>
																				<!-- srcip -->
																				<test_value name="i0">1.1.1.1</test_value>
																				<!-- conn_bytes -->
																				<test_value name="i1">50</test_value>
																				<!-- dstip -->
																				<test_value name="i2">2.2.2.2</test_value>
																				<!-- myuser -->
																				<test_value name="s0">joe</test_value>
																			</example>
																		</examples>
														</rule>
										</rules>
						</ruleset>
Add this in the patterndb.xml between the

**<patterndb>**
**</patterndb>**
elements. You can test this on a log node using the /usr/local/syslog-ng/bin/pdbtool utility like so:
    /usr/local/syslog-ng/bin/pdbtool test -p /usr/local/elsa/node/conf/patterndb.xml
This should print out all of the correct test values. You can test it against example messages as well like this:

    /usr/local/syslog-ng/bin/pdbtool match -p /usr/local/elsa/node/conf/patterndb.xml -P test_prog -M "source_ip 1.1.1.1 sent 50 bytes to destination_ip 2.2.2.2 from user joe"
After the patterndb.xml file and the database are updated, you will need to restart syslog-ng:

   service syslog-ng restart
If you are already logged into ELSA, simply refreshing the page should make those new classes and fields available.

### Transforms
ELSA has a powerful feature called transforms which allow you to pass the results of a query to a backend plugin. The plugins that currently ship with ELSA include whois, dnsdb, and CIF (Collective Intelligence Framework). There are also utility transforms filter, grep, and sum.

### Syntax
Transforms are modeled after UNIX-style command pipes, like this:

    site:www.google.com | whois | sum(descr)
This command finds all URL requests for site www.google.com, passes those results to the whois plugin which attaches new fields like org and description, and then passes those results to the sum transform which takes the argument "descr" indicating which field to sum. The result is a graph of the unique "descr" field as provided by the whois plugin.

Plugins take the syntactical form of:

    query | plugin_1(arg1,arg2,argn) | plugin_n(arg1,arg2,argn)
### Current Plugins
The currently shipped plugins are:

| Name               | Args                                 | Description                                                                                                                                                                                         | Configuration                                                                                   |
|--------------------|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| whois              |                                      | ARIN and RIPE online databases to add network owner info                                                                                                                                            | web: "transforms/whois/known_subnets", "transforms/whois/known_orgs"                            |
| dnsdb              |                                      | isc.dnsdb.org's database (if an api key is provided)                                                                                                                                                | web: "transforms/dnsdb/limit", "transforms/dnsdb/apikey"                                        |
| cif                |                                      | Queries a local Collective Intelligence Framework server                                                                                                                                            | web: "transforms/whois/known_subnets", "transforms/whois/known_orgs", "transforms/cif/base_url" |
| grep               | regex on field, regex on value       | Only passes results that match the test                                                                                                                                                             |                                                                                                 |
| filter             | regex on field, regex on value       | Only passes results that do not match the test                                                                                                                                                      |                                                                                                 |
| sum                | field                                | Sums the total found for the given field                                                                                                                                                            |                                                                                                 |
| anonymize          |                                      | Anonymizes any IP's found that match the configuration for "transforms/whois/known_subnets"                                                                                                         | web: "transforms/whois/known_subnets"                                                           |
| database (example) | field to pass to database            | Adds record found in database to displayed record after using the given field as a lookup in the database                                                                                           | web: "transforms/database/"                                                                     |
| geoip              |                                      | Uses the local GeoIP database to attach geo info to any IP's of hostnames found                                                                                                                     |                                                                                                 |
| has                | value,operator (defaults to >),field | Defaults to returning only records that have more than the given count in a groupby result. Args can change operator to less than, etc., and also specify a specific field in a non-groupby result. |                                                                                                 |
| interval           |                                      | Calculates the number of seconds elapsed between records returned and adds that value as a transform field                                                                                          |                                                                                                 |
| local              |                                      | Returns only records which have a value in the configured local subnets                                                                                                                             | web: "transforms/whois/knonw_subnets"                                                           |
| remote             |                                      | Returns only records which do not have a value in the configured local subnets                                                                                                                      | web: "transforms/whois/knonw_subnets"                                                           |
| parse              | pattern_name                         | Given the name of a configured pattern, will use preconfigured regular expressions to extract fields from result messages. It can be used as a way of post-search parsing.                          | web: "transforms/parse/(pattern_name)"                                                          |
| scanmd5            |                                      | Checks all configured URL sources for hits on any MD5's contained in a record. By default, it will check Shadowserver, but can also check VirusTotal if an API key is configured.                   | web: "transforms/scanmd5/virustotal_apikey"                                                     |