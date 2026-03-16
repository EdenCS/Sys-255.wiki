## Linux Domain Join

1. Do basics — change IP address, add it to the DNS pointers
2. Install required packages:
```
   realmd samba samba-common oddjob oddjob-mkhomedir sssd
```
3. Join the domain:
```bash
   sudo realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL
```

---

## Apache Installation & Firewall Configuration

Apache's download is super easy:
```bash
yum install httpd -y
```

Configure the firewall:
```bash
firewall-cmd --service-add=http --service-add=https --permanent
firewall-cmd --reload
```

Start and enable Apache:
```bash
systemctl start httpd
systemctl enable httpd
```