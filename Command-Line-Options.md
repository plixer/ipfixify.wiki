## Command Line Options available

`./ipfixify.exe --install [auto] --name="svcname" [--config=path/ipfixify.cfg] [--file=[path/tofile] || --syslog [IP:PORT] || -sysmetrics || -stream [IP:PORT] || -honeynet [IP:PORT] ]`

these options will allow you to add IPFIXify as a service. All 4 parameters are required.

`./ipfixify.exe --install [auto] --name="svcname" [--config=path/ipfixify.cfg] [mode options]`

### OPTIONS

###### --config=path/ipfixify.cfg

this parameter specifies the location of the configuration file. If not specified, then ipfixify looks for ipfixify.cfg in the current directory.

###### --credentials=path/ipfixify.cfg

if using System Metrics for multiple hosts, this command allows you to embed an encrypted username and password capable of accessing a remote system. The permtest option can be used to test permissions (see below)

###### --debug

outputs a lot of information on the processes of IPFIXify. Very useful if making your own plugins to see how data is being converted to IPFIX flows.

###### --import [COLLECTOR_IP_ADDR:DB_PORT]

imports reports and other required information to use the desired plugin. helpful when sharing your plugin with other users. *This is a [scrutinizer](https://github.com/plixer/ipfixify/wiki/Compatible-Collectors) only function*

###### --permtest

`./ipfixify.exe --config ./ipfixify-sysmetrics.cfg --sysmetrics --psexec ./Psexec.exe --permtest 10.1.5.1`

Used for sysmetrics mode. It allows you to test the permissions needed for sysmetrics to gather data from the specified host (i.e. 10.1.5.1)

###### --test | --t

tests the configuration file for errors. No flows will be sent with this option.

###### --verbose

outputs additional information while IPFIXify is running.

### MODES

###### --file=[path/to/file_to_track]

`./ipfixify.exe --file /var/log/message --config ./filefollow.cfg`

specifies a text file to track for changes. Requires the `--config` parameter.

###### --honeynet [FLOWCOLLECTOR_IP_ADDR:UDP_PORT]

`./ipfixify.exe --honeynet 192.168.2.28:2002 --sendto 192.168.2.28:514 --file /home/honeynet/connect.log &`

starts honeynet logging mode. Reads the honeynet logs and streams alerts and flows to a IPFIX Collector.

###### --syslog [LOCAL_IP_ADDR:UDP_PORT]

`./ipfixify.exe --syslog 192.168.2.28:514 --config ./syslog.cfg`

makes IPFIXify a Syslog Listener. Currently only UDP is supported.

###### --sysmetrics [--psexec path/to/psexec.exe]

`./ipfixify.exe --config ./ipfixify-sysmetrics.cfg --sysmetrics --psexec ./PsExec.exe`

Use sysmetrics mode. Requires the --config option. --psexec is only required if the netstatsdetails option in the config file is enabled for remote Windows machines. 

### More Details

For more information on the various modes, [click here](https://github.com/plixer/ipfixify/wiki/What-can-I-do-with-IPFIXify%3F).