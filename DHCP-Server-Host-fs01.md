Begin by opening ad02, then server manager. Manage > Add Roles and Features > fs01 > Add the DHCP Server role > Add the Remote System DHCP Server tools (whatever it's called).

Once the installation is finished, go to fs01 and login. Go to powershell by typing '_powershell_'.

_netsh_

it'll say that netsh might be removed as a management option or whatever.

_dhcp_

_server_

From here, refer to 'show optiondef' for the options that need to change based on the dhcpd.conf from the other dhcp server. For now, it is the following:

_set optionvalue 3 IPADDRESS 10.0.5.2_

_set optionvalue 1 IPADDRESS 255.255.255.0_

_set optionvalue 6 IPADDRESS 10.0.5.6_

_set optionvalue 15 STRING tao.local_ (wasn't sure if this one was useful at all tbh)

That sets the option values that was set in dhcpd.conf. 3 is the OptCode for router, 1 is for subnet mask, 6 is for DNS Server, and 15 is for DNS Domain Name (again, not sure if that did anything).

To set a range, make a scope.

_add scope 10.0.5.0 255.255.255.0 scopeName scopeComment_

the comment is optional, but name is mandatory.

Once the scope is created, go to the scope.

_scope 10.0.5.0_

the command line will now be in

_netsh dhcp server scope>_

type _add iprange 10.0.5.150 10.0.5.200_

and that will finally add the iprange.

Go back to server via 'server'

_show serverstatus_

_show optionvalue_

that will tell if the server is doing alright and show the option values that have been customized.

go to web01 and login as root. type:

_systemctl stop dhcpd_

that will ensure that wks02 picks up 10.0.5.8 as the dhcp server and not 10.0.5.4. Go to wks02, login as admin. Open cmd prompt. _ipconfig -release_, then _-renew_. Check _ipconfig /all_, it should be okay. Go back to fs01, go to scope again. type:

_show clients_

It should tell you what client are connected to the server.

**Note: didn't figure out how to open the DHCP manager?**