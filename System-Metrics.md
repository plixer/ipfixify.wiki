System Metrics mode collects various metrics from one or more Microsoft Windows or Linux machines and sends IPFIX flows to the configured IPFIX Collectors.

Currently, the following data is configurable to collect in System Metrics Mode:

Metric | Windows | Linux | Notes
------ | ------- | ----- | -----
Microsoft EventLogs | x | - | System, Application, and Security Logs
System Vitals | x | x | CPU Utilization, Free Physical Memory, Free Virtual Memory, Running Processes count
Storage | x | x | Partitions and available storage
Collections | x  | x | Track how long it takes to collect statistics from specified machines
Processes Running | x | x | Process IDs, sha256 hashes (local machine only), process names, command lines, and CPU per process, physical and virtual memory per process
Netstat | x | x | Netstat details including process ID to correlate back to process details
User Identity | x | - | Using Microsoft Eventlog data, associate a user's IP and MAC addresses back to login names
Interface Statistics | x | x | collect interface statistics such as packets and bytes, names, instances, and port speed

### ipfixify.cfg Requirements

The minimum options required for Syslog Receiver Mode are:

* collector
* credentials
* member

In System Metrics mode, users can enable or disable the types of data to collect.

For more information on ipfixify.cfg, [click here](https://github.com/plixer/ipfixify/wiki/ipfixify.cfg).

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
* *RFC 3164 (Facility)*
  - syslogfacility(13745/5024)\<unsigned32\>{scope}
  - syslogfacilityname(13745/5028)\<string\>{scope}
* *RFC 3164 (Severity)*
  - syslogseverity(13745/5023)\<unsigned32\>{scope}
  - syslogseverityname(13745/5027)\<string\>{scope}

### Converting Syslog to IPFIX

When a syslog is received, the raw message is passed to the IPFIXify parser.

```
Feb  5 13:46:50 10.1.1.251 id=firewall sn=0017C5E023B8 time="2016-02-05 13:47:11" fw=64.140.243.133 pri=5 c=0 m=1197 msg="Nat Mapping" sess=None n=61425206 src=10.1.9.1:60777:X0 dst=192.168.192.60:53:X1:somewhere.over.rainbow note="Source: 10.1.87.13, 38586, Destination: 192.168.192.60, 53, Protocol: 17"
```

The parser then breaks each syslog up into flows using these IPFIX Elements:

- syslogmessage(13745/5020)\<unsigned32\>
- syslogrcvtime(13745/5021)\<unsigned32\>
- syslogpriority(13745/5022)\<unsigned16\>
- sourceipv4address(8)\<ipv4address\>
- syslogseverity(13745/5023)\<unsigned16\>
- syslogfacility(13745/5024)\<unsigned16\>
- syslogprocessname(13745/5025)\<unsigned32\>
- syslogprocessid(13745/5026)\<unsigned16\>
- ipfixifymessagecount(13745/5223)\<unsigned64\>

Flows are then added to the internal flow cache of IPFIXify in which is sent out as IPFIX datagrams when the cache is expired. The IPFIX Collector utilizes the above Data Template and extracts each Flow from the IPFIX datagram.

### Examples

###### Command Line

Executing a compiled binary of IPFIXify:

`ipfixify.exe --config=path/ipfixify.cfg --syslog 10.1.5.36:514`
   
Executing a uncompiled binary of IPFIXify:

`perl ipfixify.pl --config=path/ipfixify.cfg --syslog 10.1.5.36:514`

In these examples, 10.1.5.36 represents the system where IPFIXify resides. 514 is the UDP port where IPFIXify will listen for incoming syslogs.

The options `--verbose` and `--debug` can be used to monitor live data as it is received. These options should not be used when deploying IPFIXify as a service/daemon.

###### Example configuration

Reference examples/Syslogs/ for a step by step instructions on how to run IPFIXify in Syslog Receiver Mode.