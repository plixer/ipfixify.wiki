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
column | All | Defines the IPFIX column information in CSV format. If a field doesn't apply to the element, simply pass "". format is `"PEN","ElmentID","Length","Name","Desc","DataType","Semantics","Units","RangeBegin","RangeEnd"`. Each column is defined on a new line
originator | Most | IPFIXify wants to report the source (IP or Host) that generated the flows. If its deteremined not to be a local machine that flows represent, then use the following field to identify where to get that information. If there is no column to represent a flow, leave this option present, but blank (i.e. `originator=`)



### More Examples

For further reference, the [examples/](https://github.com/plixer/ipfixify/wiki/Examples-Directory) directory contains configuration files for different IPFIXify usage.