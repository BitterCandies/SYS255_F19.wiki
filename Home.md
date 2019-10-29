# SYS255-F19 # 
## [8-29-2019](https://drive.google.com/open?id=1tHqPOi-O-_zmffRjRaNYQov_vRLwnplmooXt8oSpn1k) ## 
   In this lab, I configured a firewall and connected it to a special LAN and a WAN. This was done by first connecting it to two network adapters and then assigning it its IP addresses. I assigned the interfaces in the console and then set the interface IP Addresses. Once that was done, I moved on to the Windows 10 Workstation and began by configuring it to connect to the LAN. It appeared there was a problem with the administrator login, so I created an administrator account to get into the Workstation with. Following that, I had to change the IPv4 properties of the Workstation to connect properly to the LAN. Then I connected the Workstation to the internet and finished up.

   I was confused with how to rename the computer and thus got further into the lab before realizing I would need to rename the computer and then restart it to gain the proper results. 

   At first I was confused as to how the console was meant to open for the firewall. It appeared to be slow/glitched and I ended up restarting the VM, where which I had to wait for it to boot up again and soon realized the first screen was what it was meant to look like as it would take awhile.

   Changing the IPv4 properties was confusing as well so I had to look it up and follow some basic instructions on how to get to the IPv4 properties window.

*Login is root and pswd is Ch@mpl@1n!19

*Login is taozimmer and pswd is TheUsual+2@

