#### What should I know before I get started?

A firm understanding of PENs, templates, elements, flows, option templates, and data templates will be required to take full advantage of IPFIXify.

For more information on the IPFIX Protocol, visit <a href="https://en.wikipedia.org/wiki/IP_Flow_Information_Export" target="_blank">here</a>.

It is highly recommended that if you decide to build your own configurations, that you acquire a PEN (Private Enterprise Number). The application can be found at <a href="http://pen.iana.org/pen/PenApplication.page" target="_blank">here</a>.

After embarking on your crash course in IPFIX, getting started requires 3 components.

#### The Agent

The Agent is this repo. It interprets the configuration file, determines how to ingest data, converts it to IPFIX, and exports the data to the IPFIX Collector.

#### Configuration File

Although the configuration file can have any name, ipfixify.cfg is traditionally used. Depending on the mode in which the agent will run, there may be different options available. The example/ directory contains different configurations for different modes.

There are some basic elements such as where to send the data (i.e. IPFIX Collector(s)), mode options, and what elements will be used to represent the data.

The configuration file is referenced via the agent's [--config option](https://github.com/plixer/ipfixify/wiki/Command-Line-Options).

#### The Collector

There are many [IPFIX Collectors](https://github.com/plixer/ipfixify/wiki/Compatible-Collectors) on the market ranging in size and capacity. The collector will receive the flows and store them so meaningful analysis can be done.