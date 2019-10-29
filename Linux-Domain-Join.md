   In order to join linux to the domain, use the following command to first install realmd.

_sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd_

   Make sure the times are consistent across linux and windows and then use the following realmd command:

_realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local_
which for me was:
_realm join --user=tao.zimmerman-adm@tao.local tao.local_

   It then requires your admin password to confirm the join. Use

_realm list_

   to see the domains that web01 is in.