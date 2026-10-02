Usage
=====

```
./lunar.sh -h

Usage: ./lunar.sh -switch|--switch

switch(s):
---------
-1|--list)
  List changes/backups
-2|--*tests)
  Print tests
-3|--printfunct)
  Print function
-4|--dryrun)
  Run in dryrun mode
-8|--usesudo)
  Use sudo
-9|--checkenv)
  Run a selected environment check (for example, shellcheck)
-0|--force)
  Force action
-a|--audit)
  Run in audit mode (for Operating Systems - no changes made to system)
-A|--fullaudit)
  Run in audit mode and include filesystems (for Operating Systems - no changes made to system)
-b|--backups|--listbackups)
  List backups
-B|--basedir)
  Set base directory
-c|--codename|--distro)
   Distro/Code name (used with docker/multipass)
-C|--shell)
  Run docker-compose testing suite (drops to shell in order to do more testing)
-d|--dockeraudit)
  Run in audit mode (for Docker - no changes made to system)
-D|--dockertests)
  List all Docker functions available to selective mode
-e|--host)
  Run in audit mode on external host (for Operating Systems - no changes made to system)
-E|--hash|--passwordhash)
  Password hash
-f|--action)
  Action (e.g delete - used with multipass)
-F|--tempfile)
  Temporary file to use for operations
-g|--giturl)
  Git URL for code to copy to container
-G|--wheelgroup)
  Set wheel group
-h|--help)
  Display help
-H|--usage)
  Display usage
-i|--anacron)
  Enable/Disable anacron
-I|--type)
  Audit type
-k|--kubeaudit)
  Run in audit mode (for Kubernetes - no changes made to system)
-K|--function|--test)
  Do a specific function
-l|--lockdown)
  Run in lockdown mode (for Operating Systems - changes made to system)
-L|--fulllockdown|fulllock)
  Run in lockdown mode (for Operating Systems - changes made to system)
-m|--machine|--vm)
  Set virtualisation type
-M|--workdir)
  Set work directory
-n|--ansible)
  Output ansible
-N|--nocat)
  Do output cat in score
-o|--os|--osver)
  Set OS version
-O|--osinfo|--systeminfo)
  Print OS/System information
-p|--previous)
  Print previous audit information
-P|--sshsandbox|--sandbox)
  Enable/Disabe SSH sandbox
-q|--quiet|--nostrict)
  Run in quiet mode
-Q|--debug)
  Run in debug mode
-r|--awsregion|--region)
  Set AWS region
-R|--moduleinfo|--testinfo)
  Print information about a module
-s|--select|--check)
  Run in selective mode (only run tests you want to)
-S|--unixtests|--unix)
  List UNIX tests
-t|--tag|--name)
  Set docker tag
-T|--tempdir)
  Set temp directoru
-u|--undo)
  Undo lockdown (for Operating Systems - changes made to system)
-U|--dofiles)
  Include filesystems
-v|--verbose)
  Run in verbose mode
-V|--version)
  Print version
-w|--awsaudit)
  Run in audit mode (for AWS - no changes made to system)
-W|--awstests|--aws)
  List all AWS functions available to selective mode
-x|--awsrec)
  Run in recommendations mode (for AWS - no changes made to system)
-X|--strict)
  Run shellcheck against script
-z)
  Run specified audit function in lockdown mode
-Z|--changes|--listchanges)
  List changes
```


Examples
--------

Run in Audit Mode:

```
./lunar.sh -a
```

Run in Audit Mode and provide more information:

```
./lunar.sh -a -v
```

Display previous backups:

```
 ./lunar.sh -b

Previous backups:

/var/log/lunar/29_05_2025_20_32_55
/var/log/lunar/29_05_2025_16_34_09
/var/log/lunar/29_05_2025_16_17_32
/var/log/lunar/29_05_2025_15_44_59
/var/log/lunar/29_05_2025_17_18_14
/var/log/lunar/29_05_2025_17_14_29
```

