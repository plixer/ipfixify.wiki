In most modes, a configuration file is required to define how IPFIXify should behave. The configuration file can be any name and does not have to reside in the same directory as the agent.

the only mode that does not require a configuration file is [Data Streaming](https://github.com/plixer/ipfixify/wiki/Data-Streaming).

### Configuration File Format

The configuration file is in an INI format where each option is in an name value pair. Many of the [examples/](https://github.com/plixer/ipfixify/wiki/Examples-Directory) provided contains comments to explain the option's purpose.

a typical configuration file has all options within the `[option]` section.

```
[options]
collector=10.1.5.4:2055
other_option=...
column=...
column=...
```

Any line that begins with a `;` is considered a comment and is ignored.

### Currently Support Options

The following options are currently supported and are listed in alphabetical order. There is no required order of options in the configuration file.

Option | Mode | Description
------ | ---- | -----------
collector | All | The IP Address/Hostname and port of the IPFIX Collector(s). Multiple collectors can be specified on additional lines collector=10.1.4.19:4739
column | All | Defines the IPFIX column information in CSV format. If a field doesn't apply to the element, simply pass "". format is `"PEN", "ElementID", "Length", "Name", "Desc", "DataType", "Semantics", "Units", "RangeBegin", "RangeEnd"`. Each column is defined on a new line
credentials | SysMetrics | When accessing remote machines, use the supplied credentials. This is encoded. Execute the ` ipfixify.exe --credentials=[PATH/TO/CFG]` to encode a username and password into the configuration file.
delimiter | TailMode | Define how the data is delimited in the file. use SPACE and TAB for those special cases. Use `\|` to represent a PIPE. QUOTEDCSV for some CSV types. Otherwise define the literal delimiter. `delimiter=TAB`, `delimiter=,`
eventlogs | SysMetrics | If true value, then System, Security, and Application Eventlogs are collected. To disable, comment out or exclude this option.
ifStatistics | SysMetrics | If true, collects interface statistics such as bytes rx/tx, name, speed, and more. To disable, comment out or exclude this option.
netstatDetails | SysMetrics | If true, then netstat details are collected. To disable, comment out or exclude this option.
originator | Most | IPFIXify wants to report the source (IP or Host) that generated the flows. If its determined not to be a local machine that flows represent, then use the following field to identify where to get that information. If there is no column to represent a flow, leave this option present, but blank (i.e. `originator=`)
pingtimeout | SysMetrics | The number of seconds to try and ping a host during the process of verifying a member is reachable. If 0 is used, then the ping test is ignored.
pollingthreads | SysMetrics | The number of threads to gather data from the members who responded. For a small list of members, use a small number (e.g. 1 - 3). The more threads used, the more memory will be consumed by IPFIXify.
processLists | SysMetrics | If true, then collect running processes details. To disable, comment out or exclude this option.
processListsCPU | SysMetrics | If true, then CPU per process data is collected. This option requires processLists. To disable, comment out or exclude this option.
storageAvailability | SysMetrics | If true, then disk availability is collected. To disable, comment out or exclude this option.
usernameonly | SysMetrics | usernamesOnly is used in conjunction with the eventlogs option. To collect just usernames, enable this option with a true value and disable `eventlogs`. If both `usernameonly` and `eventlogs` are true, username identity and event logs will be exported. To disable, comment out or exclude this option.
testinterval | SysMetrics | Number of minutes between ping and connectivity tests of members. The default is 60 minutes
vitals | SysMetrics | If true, then CPU, Memory, and Number of processes running is collected. To disable, comment out or exclude this option.

### More Examples

For further reference, the [examples/](https://github.com/plixer/ipfixify/wiki/Examples-Directory) directory contains configuration files for different IPFIXify usage.