In this lab I created three different VLANs for three floors of devices. 

***
On the switches, I added the VLANs that they would need to support. I then configured the trunk ports for the switches to connect to each other. I assigned IP addresses and subnet masks to each of the end devices, making sure that each had a unique address. I then connected each of the PCs to their corresponding VLAN supporting port. I was able to get successful pings. 

***
To create a VLAN on a switch, I need to add the needed VLAN to the VLAN database on the switch.

To configure an access port on a switch, I need to go to the port on the switch and select the correct VLAN under the drop down menu. 

To configure a trunk port on a switch, I need to select the port and switch it from access to trunk, and then add the VLANs. 