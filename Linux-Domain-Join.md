* install using yum install realmd 
> * sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
* join the domain
> * realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
* use realm list to check if the process worked
* proceed
