#### What should I know before I get started?

A firm understanding of PENs, templates, elements, flows, option templates, and data templates will be required to take full advantage of IPFIXify. For more information on the IPFIX Protocol, visit <a href="https://en.wikipedia.org/wiki/IP_Flow_Information_Export" target="_blank">here</a>.

It is highly recommended that if custom configurations are used, that developers acquire a PEN (Private Enterprise Number). The application can be found <a href="http://pen.iana.org/pen/PenApplication.page" target="_blank">here</a>.

#### IPFIXify in a Nutshell

![IPFIXify](https://www.plixer.com/images/ipfixify_sm.JPG)

#### Data Source (Syslogs, Windows EventLogs, Log Files, etc)

IPFIXify is capable of interpreting different types machine data. For more information on the kinds of data IPFIXify can interpret, [click here](https://github.com/plixer/ipfixify/wiki/What-can-I-do-with-IPFIXify%3F).

#### The Agent (IPFIXify)

The Agent is this repo. It interprets the configuration file, determines how to ingest data, converts it to IPFIX, and exports the data to the IPFIX Collector.

#### Configuration File (used by IPFIXify)

Although the configuration file can have any name, ipfixify.cfg is traditionally used. Depending on the mode in which the agent will run, there may be different options available. The [example/](https://github.com/plixer/ipfixify/wiki/Examples-Directory) directory contains different configurations for different modes.

There are some basic elements such as where to send the data (i.e. IPFIX Collector), [mode options](https://github.com/plixer/ipfixify/wiki/What-can-I-do-with-IPFIXify%3F), and what elements will be used to represent the data.

The configuration file is referenced via the agent's [--config option](https://github.com/plixer/ipfixify/wiki/Command-Line-Options).

#### The Collector (IPFIX Collector)

There are many [IPFIX Collectors](https://github.com/plixer/ipfixify/wiki/Compatible-Collectors) on the market ranging in size and capacity. The collector will receive the flows and store them so meaningful analysis can be done.