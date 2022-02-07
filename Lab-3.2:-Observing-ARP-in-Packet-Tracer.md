In this lab, I set up IP addresses in packet tracer and sent pings back and forth between PCs. 

Two commands I found useful in this lab were [[arp -a]], [[enable]] and [[show mac-address-table]]. 

One problem I ran into during the lab was when I tried pinging PCs, there would be no response and the requests would time out. I then realized it was because I had put the IP addresses and subnet masks in the wrong place on the config tab. Putting them in the correct spot fixed this problem. 

***
To assign IP addresses and subnet masks to PCs in Packet Tracer, click on a PC and open up the Config tab. Then go to the FastEthernet0 tab on the left sidebar. Under IP Configuration there will be two blank spaces. In the first, input the IP address. In the second, assign the subnet mask.

To enter admin mode on the CLI in Packet Tracer, click on the switch and go to the CLI (Command Line Interface) tab at the top. Then scroll to the bottom of the text and hit the enter key. If it says "Switch>", then just enter the [[enable]] command. If it looks like "Switch(config)#", type in [[exit]] to get back into basic admin mode.

To view the MAC address table through the CLI in Packet Tracer, open up the CLI by clicking on the switch and selecting the CLI tab at the top of the interface. Then type in [[show mac-address-table]]. 