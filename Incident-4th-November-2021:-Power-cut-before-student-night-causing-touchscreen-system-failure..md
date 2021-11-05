# Summary

Quick sketchy write up from memory by @rjmunro. I'll try to fill in more detail later:

There was reportedly a power cut in church today. When power was restored, the touch screens could not connect to the server because they couldn't resolve the network address of the server. This is of course misleading because it's using pyro name resolution, not DNS.

I checked the syslog on the server, and it didn't start because it couldn't find a usb device, something like /dev/usb/3.1-0..... (TODO: check actual path name)

I search for that device in `/etc/avx.config` (TODO: check actual path name) and it was one of the blind relays, so I made a backup of the config and removed all the blinds. This allowed the server to start and it is mostly working except:

* I didn't try the blinds page, but I expect them not to work (they should still be controllable with the physical switches).
* Camera 1 doesn't seem to move, probably because it is on a serial connection, not an IP connection like the other 2. It still sends a video signal to the ATEM, and it should be possible to move it to a good position using the remote, but it will have to stay in the same position for a whole service.

# Notes:

Initially when Lauren arrived, the ATEM and screens were powered but the touch screens could not connect. Angus and her tried rebooting the server and this caused all power to be turned off. I guess the fact that the server is a laptop that has some degree of battery backup confused things a bit, meaning the power was able to stay on despite the power cut.

# Suggested improvement

If a USB device can't be found AVX should be able to issue a warning and carry on without it, not 