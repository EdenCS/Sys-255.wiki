# DHCP Server Setup

## Prerequisites
- Windows Server (2016 or later)
- Static IPv4 address
- Admin account

## Steps

### 1. Install DHCP Role
```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
```

### 2. Authorize in Active Directory *(domain environments only)*
```powershell
Add-DhcpServerInDC -DnsName DHCP1.corp.contoso.com -IPAddress 10.0.0.3
```

### 3. Create a Scope
```powershell
Add-DhcpServerv4Scope -Name "Contoso network" -StartRange 10.10.10.100 -EndRange 10.10.10.200 -SubnetMask 255.255.255.0
```
I mainly used the offcial windows documention to do this -> https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell 