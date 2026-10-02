lunar
=====

Lockdown UNix Auditing and Reporting

This scripts generates a scored audit report of a Unix host's security.
It is based on the CIS and other frameworks.

Why a shell script? I wanted a tool that was able to run on locked down systems
where other tools may not be available. I also wanted a tool that ran on all
versions of UNIX. Having said that there are some differences between sh and
bash, so I've used functions only from sh.

It can also can perform a lockdown. Unlike some other scripts I have added
capability to backout changes. Files are backed up using cpio to a directory
based on the date (see Examples below).

Supported Operating Systems:

- Linux
  - Rocky Linux
  - RHEL
  - Centos
  - Scientific Linux
  - SLES
  - Debian
  - Ubuntu
  - Amazon Linux
- Solaris
- Mac OS X
- FreeBSD (needs more testing)
- AIX (needs more testing)
- ESXi (initial support - some tests)

Supported Services:

- AWS
- Azure (not complete)
- Docker
- Kubernetes (not complete)
- Apache (not complete)

See the [README's Supported Operating Systems / Services section](https://github.com/lateralblast/lunar#supported-operating-systems)
for the canonical, up to date list.

More Information
----------------

For more information refer to wiki:

[Usage](Usage)

[Ansible](Ansible)

[Ubuntu](Ubuntu)

[Solaris 11](Solaris_11)

[CentOS](CentOS)

[Amazon Linux](Amazon)

[AWS](AWS)

[Docker](Docker)