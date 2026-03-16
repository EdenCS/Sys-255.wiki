## Linux Domain join 
"""
Do basics change IP address add it to the DNS pointers 
Install realmd samba samba-common oddjob oddjob-mkhomedir sssd
Sudo realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL
"""

Apache's download is super easy 
just yum install httpd -y 
Firewall-cmd --service-add=http --service-add=https --permanent
Firewall-cmd --reload
systemctl start httpd 
systemctl enable httpd