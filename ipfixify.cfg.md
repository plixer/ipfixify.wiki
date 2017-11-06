In most modes, a configuration file is required to define how IPFIXify should behave. The configuration file can be any name and does not have to reside in the same directory as the agent.

[Data Streaming](https://github.com/plixer/ipfixify/wiki/Data-Streaming) and [Honeynet Logging](https://github.com/plixer/ipfixify/wiki/Honeynet-Logging) do not require a configuration file.

### Configuration File Format

The configuration file is a INI file where each option is a name/value pair. A typical configuration file has all options within the `[option]` section.

```
[options]
; I'm a comment
collector=10.1.5.4:2055
other_option=...
column=...
column=...
```

Any line that begins with a `;` is considered a comment. All comment lines are ignored.

### Currently Support Options

The following options list below in alphabetical order are currently supported. There is no required order in the configuration file.

Option | Mode | Description
------ | ---- | -----------
chunking | SysMetrics | When Active Directory Servers are very busy or slow to respond, chunking can grab chunks of eventlogs to parse when collecting eventlogs or username data.
collector | All | The IP Address and port of the IPFIX Collector(s). Multiple collectors can be specified on additional lines collector=10.1.4.19:4739. It is recommended to using a <a href="https://www.plixer.com/Product/purchase-option/replicator.html">Replicator</a> if multiple collectors are specified.
column | All | Defines the IPFIX column information in CSV format. If a field doesn't apply to the element, simply pass "". format is `"PEN", "ElementID", "Length", "Name", "Desc", "DataType", "Semantics", "Units", "RangeBegin", "RangeEnd"`. Each column is defined on a new line. Order matters. Flow data must be parsed in the same order as the columns.
credentials | SysMetrics | When accessing remote machines, use the encoded credentials. Execute `ipfixify.exe --credentials=[PATH/TO/CFG]` to encode a username and password into the configuration file.
delimiter | TailMode | Define how data is delimited in the source file. Use SPACE and TAB for those special cases. Use `\|` to represent a PIPE. QUOTEDCSV for some CSV types. Otherwise define the literal delimiter. `delimiter=TAB` or `delimiter=,`
eventlogs | SysMetrics | If true, then System, Security, and Application Eventlogs are collected. To disable, comment out or exclude this option. If usernamesOnly is enabled, then Security EventLogs are the only exported.
ifStatistics | SysMetrics | If true, interface statistics such as bytes rx/tx, name, and speed are collected. To disable, comment out or exclude this option.
netstatDetails | SysMetrics | If true, then netstat details are collected. To disable, comment out or exclude this option.
originator | TailMode | IPFIXify wants to report the source (IP or Host) that generated the flows. If its determined not to be a local machine that the flows represent, use the following field to identify where to get that information (e.g. sourceipv4address). If there is no column to represent a flow, then leave this option present but blank (i.e. `originator=`)
pingtimeout | SysMetrics | The number of seconds to try and ping a host during the process of verifying a member is reachable. If 0 is used, then the ping test is ignored.
pollingthreads | SysMetrics | The number of threads to gather data from the members who respond. For a small list of members, use a small number (e.g. 1 - 3). The more threads used, the more memory will be consumed by IPFIXify.
processLists | SysMetrics | If true, then collect running processes. To disable, comment out or exclude this option.
processListsCPU | SysMetrics | If true, then CPU per process data is collected. This option requires processLists. To disable, comment out or exclude this option.
storageAvailability | SysMetrics | If true, then disk availability is collected. To disable, comment out or exclude this option.
usernamesonly | SysMetrics | usernamesOnly is used in conjunction with the eventlogs option. To collect just usernames, enable this option with a true value and disable `eventlogs`. If both `usernameonly` and `eventlogs` are true, username identity and Security Eventlogs will be exported. To disable, comment out or exclude this option.
testinterval | SysMetrics | Number of minutes between ping and connectivity tests of members. The default is 60 minutes
vitals | SysMetrics | If true, then CPU, Memory, and Number of processes running is collected. To disable, comment out or exclude this option.

### More Examples

For further reference, the [examples/](https://github.com/plixer/ipfixify/wiki/Examples-Directory) directory contains configuration files for different IPFIXify usage.