Restore everything from previous backup:

```
./lunar.sh -u 29_05_2025_17_14_29
```

Restore a specific audit from previous backup:

```
./lunar.sh -s sudo_logfile -u 29_05_2025_20_32_55
```

List tests:

```
./lunar.sh -S
```

Only run apache based tests:

```
./lunar.sh -s audit_apache
```

Run a specific audit:

```
./lunar.sh -s sudo_logfile

# SYSTEM INFORMATION:

Platform:   QEMU
Processor:  aarch64
Machine:    aarch64
Vendor:     Ubuntu
Name:       Linux
Release:    24.04
Version:    24
Update:     04
Minor Rev:  2
Codename:   noble

Running:    In audit mode (no changes will be made to system)

Auditing:   Selecting sudo_logfile
Module:     funct_audit_select
# Module: audit_sudo_logfile
#
# Check sudo logfile
#
# Refer to Section(s) 5.2.3 Page(s) 585-7 CIS Ubuntu 24.04 Benchmark v1.0.0

Module:     audit_sudo_logfile
Checking:   Sudo logfile
Module:     check_file_value_with_position
Warning:    File "/etc/sudoers.d/logfile" does not exist
Checking:   Value of "Defaults logfile" is set to "/var/log/sudo.log" in "/etc/sudoers.d/logfile"
Warning:    Parameter "Defaults logfile" not set to "/var/log/sudo.log" in "/etc/sudoers.d/logfile" [1 Warning]
[ Fix ]     echo 'Defaults logfile=/var/log/sudo.log' >> /etc/sudoers.d/logfile
Module:     check_file_perms
Checking:   File permissions on "/etc/sudoers.d/logfile"
Warning:    File "/etc/sudoers.d/logfile" does not exist

 \    /\    Tests:      1
  )  ( ')   Passes:     0
 (  /  )    Warnings:   1
  \(__)|    Reboot:     Not Required
```

Run in a specific test in lockdown mode:

```
./lunar.sh -s sudo_logfile -l -8

Warning:    This will alter the system
Do you want to continue? (yes/no): yes

# SYSTEM INFORMATION:

Platform:   QEMU
Processor:  aarch64
Machine:    aarch64
Vendor:     Ubuntu
Name:       Linux
Release:    24.04
Version:    24
Update:     04
Minor Rev:  2
Codename:   noble

Running:    In lockdown mode (changes will be made to system)

Auditing:   Selecting sudo_logfile
Module:     funct_audit_select
# Module: audit_sudo_logfile
#
# Check sudo logfile
#
# Refer to Section(s) 5.2.3 Page(s) 585-7 CIS Ubuntu 24.04 Benchmark v1.0.0

Module:     audit_sudo_logfile
Checking:   Sudo logfile
Module:     check_file_value_with_position
Warning:    File "/etc/sudoers.d/logfile" does not exist
Checking:   Value of "Defaults logfile" is set to "/var/log/sudo.log" in "/etc/sudoers.d/logfile"
Module:     backup_file
Warning:    File "/etc/sudoers.d/logfile" does not exist
Setting:    Value of "Defaults logfile" to "/var/log/sudo.log" in "/etc/sudoers.d/logfile"
Executing:  echo 'Defaults logfile=/var/log/sudo.log' >> /etc/sudoers.d/logfile
Module:     check_file_perms
Checking:   File permissions on "/etc/sudoers.d/logfile"
Module:     update_log_file
Setting:    File "/etc/sudoers.d/logfile" to have correct permissions
Executing:  chmod 440 /etc/sudoers.d/logfile
Setting:    File "/etc/sudoers.d/logfile" to have correct owner
Executing:  chown root:wheel /etc/sudoers.d/logfile
chown: invalid group: ‘root:wheel’

 \    /\    Tests:      3
  )  ( ')   Lockdowns:  3
 (  /  )
  \(__)|    Reboot:     Not Required

Backup:     /var/log/lunar/31_05_2025_15_13_53
Restore:    ./lunar.sh -s  -u 31_05_2025_15_13_53 -8
```

