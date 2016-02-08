Honeynet Logging mode tracks changes as they are appended to the honeynet log file, converts the data to IPFIX Flows, and sends them to the specified IPFIX Collector(s).

### ipfixify.cfg Requirements

This mode does not require a ipfixify.cfg.

### Option Templates

The following option template is exported by IPFIXify in this mode:

* *RFC 5610*
  - privateenterprisenumber(346)<unsigned32>{scope}
  - informationelementid(303)<unsigned16>{scope}
  - informationelementdatatype(339)<unsigned8>
  - informationelementdescription(340)<string>
  - informationelementname(341)<string>
  - informationelementrangebegin(342)<unsigned64>
  - informationelementrangeend(343)<unsigned64>
  - informationelementsemantics(344)<unsigned8>
  - informationelementunits(345)<unsigned16>

### Setting Up Honeynet mode

This mode has been designed to work with <a href="https://github.com/provos/honeyd/tree/master/honeyd" target="_blank">Honeyd Version 1.5c</a>. Please refer to the documentation to set up and implement Honeyd.

IPFIXify will provide the following IPFIX Flow Data from Honeynet mode:

- exporteripv4address(130)\<ipv4Address\>
- originalexporteripv4address(403)\<ipv4Address\>
- sourcetransportport(7)\<unsigned16\>
- connectionstate(13745/5340)\<unsigned8\>
- sourceipv4address(8)\<ipv4Address\>
- destinationtransportport(11)\<unsigned16\>
- ipfixifymessage(13745/3005)\<string\>
- protocolidentifier(4)\<unsigned8\>
- destinationipv4address(12)\<ipv4Address\>
- tcpcontrolbits(6)\<unsigned8\>
- flowstartmilliseconds(152)\<unsigned64\>
- octetdeltacount(1)\<unsigned64\>
- octetdeltacount_rev(29305/1)\<unsigned64\>

Additionally, any alarms generated will be sent to the specified syslog server.

### Examples

###### Command Line

Executing a compiled binary of IPFIXify:

`./ipfixify.exe --honeynet 192.168.2.28:2002 --sendto 192.168.2.28:514 --file /home/honeynet/connect.log`

Executing a uncompiled binary of IPFIXify:

`perl ipfixify.pl --honeynet 192.168.2.28:2002 --sendto 192.168.2.28:514 --file /home/honeynet/connect.log`

The above example will send honeynet related flow data to the IPFIX Collector 192.168.2.28 on UDP Port 2002 and syslog alerts to 192.168.2.28 UDP Port 514. As IPFIXify detects new data appended to the connect.log, it converts it to IPFIX and sends it to the IPFIX Collector.

The options `--verbose` and `--debug` can be used to monitor live data as it is received. These options should not be used when deploying IPFIXify as a service/daemon.

###### Example Configuration

Reference examples/Honeynet/ for a step by step instructions on how to run IPFIXify in Honeynet Mode.