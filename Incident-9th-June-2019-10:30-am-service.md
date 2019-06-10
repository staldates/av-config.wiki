On 9th June 2019 10:30 am service, the In ear monitors system did not function. The team had to revert to the wedge monitors at short notice.

## Symptoms

No sound on any channels of ME-1 units

## Cause

There were two causes to the above issue. It's hard to know exactly how much each affected the other - in theory the system should have been able to carry on working on the secondary link only - maybe it has been for some time, I haven't been able to determine that.

### Cause 1: Physical cable not connecting

The primary DANTE network was connected from the Cisco Switch to the ME-U unit via link 21 which didn't seem to be working. No signal lights were visible at either end of the connection. Switching to link 23 fixed the issue. It's hard to know how long this has been the case as it's possible it happened months ago, but the secondary link kept on working.

### Cause 2: IP addresses allocated by unknown transient DHCP server

The primary DANTE ports of the MY16-AUD cards in the M7CL had their IP addresses set to `192.168.2.*` range even though they were confirmed to be set to automatically assigned IP addresses, and normally work on the link-local (`169.254.*.*`) address range. Presumably, at some point, the network was connected to a DHCP server by mistake, either by connecting it to one of the permanent networks, or by connecting it to a laptop with something like internet connection sharing enabled.