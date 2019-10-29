   Once the linux dhcp is reconfigured, reinstall httpd using 

_yum install httpd_

   Once finished, move on to:

_systemctl start httpd_

_systemctl enable httpd_

   For apache, you will need to add some ports via firewall cmds.

_firewall-cmd --add-port 443/tcp --permanent_

_firewall-cmd --add-port 80/tcp --permanent_

_firewall-cmd --reload_

_firewall-cmd --list-all_ (to confirm that the ports were added)

   Then do:

_python -m SimpleHTTPServer 443_

   This will host a simple web server via apache, which you check on ad02 or wks02. To begin customization, delete the welcome.conf that is detailed in the apache message. Then:

_cd /var/www/html_

   Create a new file called index.html, write anything you want in it.

_systemctl restart httpd_

   Repeat the server hosting and view the customized file on wks02/ad02. You can also make a file with php, so yum install php, restart httpd, and then create an index.php in the /var/www/html directory. Use an editor to write the code out, then restart the server host and go to http://web01-tao/index.php to look at it.