Runs script in restore mode:

```
./lunar.sh -s audit_sudo_logfile -u 31_05_2025_15_13_53 -8

# SYSTEM INFORMATION:

Platform:   QEMU
Processor:  aarch64
Machine:    aarch64
Vendor:     Ubuntu
Name:       Linux
Release:    24.04
Version:    24
Update:     04
Minor Rev:  2
Codename:   noble

Running:    In Restore mode (changes will be made to system)
Setting:    Restore date 31_05_2025_15_13_53

Auditing:   Selecting audit_sudo_logfile
Module:     funct_audit_select
# Module: audit_sudo_logfile
#
# Check sudo logfile
#
# Refer to Section(s) 5.2.3 Page(s) 585-7 CIS Ubuntu 24.04 Benchmark v1.0.0

Module:     audit_sudo_logfile
Checking:   Sudo logfile
Module:     check_file_value_with_position
Module:     restore_file
Restoring:  rm "/etc/sudoers.d/logfile"
Executing:  rm "/etc/sudoers.d/logfile"
Module:     check_file_perms

 \    /\    Tests:      1
  )  ( ')   Restores:   1
 (  /  )
  \(__)|    Reboot:     Not Required
```

Print documentation regarding apache based tests:

```
./lunar.sh -d audit_apache

# SYSTEM INFORMATION:

Platform: i386
Vendor:   Apple
Name:     Darwin
Version:  10.12
Update:   3

Checking:  If node is managed
Notice:    Node is not managed

# Module: audit_apache

# Solaris:

# The action in this section describes disabling the Apache 1.x and 2.x web
# servers provided with Solaris 10. Both services are disabled by default.
# Run control scripts for Apache 1 and the NCA web servers still exist,
# but the services will only be started if the respective configuration
# files have been set up appropriately, and these configuration files do not
# exist by default.
# Even if the system is a Web server, the local site may choose not to use
# the Web server provided with Solaris in favor of a locally developed and
# supported Web environment. If the machine is a Web server, the administrator
# is encouraged to search the Web for additional documentation on Web server
# security.

# Linux:

# HTTP or web servers provide the ability to host web site content.
# The default HTTP server shipped with CentOS Linux is Apache.
# The default HTTP proxy package shipped with CentOS Linux is squid.
# Unless there is a need to run the system as a web server, or a proxy it is
# recommended that the package(s) be deleted.

# Refer to Section(s) 3.11,14   Page(s) 66-9    CIS CentOS Linux 6 Benchmark v1.0.0
# Refer to Section(s) 2.2.10    Page(s) 110     CIS Ubuntu Linux 16.04 Benchmark v1.0.0
# Refer to Section(s) 3.11,14   Page(s) 79-81   CIS RHEL 5 Benchmark v2.1.0
# Refer to Section(s) 3.11,14   Page(s) 69-71   CIS RHEL 6 Benchmark v1.2.0
# Refer to Section(s) 2.2.10,13 Page(s) 110,113 CIS RHEL 7 Benchmark v2.1.0
# Refer to Section(s) 6.10,13   Page(s) 59,61   CIS SLES 11 Benchmark v1.0.0
# Refer to Section(s) 2.4.14.7  Page(s) 56-7    CIS OS X 10.5 Benchmark v1.1.0
# Refer to Section(s) 2.10      Page(s) 21-2    CIS Solaris 11.1 v1.0.0
# Refer to Section(s) 2.2.11    Page(s) 30-2    CIS Solaris 10 v5.1.0
# Refer to Section(s) 2.2.10,13 Page(s) 102,105 CIS Amazon Linux Benchmark v2.0.0
```
