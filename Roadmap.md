This page is for documenting the upcoming release plans for DCE.

This page last edited August 18, 2021.

## DCE 1.11 release

The DCE 1.11 release will be the last release for Ubuntu 16.04 (which is at "end-of-life" status).  Ubuntu 16.04 uses a glibc version (2.23) that can be used unmodified by DCE; subsequent Ubuntu releases (and other Linux distributions) use versions of glibc that are not compatible.

The goal of DCE 1.11 is to make DCE work as before on Ubuntu 16.04 but aligned with the latest ns-3 release (ns-3.34).  The Linux kernel version will remain the same (net-next-nuse-4.4.0).  The following items must be completed:

* <s>Update documentation</s>
* Make bakeconf.xml updates:  staged in https://gitlab.com/tomhenderson/bake/-/tree/dce-1.11
* <s>Fix LTE issues:  https://github.com/direct-code-execution/ns-3-dce/issues/122</s>
* <s>Fix UMIP program included in test.py:  https://github.com/direct-code-execution/ns-3-dce-umip/issues/2</s>

## DCE 1.12 release

The DCE 1.12 release will be the first release for Ubuntu 20.04, and will otherwise remain mostly the same as DCE 1.11.  Migration to Ubuntu 20.04 will require the use of a custom glibc.  We will support native build of a patched glibc, as well as providing a Docker image with prebuilt custom glibc.  Linux kernel version will remain the same (net-next-nuse-4.4.0).  ns-3 release will remain the same (ns-3.34).  The following must be completed:

* API scanning patch:  https://github.com/direct-code-execution/ns-3-dce/pull/120
* Provide Docker image on DockerHub
* Make bakeconf.xml updates
* Update documentation

## DCE 1.13

The focus of DCE 1.13 will be Linux kernel upgrade (see:  https://www.nsnam.org/wiki/GSOC2021DCE) to kernel version 5.10 or similar.  The current list of issues is maintained on Parth Pratim's fork:  https://github.com/ParthPratim/ns-3-dce/issues.  This release will likely require some additional support for disabling offloading (such as ethtool inclusion).  Current examples making use of DCE Cradle and MPTCP have some checksum problems.

## Beyond DCE 1.13

The following topics are candidates for future releases:

* Support other host operating systems besides Ubuntu 20.04
* Avoid use of custom glibc if possible
* Revive use of Elf loader
* Address the bugs in the issue tracker and the open pull requests

