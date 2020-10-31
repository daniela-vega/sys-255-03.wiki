# Linux Domain Join

***

First install realmd on the server you wish to join to your domain using the following command:

* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

Then you're going to join the domain with the next command:

* realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local

* > To list your realm list simply type in the command: realm list

Your server should now be in the domain.