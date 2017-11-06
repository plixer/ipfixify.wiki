System Metrics mode collects various metrics from one or more Microsoft Windows or Linux machines and sends IPFIX flows to the configured IPFIX Collectors.

Currently, the following data is configurable to collect in System Metrics Mode:

Metric | Windows | Linux | Notes
------ | ------- | ----- | -----
Collections | x  | x | Track how long it takes to collect statistics from specified machines
Interface Statistics | x | x | collect interface statistics such as packets and bytes, names, instances, and port speed
Microsoft EventLogs | x | - | System, Application, and Security Logs
Netstat | x | x | Netstat details including process ID to correlate back to process details
Processes Running | x | x | Process IDs, sha256 hashes (local machine only), process names, command lines, and CPU per process, physical and virtual memory per process
Storage | x | x | Partitions and available storage
System Vitals | x | x | CPU Utilization, Free Physical Memory, Free Virtual Memory, Running Processes count
User Identity | x | - | Using Microsoft Eventlog data, associate a user's IP and MAC addresses back to login names

### Software Prerequisites

IPFIXify on Microsoft Windows requires the Visual Studio 2012 Redistributables. They can be downloaded directly from Microsoft's website [here](http://www.microsoft.com/en-us/download/details.aspx?id=30679#). If the software package is not installed, then a popup error will appear stating "msvcr110.dll is missing."

### ipfixify.cfg Requirements

The minimum options required for System Metrics Mode are:

* collector
* credentials
* member

