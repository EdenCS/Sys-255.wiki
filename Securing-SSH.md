# Securing SSH
Modify /etc/ssh/sshd_config and set "PermitRootLogin no" and then restart ssh with sudo systemctl restart ssh. 

## Differences between BTMP and JournalCTL 
- BTMP shows failed login attempts while JournalCTL contains all SSH logs 
- BTMP is also all failed logins while JournalCTL is jsut SSH 
- JournalCTL is much better than BTMP for researching specifics on whats going on with SSH 

