IPFIXify does not have to be compiled into binary format to be usable. It can be executed using the perl interpreter using the supported [command line options](https://github.com/plixer/ipfixify/wiki/Command-Line-Options). Generally, IPFIXify has been distributed in binary form with <a href="https://www.plixer.com/Scrutinizer-Netflow-Sflow/scrutinizer.html" target="_blank">Plixer's Scrutinizer Incident Response System</a>.

A Perl Packager will be required to compile IPFIXify. There are a number of Perl Packagers available. However, the supported packager is <a href="http://www.activestate.com/perl-dev-kit" target="_blank">ActiveStates Perl Development Kit</a>.

Included in the repository is a build.bat (for Microsoft Windows) and a build.sh (for Linux) to create the desired binary.

To run IPFIXify as a service/daemon on start-up, it is recommended to compile IPFIXify into a binary. The advantages of compiling is it makes IPFIXify portable as a single binary file.

### Prerequisite for Compiling

It is highly recommended that the agent functions properly using the `perl` interpreter before compiling a binary. This will work through initial issues such as required perl modules and dependencies. These modules are available on CPAN.

Next, installing <a href="http://www.activestate.com/activeperl" target="_blank">ActiveState</a> and <a href="http://www.activestate.com/perl-dev-kit" target="_blank">ActiveStates Perl Development Kit</a>. If ActiveState Perl is not the preferential distribution, creating a Virtual Machine for the build environment is recommended. ActiveStates' PDK will not work without ActiveState Perl.

### Compiling on Windows

- details to come

###### EventLogParser.dll

The repository includes a compiled EventLogParser.dll which has been tested on various Windows versions. However, a DLL can be compiled by following the steps below.

The DLL is responsible for connecting to a windows machine and retrieving Microsoft Eventlogs. Additional details on how this works can be found at app_src/EventLogParser/README

All the source files for this DLL can be found under the app_src/EventLogParser directory.

1. Open Visual Studio 2012
2. In Solution Configurations, make sure you’re building the release target.
3. Right click on EventLogParser project, select ‘Build'
4. The DLL will be compiled in the ‘Release’ directory

### Compiling on Linux

- details to come