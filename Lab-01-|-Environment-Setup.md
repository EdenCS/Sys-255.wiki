<!DOCTYPE html>
<html>
<body>

<h1>Lab 01 | Environment Setup</h1>

<hr>

<h3>fw01 (PfSense Firewall)</h3>

<p><b>Network Adapters in Proxmox:</b></p>
<ul>
    <li>net0 → WAN </li>
    <li>net1 → LAN </li>
</ul>

<p><b>WAN Interface:</b></p>
<ul>
    <li>IP: 10.0.17.1XX (your assigned IP)</li>
    <li>Subnet: /24</li>
    <li>Gateway: 10.0.17.2</li>
    <li>DNS: 10.0.17.2</li>
</ul>

<p><b>LAN Interface:</b></p>
<ul>
    <li>IP: 10.0.5.2</li>
    <li>Subnet: /24</li>
    <li>Gateway: fw01</li>
</ul>


<h3>Commands Used</h3>
<ul>
    <li><b>ping</b>
    <li><b>tracert</b
    <li><b>ipconfig</b>
    <li><b>whoami</b>
    <li><b>hostname</b>
</ul>

<hr>

<h2>Tech Terms</h2>

<h3>1. PfSense</h3>
<p>Pfsense is free and used as a network firewall distro and based on FREEBSD as well, and has a web interface that you can interact with that is super helpful I should check this out more and see what the webui can do as well as what is possible with pfsense! </p>
<p>Source: <a href="https://www.pfsense.org/about-pfsense/">https://www.pfsense.org/about-pfsense/</a></p>

<h3>2. WAN (Wide Area Network)</h3>
<p>A WAN is a collection of local area networks. It is a network of networks there a couple different types such as a software-defined WAN. You want to put a firewall inbetween the WAN and LAN in order to keep bad things out kind of like a guard at a gate</p>
<p>Source: <a href="https://www.cisco.com/c/en/us/products/switches/what-is-a-wan-wide-area-network.html">https://www.cisco.com/c/en/us/products/switches/what-is-a-wan-wide-area-network.html</a></p>

<h3>3. DHCP (Dynamic Host Configuration Protocol)</h3>
<p>DHCP automatically assigns IP addresses to devices on a network. This service made network admins lives easier by not needing to configure every device manually and allows devices to more easily be added or removed where the DHCP server assigns a device an address it is a big headache saver although in certain situations you still might rather have a manual setup rather than relying on a DHCP server </p>
<p>Source: <a href="https://www.efficientip.com/what-is-dhcp-and-why-is-it-important/">https://www.efficientip.com/what-is-dhcp-and-why-is-it-important/</a></p>