In System Metrics mode, users can enable or disable the types of data to collect with various options in the ipfixify.cfg file. For more information on ipfixify.cfg, [click here](https://github.com/plixer/ipfixify/wiki/ipfixify.cfg).

### Option Templates

The following option templates are exported by IPFIXify in this mode:

* *RFC 5610* 
  - privateenterprisenumber(346)\<unsigned32\>{scope}
  - informationelementid(303)\<unsigned16\>{scope}
  - informationelementdatatype(339)\<unsigned8\>
  - informationelementdescription(340)\<string\>
  - informationelementname(341)\<string\>
  - informationelementrangebegin(342)\<unsigned64\>
  - informationelementrangeend(343)\<unsigned64\>
  - informationelementsemantics(344)\<unsigned8\>
  - informationelementunits(345)\<unsigned16\>
* *Login States*
  - ipfixifyloginstate(13745/3023)\<unsigned8\>{scope}
  - ipfixifyloginstatename(13745/3026)\<string\>
* *Login Types*
  - ipfixifylogintype(13745/3024)\<unsigned8\>{scope}
  - ipfixifylogintypename(13745/3027)\<string\>
* *Netstat States*
  - ipfixifynetstatstate(13745/3022)\<unsigned8\>{scope}
  - ipfixifynetstatstatename(13745/3028)\<string\>
* *Endpoint Interfaces*
  - ipfixifymachineID(13745/3030)\<string\>{scope}
  - ingressinterface(10)\<unsigned32\>
  - interfacename(82)\<string\>{scope}
  - ipfixifyifspeed(13745/3029)\<unsigned64\>
* *Endpoint Identity*
  - exporteripv4address(130)\<ipv4Address\>
  - originalexporteripv4address(403)\<ipv4Address\>
  - ipfixifymachineID(13745/3030)\<string\>{scope}
  - ipfixifymachinename(13745/3002)\<string\>
  - ipfixifyosname(13745/3031)\<string\>
  - ipfixifyosversion(13745/3032)\<string\>
  - ipfixifysystemmanufacturer(13745/3033)\<string\>
  - ipfixifysystemtype(13745/3034)\<string\>
  - ipfixifylatitude(13745/3035)\<string\>
  - ipfixifylongitude(13745/3036)\<string\>

### General Operations

IPFIXify will maintain several internal caches to accommodate the desired data to collect. Additionally, through the [ipfixify.cfg](https://github.com/plixer/ipfixify/wiki/ipfixify.cfg) tuning can be performed to collect from more than one system at a time.

Depending on requirements, the agent can be deployed on each workstation or deployed one a server and collect from members remotely. The caveat is remotely gathering data can only be done from systems of the same platform where IPFIXify is deployed (i.e. a Windows Agent can only collect from Windows Members, and a Linux Agent can only collect from Linux Members).

When locally collecting data or remotely connecting to a workstation, the credentials used must be able to access the desired data. Credentials must first be applied to the ipfixify.cfg file by executing the following:

`ipfixify.exe --credentials=path/ipfixify.cfg`

##### Collecting User Identity Events

Microsoft Windows' Auditing Engine can log both logon and logoff user events. IPFIXify interprets these events and exports flows that correlate user activity to IP address.

To enable this functionality, users can modify the default domain policy on the domain controller and enable the `Audit Logoff` and `Audit Logon` policies in the Group Policy Management Editor.

The Audit Policies can be found in `Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies > Logon/Logout`

The advanced audit policies require that another group policy override setting is enabled under `Computer Configuration > Policies > Windows Settings > Local Policies > Security Options > Audit: Force audit policy subcategory settings > Define this policy setting and set to Enable`.

##### Permissions

IPFIXify will collect different statistics from different areas of the endpoint's operating system. Therefore, the user account used must be provisioned with the proper OS permissions.

The following lists are minimum permissions requirements to collect data from an endpoint:

###### Microsoft Windows

* Domain User (or User)
* full file system control of the directory IPFIXify will reside
* Read only to WMI Statistics (Note: only required if collecting statistics, not required for usernameonly mode)
* user in the "BUILTIN\Event Log Readers" group policy (for EventLog or user identity collection)

If the user wishes to remotely collect netstat details, then <a href="https://technet.microsoft.com/en-us/sysinternals/psexec.aspx" target="_blank">PsExec.exe</a> is required. Be sure the execute it manually to review and accept or decline the end user license agreement.

netstat details collected locally to the IPFIXify.exe agent do not require PsExec.exe

###### Linux

* Remote access via SSH
* read access to the following directories
  * /etc
  * /proc
  * /sys/class/net
  * /sys/devices
* execute privileges the following commands
  * /bin/cat
  * /bin/df
  * /bin/grep
  * /bin/hostname
  * /bin/ls
  * _/bin/netstat_
  * _/bin/ps_
  * /bin/uname
  * /sbin/ip
  * /usr/bin/free

_NOTE: netstat and ps require sudo or root equivalent permissions to see all details_

##### Use a specific interface

Users may want to send requests for data out a specific interface. By default, IPFIXify picks an interface to use. To override this function, pass the `--sourceip IP_OF_INTERFACE_TO_USE` on the command line with the other specified options.

`ipfixify.exe --sysmetrics --config=path/ipfixify.cfg --sourceip=10.1.2.5`

### Collecting User Identity Only

A common usage for IPFIXify is to collect user identity. When operating in this mode, IPFIXify will collect events and determine user name, IP address, and/or MAC address associations. Other data such as system vitals, event logs, netstat, and per process data are disabled.

To enable user identity only mode, first complete the steps as [outlined above](#collecting-user-identity-events) to verify IPFIXify can properly communicate to the servers with user events.

Then, modify the [ipfixify.cfg](https://github.com/plixer/ipfixify/wiki/ipfixify.cfg) configuration file and turn off all options except `usernameOnly`. For example:

```
[options]
collector=10.1.4.66:2005
credentials=
testinterval=60
pingtimeout=2
pollthreads=3
;vitals=yes
;storageAvailability=yes
;eventlogs=yes
usernamesOnly=yes
pollTimeOut=600
;processLists=yes
;processListsCPU=yes
;netstatDetails=yes
;ifStatistics=yes
member=192.168.5.1
member=192.168.70.2
member=192.168.250.223
```

When locally or remotely connecting to a workstation, the credentials used must be able to access the desired data. Credentials must first be applied to the ipfixify.cfg file by executing the following:

`ipfixify.exe --credentials=path/ipfixify.cfg`

The permtest can be used to verify permissions. Once confirmed, IPFIXify can run in normal operations as a command line utility or a service/daemon. Instructions to complete these tasks are [outlined above](#testing-permissions).

### Troubleshooting

There are some built in utilities to IPFIXify to troubleshoot common issues such as permissions and slowness.

##### Testing Permissions

The `permtest` command verifies permissions and credentials specified in the ipfixify.cfg. The following command line example demonstrates how to test permissions:

`ipfixify.exe --sysmetrics --config=path/ipfixify.cfg --permtest ip.addr.to.test`

Once permissions have been verified, IPFIXify is ready for normal system metrics operations.

`ipfixify.exe --sysmetrics --config=path/ipfixify.cfg`

Flows are then added to the internal flow caches of IPFIXify. The IPFIX datagrams are sent when the cache is expired. The IPFIX Collector utilizes the Data Templates sent and extracts each Flow from the IPFIX datagram accordingly.

The options `--verbose` and `--debug` can be used to monitor live data as it is received. These options should not be used when deploying IPFIXify as a [service/daemon](https://github.com/plixer/ipfixify/wiki/Command-Line-Options).

##### Profiling all Members

Depending on where members are physically located, latency could prolong the total poll time and IPFIXify may terminate polling if it exceeds the pollTimeOut.

Users can run the profiling tool using the `--profile` flag to test each member and provide statistical feedback.

```
./ipfixify.exe --sysmetrics --profile --config ./ipfixify.cfg \
     [--psexec path\to\psexec.exe] [--last <records>] [--member <IP>]
```

`--psexec` is optional and only required if netstat data is being collected.

`--last` is optional and use to test the number of records specified (e.g. 500). If omitted, the default behavior is the number of records since the last completed poll in normal operations.

`--member` is optional and useful when profiling a specified IP address. The default is to profile all members listed in the ipfixify.cfg file.

```
./ipfixify.exe --sysmetrics --profile --config ./ipfixify.cfg \
     --psexec d:\scrutinizer\ipfixify\PsExec.exe

IPFIXify (TM) v16.5.10
[Tue May 10 15:19:34 2016]
Copyright (C) 2012 - 2016 Plixer International, Inc. MIT License
Visit https://github.com/plixer/ipfixify for wiki and source
Business Aware, Network Secure (TM)
Need an IPFIX Collector? Download Scrutinizer at http://www.plixer.com

+ profiling 10.1.5.1 ... Done!
+ profiling 10.1.70.1 ... Done!
+ profiling 10.1.70.2 ... Done!
+ profiling 10.9.9.99 ... Done!
+ profiling 10.1.250.223 ... Done!

Member          Status  Err #  1st Rec     Events    /Sec    Time
-----------------------------------------------------------------------------
10.1.5.1        OK      0      385013867   250       54.09   04s
10.1.250.223    OK      0      72692642    2         5.25    00s
10.1.70.2       OK      0      27230641    1         2.33    00s
10.1.70.1       No Data 0      -           -         -       00s
10.9.9.99       No Data 0      -           -         -       00s
-----------------------------------------------------------------------------

Error Legend: $VAR1 = [];
```

Errors and recommendations for configuration optimizations are provided in the Error Legend.

##### EventLog Record Sampling

Sampling is used to show the structure of a Microsoft Eventlog that IPFIXify will use to parse user identity details. This view allows developers to compare the output to what IPFIXify is referencing for user data as outlined in parse.pm.

The command line options are as follows:

`ipfixify.exe --sysmetrics --config PATH/TO/IPFIXIFY.CFG --sample IP_OF_MEMBER [--record RECORDNUMBER]`

If `--record` is omitted, then the last SECURITY record number is used.

`IP_OF_MEMBER` refers to the IP Address of the system that collects the eventlogs that IPFIXify will poll.

```
./ipfixify.exe --sysmetrics --config .\ipfixify.cfg --sample 10.1.5.1

IPFIXify (TM) v16.5.11
[Wed May 11 13:23:03 2016]
Copyright (C) 2012 - 2016 Plixer International, Inc. MIT License
Visit https://github.com/plixer/ipfixify for wiki and source
Business Aware, Network Secure (TM)
Need an IPFIX Collector? Download Scrutinizer at http://www.plixer.com

$VAR1 = {
  'computer' => 'ABC.XYZ.local',
  'event_id' => '4634',
  'level' => '0',
  'logname' => 'SECURITY',
  'message' => 'An account was logged off.' 
  'record_id' => '385213436',
  'source' => 'Microsoft-Windows-Security-Auditing',
  'task' => '12545',
  'time_created' => '2016-05-11T17:26:37.681216500Z',
  'user_meta' => [
    '0 : 4634',
    '1 : 1',
    '2 : Security ID',
    '3 : S-1-5-21-1756498717-1359095230-3804358263-6106',
    '4 : Account Name',
    '5 : ABCHDHSQW',
    '6 : Account Domain',
    '7 : XYZ',
    '8 : Logon ID',
    '9 : 0x19a2e7686',
    '10 : Logon Type',
    '11 : 3',
    '12 : This event is generated when a logon session is destroyed.'
  ]
};
```
##### Slow Active Directory Servers

Sometimes Active Directory Servers are slow to respond whether it's latency due to the network or resource saturation. If profiling results show a low number of events processed per seconds, `chunking` can ask for smaller bite sizes of data at a time.

To enable `chunking`, modify the [ipfixify.cfg](https://github.com/plixer/ipfixify/wiki/ipfixify.cfg) configuration file and add `chunking=1000`.

The 1000 specifies the number of events to retrieve. This number can be raised or lowered as desired.

### Example configuration

Reference examples/SysMetrics/ for a step by step instructions on how to run IPFIXify in System Metrics Mode.