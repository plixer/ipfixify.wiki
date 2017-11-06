This page contains a list of questions commonly asked by customers to the Plixer's Support Staff.

###### Does IPFIXify bind to a specific network interface?

> It depends on the mode. IPFIXify relies on the operating system to contact the requested member in [System Metrics](https://github.com/plixer/ipfixify/wiki/System-Metrics) mode. When acting as a receiver (e.g. in [data streaming mode](https://github.com/plixer/ipfixify/wiki/Data-Streaming) or [syslog receiver mode](https://github.com/plixer/ipfixify/wiki/Syslog-Receiver)), it binds to the IP address specified in the command line options.
>
> However, the `--sourceip=IP_OF_INTERFACE_TO_USE` can be used with the other command line options. This will utilizes that interface over the default behavior.

###### On Windows, I am getting a popup saying "msvcr110.dll is missing"

> IPFIXify on Microsoft Windows requires the Visual Studio 2012 Redistributables. They can be downloaded directly from Microsoft's website [here](http://www.microsoft.com/en-us/download/details.aspx?id=30679#).

###### When gathering user identity data with SysMetrics Mode, I'm getting a Windows Error

> Errors such as Error 5 indicate permissions issues with the current user specified in the [credentials parameter](https://github.com/plixer/ipfixify/wiki/System-Metrics). For a complete list of Microsoft Windows Errors, visit Microsoft's website [here](https://msdn.microsoft.com/en-us/library/windows/desktop/ms681382(v=vs.85).aspx).

###### How do I collect only user identity flows in SysMetrics Mode?

> The process to enable user identity only mode can be found [here](https://github.com/plixer/ipfixify/wiki/System-Metrics#collecting-user-identity-only).

###### In System Metrics Mode, can I collect metrics for Linux Servers from a Windows Box?

> Currently, an agent can only collect from servers of the same platform. For example: a windows agent can only collect data for Microsoft Windows Servers, and a Linux Agent can only collect data for Linux Servers.

###### Which Windows Events do you look at when gathering user identity?

> There are several events that identify user activity that may or may not be generated depending on the implementation of the environment. Therefore, the agent will requests different event IDs in a time sequenced order to gather user identity data. Currently, IPFIXify will examine event_id 4624, 4634, 4647, 6372, 6378, and 6379.

###### How do I see a verbose log of an individual Member?

> There is a debug option available that generates a verbose log when polling an individual member in [System Metrics Mode](https://github.com/plixer/ipfixify/wiki/System-Metrics). Below is an example of how to use this option:

`ipfixify.exe --syspoll <MEMBER_IP_ADDRESS> --config=path/ipfixify.cfg --verbose --debug`

> Replace `<MEMBER_IP_ADDRESS>` with the IP Address of the member. By including the optional parameter `--debug` more information will be included in the output.

###### IPFIXify is taking too long and timing out collecting username or event log data. How do I fix that?

> Sometimes Active Directory Servers are slow to respond whether it's latency due to the network or resource saturation. If profiling results show a low number of events processed per seconds, chunking can ask for smaller bite sizes of data at a time.
>
> To enable chunking, modify the ipfixify.cfg configuration file and add chunking=<NUMBER_OF_EVENTS>.
>
> Replace <NUMBER_OF_EVENTS> with the number of events to retrieve. 1000 is recommended to start. This number can be raised or lowered as desired.