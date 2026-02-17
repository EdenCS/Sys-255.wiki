
<img width="591" height="511" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/4eb11cd4-670b-4e45-a844-54b0a460ea87" />


# SYS-255 Rebuild Notes

## 1 - Firewall (fw01)

First thing to do is get the firewall going. In Proxmox, hook up net0 to the WAN and net1 to the LAN. Boot it up and double check that the MAC addresses match - vtnet0 should be WAN and vtnet1 should be LAN.

At the PfSense menu, pick option 1 to assign interfaces. No VLANs. Then option 2 to set the WAN IP to 10.0.17.107, gateway 10.0.17.2, DNS 10.0.17.2. No DHCP, no HTTP. Hit option 2 again for the LAN side - 10.0.5.2, no gateway here since the firewall IS the gateway. No DHCP, no HTTP.

## 2 - Windows Workstation (wks01)

Put wks01 on the LAN segment in Proxmox. Make a local admin account and rename the computer to wks01-eden.

Give it a static IP of 10.0.5.100, gateway 10.0.5.2, DNS 10.0.5.2. Try pinging google.com to make sure everything's working.

## 3 - Firewall Web Setup

On wks01, open a browser and go to https://10.0.5.2. You'll get a cert warning, just click through it. Log in with the default PfSense creds.

In the wizard, set hostname to fw01-eden, domain to eden.local, and DNS to 8.8.8.8. On the WAN page, uncheck "Block private networks from entering via WAN" - easy to forget this one. Set a password and finish up.

Back on the fw01 console, use option 8 to get a shell and ping champlain.edu to make sure it works.

## 4 - Active Directory and DNS (ad01)

Put ad01 on the LAN in Proxmox. Set the IP to 10.0.5.5, gateway 10.0.5.2, and DNS to 10.0.5.2 for now. Change the hostname to ad01-eden and reboot.

After it comes back, ping champlain.edu to check connectivity. Then open Server Manager, add the Active Directory Domain Services role. Check the auto-restart box and install.

When it finishes, promote it to a domain controller. New forest, name it eden.local. Set a DSRM password. There'll be a warning about the .local domain name - just ignore it and finish. It'll reboot.

After that, the DNS will automatically point to 127.0.0.1 (itself) which is normal.

Now set up DNS records. In DNS Manager, go to the forward lookup zone and add an A record for fw01 pointing to 10.0.5.2. Check the box to create the PTR record too. Then create a reverse lookup zone for network 10.0.5 and make sure both fw01 and ad01 have PTR records.

## 5 - Domain Users and Joining wks01

On ad01, open Active Directory Users and Computers. Make two accounts - first.lastname-adm (add this one to Domain Admins) and a regular first.lastname account.

Back on wks01, change the DNS to 10.0.5.5. This is important - it won't join the domain without it. Run nslookup eden.local to make sure it resolves. Then join the domain, reboot, and log in as eden\first.lastname.

## 6 - Linux (dhcp01)

Put dhcp01 on the LAN in Proxmox. Use nmtui to configure networking - IP 10.0.5.3, gateway 10.0.5.2, DNS 10.0.5.5, search domain eden.local. Set the hostname with hostnamectl set-hostname dhcp01-eden.

Make yourself a user account and add it to the wheel group so you have sudo access. Test pinging google.com, ad01, and fw01.

Don't forget to go back to ad01 and add A and PTR DNS records for dhcp01 at 10.0.5.3. Then from wks01, try pinging dhcp01 by name to confirm DNS works.

## 7 - DHCP

SSH into dhcp01 from ad01. Install the DHCP server with sudo dnf install dhcp-server -y.

Back up the default config file first, then edit /etc/dhcp/dhcpd.conf. Set the domain name to eden.local, DNS servers to 10.0.5.5, subnet to 10.0.5.0 with a 255.255.255.0 mask, pick a range for your scope, and set the router to 10.0.5.2.

Start it up and enable it so it runs on boot:
- sudo systemctl start dhcpd
- sudo systemctl enable dhcpd

Open the firewall for DHCP traffic - use --permanent or it won't stick after a reboot:
- sudo firewall-cmd --add-service=dhcp --permanent
- sudo firewall-cmd --reload

On wks01, switch the network adapter from static to automatic. Run ipconfig /all and confirm the DHCP server shows as 10.0.5.3.

## 8 - Group Policy

### Setting up the OU structure

In ADUC, right-click eden.local and make a new OU called SYS255. Inside that, create three child OUs - Accounts, Computers, and Groups.

Add users Alice, Bob, and Charlie under Accounts. Drag the WKS01 computer from the default Computers folder into the SYS255 Computers OU. Then make a security group called custom-desktop under Groups and add Alice and Bob to it. Not Charlie.

### Removing the Recycle Bin (User GPO)

Open Group Policy Management, right-click the SYS255 OU, and make a new GPO called sys255-desktop.

For security filtering - add custom-desktop, remove Authenticated Users, and add Domain Computers. Then under Delegation, go to Advanced and find Domain Computers. Uncheck Apply Group Policy and set it to Deny.

Edit the GPO and go to User Configuration, find the Desktop settings, and enable "Remove Recycle Bin icon from desktop." Log in as Alice on wks01 to test it.

### Hiding the Last Login (Computer GPO)

Right-click the SYS255 Computers OU and create a GPO called DisableLastLogin. Set security filtering to Domain Computers instead of Authenticated Users.

Edit it and go to Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options. Enable "Do not display last user name."

On wks01, open an elevated command prompt and run gpupdate /force. Sign out and the login screen shouldn't show who was last logged in.