### Items to Research ###
[IPv4 Properties](https://github.com/BitterCandies/SYS255_F19/wiki/IPv4-Properties)

## [9-5-2019 ADDS Lab](https://drive.google.com/open?id=1MIh6jrOA8y3dFOECGg0_CeGHotA_I0NHx7M1PmDkFqQ) ##
   This lab was about configuring the ad01 and such. I set the administrator password to something pretty strong. I then configured things on the Server Manager and checked the networking that was set in a cmd prompt. Following that, I added the Active Directory Domain Services feature. After that, I created a new 'forest' which was named tao.local. Upon doing that and rebooting, I logged back in as the Domain Administrator and used the password created earlier. In order to access fw01 by name, I configured the DNS record so it would resolve the domain name to the proper IP. After that, I needed it to be able to reverse lookup, which would mean I would need to be able to get the domain name from the ip address. I added a named domain administrator with their own password and a normal user as well. Finally, I connected wk01 to the DNS and tested the nslookup to make sure everything appeared to be in order.

*Administrator Password is Fourwordsalluppercase1@

*DSRM Password is Fourwordsalluppercase1!

*tao.zimmerman-adm Password is fourwordsalluppercase1!

*tao.zimmerman Password is FOURWORDSALLLOWERCASE1!

## [9-12-2019 Linux Lab](https://docs.google.com/document/d/1U8_THX7IaIEPWcSlK8lUrBqbYqiMoXm5Hb4LQM77YJ4/edit?usp=sharing) ##
   This lab was about configuring things on Linux, of course. To begin with, login with the 'root' and the password 'Ch@mpl@1n!19' to be a root user. Check the ifconfig to learn the name of the interface. Use the command 'nmtui' to access the Network Manager User Interface. From there, edit the connection of ens192 (which was the name of the interface from the lab) and configure the settings. Restart the network to ensure the settings were changed. Go back to the command line and use the cmd 'adduser' to add a user. Set a password. Use the cmd 'usermod -aG wheel [insertUsername]' to add the user that was created as an 'admin'. Login as the user that was created and ping google.com, ad01, and fw01 (fw1 in my case). Ping the dhcp01 from the wks01. Log onto ad01 with the name-adm account and use 'ssh' to open a remote access terminal to dhcp01. Type 'ssh name@dhcp01-name' and input the password of the user. Various commands are then tested to learn about the basics of Linux command line.

*dhcp01 login is Tao, password is lshtitbbiee

## [9-19-2019 DHCP Lab](https://docs.google.com/document/d/1ky_V1NkRLDk-wwUivpQw-DvaaSpe95H2ty2phFS_h4s/edit?usp=sharing) ##
   SSH from AD to DHCP and login with DHCP accnt. Configure DHCP services using a text editor (vim maybe) and type "vim /etc/dhcp/dhcpd.conf" then carefully type in the given input. Save in vim using ESC + ":wq". Start dhcpd services with "systemctl start dhcpd". Type "systemctl enable dhcpd" to enable it to start on boot. 

firewall-cmd --list-all

firewall-cmd --add-service=dhcp --permanent

firewall-cmd --reload

   List again to make sure dhcp is on there. Go to Wks01 to change the ipv4 properties again and select obtain things automatically. 

## [9-26-2019 ADDS & Group Policy Lab](https://docs.google.com/document/d/1t4hgMEjNCpoDnINkx8cwJMGImFxAnsMc-Y9OREILc88/edit?usp=sharing) ##
   On ad01, open server manager then Active Directory Users and Computers via Tools. Create organizational units (OU) SYS255 then inside of that, Accounts, Computers, Groups. Create 3 basic users and add a computer.  Create a global security group and add 2 of the 3 basic users. Go back to server manager and go into Group Policy Management. Create a group policy object (GPO) for the group that was made. Filter the security to apply to the group and remove the authenticated users. Add the computer to the security filtering. Edit the GPO to control the wallpaper policy. Set an image to always be the background of the users in the special group (this will require the disabling of IE Security Configuration in the server manager). 
   Create another group policy that will disable showing the previously logged in users at the login screen. 

## [10-10-2019 Server Core/Remote Administrator Tools Lab](https://docs.google.com/document/d/1NlJ2XLW0xfEDegOHd4Y-DZZVwOCpAvkFtOQUQk8ThaI/edit?usp=sharing) ##
   Set ups FileServer01 (fs01) as required. Join the server to the domain. Use sconfig (cmd) to set the ip address, subnet mask, default gateway, DNS, and host name. Navigate as needed. Once the host name is set, reboot the server. Join the AD domain using the sconfig Domain/Workgroup option. Re-login with the adm account. On ad02 as domain admin, in Remote Server Administration Tools Feature, add File Service Tools and File Server Resource Manager tools. Add fs01 to 'all servers' in server manager. Create users alice and bob and add alice to the Sales Users group that you also must create. Use RSAT to add FSRM. Create a Sales Users share based in fs01 that is shared to wks02. 

netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

this allows the FSRM through the firewall of fs01 to manage it on ad02. I was unable to figure out how to create the mapped drive, even though I would find and follow directions I found as exactly as possible. Perhaps it was some sort of problem with the file share itself?

## [10-17-2019 Blackbelt File Transfer Lab](https://docs.google.com/document/d/1hcZ44bFT7FhOqSCNwbMe8X-6XeS69BrO3oEXd-voL_4/edit?usp=sharing) ##
   This lab was all about moving files between the different computers and displaying them in different ways. Using gitbash on windows was successful, but not on linux. 
   The instructions I found on the internet were unclear, it appeared as if the commands for both linux and windows gitbash was the same, which it wasn't really. I did nearly the same thing for both systems but couldn't quite figure out why there were errors with linux. I believe there was some sort of problem where even though a local repo was set up in linux, it wouldn't let me do something with the files that would then let me update the repository...?

## Other Items to Research ##
[DSRM](https://github.com/BitterCandies/SYS255_F19/wiki/DSRM)

[DNS Record Types](https://github.com/BitterCandies/SYS255_F19/wiki/DNS-Record-Types)

[Server Manager](https://github.com/BitterCandies/SYS255_F19/wiki/Server-Manager)

[Linux Commands](https://github.com/BitterCandies/SYS255_F19/wiki/Linux-Commands)

[GNU Emacs Commands](https://github.com/BitterCandies/SYS255_F19/wiki/GNU-emacs-Commands)

[VIM Commands](https://github.com/BitterCandies/SYS255_F19/wiki/VIM-Commands)

### Other Things to Note ###
ad01 hostname is ad01-taozimm

fw01 hostname is fw1-taozimmerman

dhcp01 hostname is dhcp01-tao