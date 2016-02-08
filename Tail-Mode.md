Tail mode tracks changes as they are appended to one or more text files, converts the data to IPFIX Flows, and sends them to the specified IPFIX Collector(s).

### ipfixify.cfg Requirements

The minimum options required for Tail Mode are:

* collector
* column
* delimiter
* originator _(1)_

_(1)_ Typically logs contain a source IP address. Depending on the nature of the data, the originator column may be required to identify which element can be associated with the source address.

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

### Setting Up Tail Mode

The agent's minimum requirement is read permissions to the file(s) on the file system. The most difficult step is understanding what elements and delimiter to use.

For example an Apache access log will have a different delimiter and IPFIX elements then a Microsoft Exchange Message Tracking Log entry.

However, the log entry may not have any reasonable means to delimit the entry, or to redefine the log format to a more suitable format. In these cases, an [alternative mode](https://github.com/plixer/ipfixify/wiki/What-can-I-do-with-IPFIXify%3F) may be more appropriate.

###### Wildcards

Sometimes, log files are dynamically rolled based on a date/time stamp or numeric order in the file name itself. IPFIXify can watch for new files or multiple files by using a wildcard in the `--file` option (see examples below).

### Examples

###### Command Line

Executing a compiled binary of IPFIXify:

`./ipfixify.exe --file /var/log/httpd/access.log --config=path/ipfixify.cfg`

Executing a uncompiled binary of IPFIXify:

`perl ipfixify.pl --file /var/log/httpd/access.log --config=path/ipfixify.cfg`

The above examples are watching the log file `/var/log/httpd/access.log` for new entries. As IPFIXify detects new data appended to the file, it converts it to IPFIX and sends it to the IPFIX Collectors specified in the ipfixify.cfg file.

Executing a compiled binary of IPFIXify using wildcards:

`ipfixify.exe --file=/home/dragon/dragon.lo* --config=path/ipfixify.cfg --verbose`

In the above example, IPFIXify is monitoring any file that matches `dragon.lo*`. If new entries are found in any file matching that wildcard, they are converted to IPFIX and sent to the IPFIX Collectors specified in the ipfixify.cfg file.

The options `--verbose` and `--debug` can be used to monitor live data as it is received. These options should not be used when deploying IPFIXify as a service/daemon.

###### Example Configuration

Reference examples/Apache/ for a step by step instructions on how to run IPFIXify in Tail Mode.