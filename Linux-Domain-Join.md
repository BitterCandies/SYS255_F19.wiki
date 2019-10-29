   In order to join linux to the domain, use the following command to first install realmd.

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

   Make sure the times are consistent across linux and windows and then use the following realmd command:

realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
which for me was:
realm join --user=tao.zimmerman-adm@tao.local tao.local

   It then requires your admin password to confirm the join. Use

realm list

   to see the domains that web01 is in.