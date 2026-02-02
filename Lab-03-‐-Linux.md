## Remote Access Commands 
```bash
ssh user@hostname
```

## Linux Commands 
```bash
sudo -i                      # Become root
history -cw                  # Delete clear command history
usermod -aG wheel username   # Add user to wheel group
nmtui                        # Used for editing settings on network devices
```

## DNS Records
1. Log into ad01
2. Open DNS Manager (from Server Manager > Tools > DNS)
3. Navigate to your forward lookup zone (name.local)
4. Right-click → New Host (A or AAAA)
5. Name: Hostname 
6. IP Address: x.x.x.x

