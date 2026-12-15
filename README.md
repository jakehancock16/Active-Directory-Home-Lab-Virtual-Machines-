<h1>Active Directory Home Lab(Virtual Machines)</h1>


<h2>Description</h2>
This lab is a small corporate network utilizing Active Directory on a Windows Server 2025 Directory Controller and a client PC running on Windows 11. Both are type 2 VMs running through VirtualBox. I set up routing, DHCP, and DNS through the Directory Controller. I went into this lab with a scenario in mind in which this network only needs 50 available host addresses. The organization also wants to conserve IP addresses as much as possible. 
<br />


<h2>Utilities Used</h2>

- <b>VirtualBox</b> 

<h2>Environments Used </h2>

- <b>Windows 11</b> (64-bit)
- <b>Windows Server 2025</b> (64-bit)

<h2>Lab walk-through:</h2>

<p align="center">
<img src="https://i.imgur.com/itK0li9.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Here I am creating the for the Directory Controller VM. I allocate 4GB of RAM and four CPU cores as this is more than enough for the lab. I also ensure EFI, TPM 2.0, and Secure Boot are all enabled. The client PC will share these settings.  <br/>
<br />
<br />
<img src="https://i.imgur.com/9rsQ8AZ.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I enable two network adapters. One is set up for NAT, as it will be the connection to the internet. The second adapter is internal and will act as the default gateway for the internal network.  <br/>
<br />
<br />
<img src="https://i.imgur.com/LtFhGZL.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
After installing Windows Server and creating the built-in administrator account, I check the network adaptors to determine which one is the internal adapter. "Ethernet 2" shows an APIPA address, and "Ethernet" has an IP address within the private IPv4 range. "Ethernet 2" is the internal adapter. I renamed the network adapters to "Internal" and "Internet" so they can be easily identified. 
<br />
<br />
<img src="https://i.imgur.com/gqx5tCs.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
As this network only needs 50 host addresses, I elect to use a /26 netmask for the internal network as this allows 62 host addresses. I assigned the first available address within the 192.168.0.0/26 range. I also used the loopback address for the DNS server because the DC will be the DNS server for the internal network. 
<br />
<br />
<img src="https://i.imgur.com/2kNXKLU.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
After Installing Active Directory Domain Services from the Server Manager, I created a new domain called "jhdomain.com". I also changed the hostname of this PC to "DC".
<br />
<br />
<img src="https://i.imgur.com/LHnvT8X.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I created two new Organizational Units called "_ADMINS" and "_USERS". I then created my own admin account under _ADMINS and granted membership to the Domain Admins group.
<br />
<br />
<img src="https://i.imgur.com/RFJhsXX.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I created user account under _USERS called "Tom Simmons". This will be the user account assigned to the client PC. 
<br />
<br />
<img src="https://i.imgur.com/KoLxwL2.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I installed Routing and Remote Access Server and configured NAT Overload for the internal network.  
<br />
<br />
<img src="https://i.imgur.com/csKzPWS.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I installed DHCP and set the scope with the maximum available host addresses for this subnetwork.  
<br />
<br />
<img src="https://i.imgur.com/QVSbt2C.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I set an address exclusion range for the first 10 available addresses. These addresses can be reserved for future use. This allows 52 addresses that can be assigned to users. In a real network I would want to allow for more potential growth, but for a home lab this is sufficient. I also set the default gateway as 192.168.0.1.
<br />
<br />
<img src="https://i.imgur.com/bScFc6P.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I made the client PC VM with the same settings as the DC except I allowed only one internal network adapter. 
<br />
<br />
<img src="https://i.imgur.com/ebuRcIq.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
After installing Windows 11 on the new VM, I created a local user account, renamed the hostname to "Client1", and joined the domain. 
<br />
<br />
<img src="https://i.imgur.com/bVgXVba.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
ipconfig /all shows that DHCP was successful and the client PC received the first IP address allowed in the DHCP pool.  
<br />
<br />
<img src="https://i.imgur.com/6qejwvh.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
internet connectivity and DNS resolution pings are both successful.   
<br />
<br />
<img src="https://i.imgur.com/T6zDckh.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Tom Simmons account is successfully logged in on Client1   
<br />
<br />
<img src="https://i.imgur.com/4pnFtRI.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Active Directory Computers Client1 and DHCP address lease associated with Client1.   
<br />
<br />
</p>
