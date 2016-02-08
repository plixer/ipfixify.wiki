Honeynet Logging mode tracks changes as they are appended to the honeynet log file, converts the data to IPFIX Flows, and sends them to the specified IPFIX Collector(s).

### ipfixify.cfg Requirements

The minimum options required for Honeynet Mode are:

tbd

For more information on ipfixify.cfg, [click here](https://github.com/plixer/ipfixify/wiki/ipfixify.cfg).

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

sasa


### Examples

###### Command Line

Executing a compiled binary of IPFIXify:

`./ipfixify.exe --file /var/log/httpd/access.log --config=path/ipfixify.cfg`

Executing a uncompiled binary of IPFIXify:

`perl ipfixify.pl --file /var/log/httpd/access.log --config=path/ipfixify.cfg`

The above examples are watching the log file `/var/log/httpd/access.log` for new entries. As IPFIXify detects new data appended to the file, it converts it to IPFIX and sends it to the IPFIX Collectors specified in the ipfixify.cfg file.

The options `--verbose` and `--debug` can be used to monitor live data as it is received. These options should not be used when deploying IPFIXify as a service/daemon.

###### Example Configuration

Reference examples/HoneyNet/ for a step by step instructions on how to run IPFIXify in Honeynet Mode.