### 3. DHCP Configuration
/etc/dhcp/dhcpd.conf

**Things Changed**
- Domain name: eden.local
- Subnet: 10.0.5.0/24
- IP range: 10.0.5.10 - 10.0.5.50
- Router (gateway): 10.0.5.1
- DNS servers: 10.0.5.2

### 4. Service Management
```bash
# Start the service
sudo systemctl start dhcpd

# Check status
sudo systemctl status dhcpd

# Enable at boot
sudo systemctl enable dhcpd
```

### 5. Firewall Configuration
```bash
## Add DHCP service to firewall
sudo firewall-cmd --permanent --add-service=dhcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

---


# DHCP release 
<img width="653" height="459" alt="Screenshot 2026-02-08 165643" src="https://github.com/user-attachments/assets/2bc7dd37-2ede-4923-98e3-f3840c7e9d9f" />

Tells the server that it's not using the address any longer via Unicast, and that it can put the address back into its list of addresses to give out and the computer relinquishes the IP, and it no longer has one until 

# DCHP Discover 
<img width="706" height="529" alt="Screenshot 2026-02-08 170334" src="https://github.com/user-attachments/assets/90cb26c0-da1b-4d1a-bcd3-c4dcdee8f1e6" />

This is a broadcast that comes from your computer to tell the DHCP server I need an IP address! This is the start to a process of Discover, offer, Request, and ACK but once the DHCP server receives this broadcast, indicated by 255.255.255.255, it starts the next step. 

# DHCP ACK 
<img width="710" height="524" alt="Screenshot 2026-02-08 170742" src="https://github.com/user-attachments/assets/3e215712-d005-4aae-9378-30d7aa9e9acc" />

This is the server and computer finishing and handshaking, and as a last confirmation on the IP address, as well as the subnet mask this is the final step and after this the Client is allowed to use the IP address and the DHCP server marks the address as taken so it isnt assigned to anyone else. 