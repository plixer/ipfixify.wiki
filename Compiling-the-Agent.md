IPFIXify *does not* have to be compiled into binary format to be usable. It can be executed using the `perl` interpreter and the supported [command line options](https://github.com/plixer/ipfixify/wiki/Command-Line-Options). IPFIXify is currently distributed in binary form with <a href="https://www.plixer.com/Scrutinizer-Netflow-Sflow/scrutinizer.html" target="_blank">Plixer's Scrutinizer Incident Response System</a>.

A Perl Packager will be required to compile IPFIXify. There are several Perl Packagers available. However, the supported packager is <a href="http://www.activestate.com/perl-dev-kit" target="_blank">ActiveStates Perl Development Kit</a>.

Included in the repository is a `build.bat` (for Microsoft Windows) and a `build.sh` (for Linux) to create the desired binary.

To run IPFIXify as a service/daemon on start-up, IPFIXify must be compiled into a binary. The advantages of compiling IPFIXify is it is portable as a single binary file.

### Prerequisite for Compiling

It is recommended the agent functions properly using the `perl` interpreter before compiling a binary. This will work through initial requirements such as perl modules and dependencies. Currently, all perl modules are available on CPAN.

Next, installing <a href="http://www.activestate.com/activeperl" target="_blank">ActiveState</a> and <a href="http://www.activestate.com/perl-dev-kit" target="_blank">ActiveStates Perl Development Kit</a>. If ActiveState Perl is not the preferential distribution, create a Virtual Machine for the build environment is recommended. ActiveState's PDK will not work without ActiveState Perl.

### Compiling on Microsoft Windows

In addition to the prerequisites above, the following steps will create a Windows x64 executable:

1. Install the <a href="https://code.activestate.com/ppm/dmake/" target="_blank">dmake</a> package. 
2. Edit the `build.bat` and update any path statements to match the local repository directory.
3. From the main repository directory execute: `c:\repos\ipfixify> build.bat`

The packager will process and create the binary. Once completed, the compiled `ipfixify.exe` can be found in the `bin/` directory.

###### EventLogParser.dll

The repository includes a compiled `EventLogParser.dll` which has been tested on various Microsoft Windows versions starting from Windows 2008 Server.

The DLL is responsible for connecting to a windows machine and retrieving Microsoft Eventlogs. Additional details on this process can be found at `app_src/EventLogParser/README`.

All the source files for the DLL can be found in the `app_src/EventLogParser` directory. The following steps can be used to compile `EventLogParser.dll`.

1. Open Visual Studio 2012
2. In Solution Configurations, make sure you're building the release target.
3. Right click on EventLogParser project, select 'Build'
4. The DLL will be compiled in the 'Release' directory

### Compiling on Linux

In addition to the prerequisites above, the following steps will create a Linux x64 executable:

1. Install the `make` package using the package manager for the Linux distribution (e.g. `apt-get` or `yum`). Depending on the distribution of Linux, other packages may be required as dependencies.
2. Edit the `build.sh` and update any path statements to match the local repository directory.
3. Verify the `build.sh` is executable (e.g. `chmod 755 ./build.sh`)
4. From the main repository directory execute: `./build.sh`

The packager will process and create the binary. Once completed, the compiled `ipfixify.exe` can be found in the `bin/` directory.

These steps have been tested on CentOS 6. Binaries compiled from this server have also been successfully used on Ubuntu. This page will be updated as more distributions are tested.