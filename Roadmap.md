This page is for documenting the upcoming release plans for DCE.

This page last edited November 8, 2022.

## DCE 1.11 release (published)

The DCE 1.11 release, published Sept. 8, is the last release for Ubuntu 16.04 (which is at "end-of-life" status).  Ubuntu 16.04 uses a glibc version (2.23) that can be used unmodified by DCE; subsequent Ubuntu releases (and other Linux distributions) use versions of glibc that are not compatible.

## DCE 1.12 release

The DCE 1.12 release will be the first release for Ubuntu 20.04, and will otherwise remain mostly the same as DCE 1.11.  Migration to Ubuntu 20.04 will require the use of a custom glibc.  We will support native build of a patched glibc, as well as providing a Docker image with prebuilt custom glibc.  Linux kernel version will remain the same (net-next-nuse-4.4.0).  ns-3 release will remain the same (ns-3.34).  The following must be completed:

* API scanning patch (#129)
* FRR patches (#132-#134)
* Provide Docker image on DockerHub
* Make bakeconf.xml updates
* Update documentation

CCNX and elf-loader will not be supported for DCE-1.12.  CCNX is no longer maintained.  [elf-loader](https://gitlab.com/nsnam/elf-loader/) won't build on Ubuntu 20.04 (not yet debugged).

## DCE 1.13

The focus of DCE 1.13 will be Linux kernel upgrade (see:  https://www.nsnam.org/wiki/GSOC2021DCE) to kernel version 5.10 or similar.  The current list of issues is maintained on Parth Pratim's fork:  https://github.com/ParthPratim/ns-3-dce/issues.  This release will likely require some additional support for disabling offloading (such as ethtool inclusion).  Current examples making use of DCE Cradle and MPTCP have some checksum problems.

The following are also goals for DCE 1.13
* Support Ubuntu 22.04 in addition to 20.04
* Support ns-3.37.

## Beyond DCE 1.13

The following topics are candidates for future releases:

* Support other host operating systems besides Ubuntu 20.04/22.04
* Migrate build system to CMake
* Integrate DCE with ns-3-dev so that it in included by default
* Revive use of Elf loader
* Address the remaining bugs in the issue tracker and the open pull requests

