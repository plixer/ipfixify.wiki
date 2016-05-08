Data Streaming is similar to Syslog Receiver Mode. However, there is no required ipfixify.cfg since everything is done from the command line. Received data is processed according to a built in cache, converts the data to IPFIX Flows, and sends them to the specified IPFIX Collector.

### ipfixify.cfg Requirements

This mode does not require an ipfixify.cfg file.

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

### Setting Up Stream Mode

The most common use is to stream data in conjunction with another collection mechanism. 

For example, an application collects SNMP for ifInOctets on the local interface. That same function can also send the data via a syslog to IPFIXify. IPFIXify will receive the stream and then send the data in IPFIX to the specified IPFIX Collector.

This is one mode where developers can extend functionality by providing an identifiable cache mode and template in the _lib/plixer/definitions.pm_ file.

```
when (11)
  {
    %cfg =
      (
        'columnCount' => 5,
        'id'          => 'NameValPair',
        'name'        => 'IPFIXify: Name/Value Pairs',
        'columns'     => '
          exporteripv4address(130)<ipv4Address>{xform:a2b_na}
          originalexporteripv4address(403)<ipv4Address>{xform:a2b_na}
          plixergenericname(13745/5102)<string>
          plixergenericvalue(13745/5103)<unsigned64>
          rollable(13745/5000)<unsigned8>{agg:max}',
      );
 }
```

In the above example, `11` is the _cache identifier_ which will be needed to implement streaming from the developers application. The _columnCount_ total must match the number of columns in the `columns` section. The `id` and `name` are internal references.

Then from the developer's application the following example perl code demonstrates how the outgoing message should be formatted:

```
$syslog = new Net::Syslog(
	Name       => 'IPFIXIFY',   # Must be set to IPFIXify
	Pid        => 11,           # the cache identifier
	Facility   => 'local0',     # set to this facility
	Priority   => '1',          # set to this priority
	SyslogPort => <IPFIXIFY STREAM UDP PORT>,
	SyslogHost => '<IPFIXIFY IP>',
);

$message = substr(
  'TEMPLATE:-:FIELDS:-:DELIMITED:-:AS:-:SUCH',
   value,
   for,
   each,
   field
);

$syslog->send($message);
```

### Examples

###### Command Line

Executing a compiled binary of IPFIXify:

`./ipfixify.exe --stream <IPFIXIFY_IP>:<LISTEN_PORT> --sendTo <IPFIX_COLLECTOR>:<PORT>`

Executing a uncompiled binary of IPFIXify:

`perl ipfixify.pl --stream <IPFIXIFY_IP>:<LISTEN_PORT> --sendTo <IPFIX_COLLECTOR>:<PORT>`

The options `--verbose` and `--debug` can be used to monitor live data as it is received. These options should not be used when deploying IPFIXify as a service/daemon.

###### Example Configuration

Reference examples/genericNameValue/ for a step by step instructions on how to run IPFIXify in Stream Mode.