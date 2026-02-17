
<img width="591" height="511" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/de8a579f-a236-46e6-8b1c-ffcd365d8640" />
<img width="591" height="511" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/4eb11cd4-670b-4e45-a844-54b0a460ea87" />


## Step 1 - Firewall (fw01 - PfSense)

1. In Proxmox, set fw01 net0 → your section's WAN, net1 → your LAN segment
2. Power on fw01, note MAC addresses to match vtnet0=WAN, vtnet1=LAN
3. Option 1: Assign interfaces (WAN=vtnet0, LAN=vtnet1, no VLANs)
4. Option 2: Set WAN IP - `10.0.17.107`, GW `10.0.17.2`, DNS `10.0.17.2`, no DHCP, no HTTP
5. Option 2: Set LAN IP - `10.0.5.2`, no GW, no DHCP, no HTTP

## Step 2 - Windows Client (wks01 - Windows)

1. In Proxmox, set wks01 NIC → your LAN segment
2. Create a local admin account
3. Rename hostname to `wks01-yourname`
4. Set static IP: `10.0.5.100`, GW `10.0.5.2`, DNS `10.0.5.2`
5. Verify: `ping google.com`

## Step 3 - Firewall Web GUI

1. From wks01, browse to `https://10.0.5.2` (bypass cert warning)
2. Hostname: `fw01-yourname`, Domain: `yourname.local`, Primary DNS: `8.8.8.8`
3. WAN config: uncheck "Block private networks from entering via WAN"
4. Set root password
5. Verify: `ping champlain.edu` from fw01 shell (option 8)

## Step 4 - Active Directory & DNS (ad01 - Windows Server)

1. In Proxmox, set ad01 NIC → your LAN segment
2. Set IP: `10.0.5.5`, GW `10.0.5.2`, DNS `10.0.5.2`
3. Set hostname to `ad01-yourname`, reboot
4. Verify: `ping champlain.edu`
5. Server Manager → Add Roles → **Active Directory Domain Services** → Add Features
6. Check "Restart destination server automatically", install
7. Promote to DC → New Forest → `yourname.local`, set DSRM password
8. Ignore the .local TLD warning, finish, reboot
10. DNS Manager → Forward Lookup Zone → New Host (A) for `fw01` → `10.0.5.2`, check "Create PTR"
11. Create Reverse Lookup Zone for network ID `10.0.5`
12. Verify PTR records exist for fw01 and ad01

## Step 5 - Domain Users & Join Workstation

1. On ad01, ADUC → Users → New User: `first.lastname-adm` → add to **Domain Admins**
2. Create non-privileged user: `first.lastname`
3. On wks01: change DNS to `10.0.5.5`
4. Verify: `nslookup yourname.local`
5. Join wks01 to `yourname.local` domain (use admin creds)
6. Reboot wks01
7. Log in as `yourname\first.lastname` (domain user)

## Step 6 - Linux Setup (dhcp01 - Rocky Linux)

1. In Proxmox, set dhcp01 NIC → your LAN segment
2. Use `nmtui` to set: IP `10.0.5.3`, GW `10.0.5.2`, DNS `10.0.5.5`, search domain `yourname.local`
3. Set hostname: `hostnamectl set-hostname dhcp01-yourname`
4. Create named user in wheel group: `useradd -G wheel youruser && passwd youruser`
5. Verify: `ping google.com`, `ping ad01`, `ping fw01`
6. On ad01: DNS Manager → add A + PTR records for `dhcp01` → `10.0.5.3`
7. From wks01: verify `ping dhcp01`

## Step 7 - DHCP Service

1. SSH into dhcp01 from ad01 using PowerShell
2. `sudo dnf install dhcp-server -y`
3. `sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak`
4. `sudo vi /etc/dhcp/dhcpd.conf` - configure:
   - domain-name: `yourname.local`
   - domain-name-servers: `10.0.5.5`
   - subnet `10.0.5.0` netmask `255.255.255.0`
   - range (your chosen scope)
   - option routers: `10.0.5.2`
5. `sudo systemctl start dhcpd`
6. `sudo systemctl enable dhcpd`
7. `sudo firewall-cmd --add-service=dhcp --permanent`
8. `sudo firewall-cmd --reload`
9. On wks01: change network adapter to "Obtain IP automatically"
10. Verify: `ipconfig /all` - DHCP server should be `10.0.5.3`

## Step 8 - Group Policy

### OU Structure
1. ADUC → right-click `yourname.local` → New OU: `SYS255`
2. Inside SYS255, create child OUs: `Accounts`, `Computers`, `Groups`
3. Create users Alice, Bob, Charlie in `SYS255\Accounts`
4. Drag WKS01 from default Computers to `SYS255\Computers`
5. Create global security group `custom-desktop` in `SYS255\Groups` - add Alice and Bob

### User GPO - Remove Recycle Bin
1. GPMC → right-click SYS255 OU → Create GPO: `sys255-desktop`
2. Security Filtering: add `custom-desktop`, remove `Authenticated Users`, add `Domain Computers`
3. Delegation → Advanced → Domain Computers: uncheck Apply Group Policy, check Deny
4. Edit GPO → User Config → Desktop → **Remove Recycle Bin icon** → Enabled
5. Test: log in as Alice on wks01

### Computer GPO - Disable Last Login
1. GPMC → right-click `SYS255\Computers` → Create GPO: `DisableLastLogin`
2. Security Filtering: apply to `Domain Computers` (not Authenticated Users)
3. Edit → Computer Config → Windows Settings → Security Settings → Local Policies → Security Options → **Do not display last user name** → Enabled
4. On wks01 (elevated): `gpupdate /force`
5. Sign out - login screen should not show last user