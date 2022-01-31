In this lab, I used Wireshark for the first time, sent ping requests and observed traffic across my local network. 

I had difficulty using the Linux machine within the vsphere workstation. I was able to log onto the site, but could not use the Linux monitor because I did not know the password to the computer. So, I ended up downloading Wireshark on my own computer and did the best I could. 

***

I knew which interface to capture because it was listed within the response I had gotten after inputting ipconfig/all. 

I used the filter "icmp" to narrow down the activity captured to just my ping packets. 

I was able to find the MAC addresses within the packets in the datalink layer, the second layer from the top. 

