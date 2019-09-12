# SYS255-F19 # 
## 8-29-2019 ## 
   In this lab, I configured a firewall and connected it to a special LAN and a WAN. This was done by first connecting it to two network adapters and then assigning it its IP addresses. I assigned the interfaces in the console and then set the interface IP Addresses. Once that was done, I moved on to the Windows 10 Workstation and began by configuring it to connect to the LAN. It appeared there was a problem with the administrator login, so I created an administrator account to get into the Workstation with. Following that, I had to change the IPv4 properties of the Workstation to connect properly to the LAN. Then I connected the Workstation to the internet and finished up.

   I was confused with how to rename the computer and thus got further into the lab before realizing I would need to rename the computer and then restart it to gain the proper results. 

   At first I was confused as to how the console was meant to open for the firewall. It appeared to be slow/glitched and I ended up restarting the VM, where which I had to wait for it to boot up again and soon realized the first screen was what it was meant to look like as it would take awhile.

   Changing the IPv4 properties was confusing as well so I had to look it up and follow some basic instructions on how to get to the IPv4 properties window.

*Login is root and pswd is Ch@mpl@1n!19

*Login is taozimmer and pswd is TheUsual+2@

### Items to Research ###
[IPv4 Properties](https://github.com/BitterCandies/SYS255_F19/wiki/IPv4-Properties)

## 9-5-2019 ADDS Lab ##
   This lab was about configuring the ad01 and such. I set the administrator password to something pretty strong. I then configured things on the Server Manager and checked the networking that was set in a cmd prompt. Following that, I added the Active Directory Domain Services feature. After that, I created a new 'forest' which was named tao.local. Upon doing that and rebooting, I logged back in as the Domain Administrator and used the password created earlier. In order to access fw01 by name, I configured the DNS record so it would resolve the domain name to the proper IP. After that, I needed it to be able to reverse lookup, which would mean I would need to be able to get the domain name from the ip address. I added a named domain administrator with their own password and a normal user as well. Finally, I connected wk01 to the DNS and tested the nslookup to make sure everything appeared to be in order.

*Administrator Password is Fourwordsalluppercase1@

*DSRM Password is Fourwordsalluppercase1!

*tao.zimmerman-adm Password is fourwordsalluppercase1!

*tao.zimmerman Password is FOURWORDSALLLOWERCASE1!

## Other Items to Research ##
[DSRM](https://github.com/BitterCandies/SYS255_F19/wiki/DSRM)

[DNS Record Types](https://github.com/BitterCandies/SYS255_F19/wiki/DNS-Record-Types)

[Server Manager](https://github.com/BitterCandies/SYS255_F19/wiki/Server-Manager)

### Other Things to Note ###
ad01 hostname is ad01-taozimm

fw01 hostname is fw1-taozimmerman