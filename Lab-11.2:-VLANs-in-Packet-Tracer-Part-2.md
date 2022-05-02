In this lab, I edited my previous packet tracer file so that PCs from any of the VLANs could ping each other.

***

I picked up where I left off with my previous Lab 11.1 packet tracer file, and configured the third floor switch. I changed the FastEthernet0/4 port to a trunk port. Next, I connected the switch FastEthernet0/4 port to the FastEthernet0/0 port on the router with a straight-through cable.
I then pinged the required PCs. The first two worked fine, but for some reason the ACT PC3 was not able to successfully ping the ENG PC3. 

***
In order for different devices on different VLANs to be able to ping each other, a multilayer switch, a router, and trunk ports are required. 