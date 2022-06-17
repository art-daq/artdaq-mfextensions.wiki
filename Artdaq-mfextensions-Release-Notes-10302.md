# *artdaq_mfextensions* Release Notes v1_03_02 (07-June-2018)

## Introduction

This version of *artdaq_mfextensions* includes improvements to the
message display including suppressing scrolling when the user scrolls
away from the bottom of the viewer.

## Reference

-   Previous version’s [[\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_mfextensions/v1_03_02

## *artdaq_mfextensions* version:“v1_03_02”

### New features:

-   Feature \#20128: Handle scrolling more gracefully
-   Feature \#20129: Multicast configuration for UDP_mfPlugin

### Bug fixes and Improvements:

-   Support \#20130: Improved message parsing in UDPReceiver

### Operational changes:

-   Updated Doxygen documentation
-   UDP Send/receive has been migrated from boost::asio to raw sockets

## Dependent Package Notes

-   qt v5_10_1a
-   TRACE v3_13_09
-   messagefacility s50, s64, s65, s67
