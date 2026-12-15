<h1>Active Directory Home Lab(Virtual Machines)</h1>


<h2>Description</h2>
This lab is a small corporate network utilizing Active Directory on a Windows Server 2025 domain controller and a client PC running Windows 11. Both are hosted on type 2 Virtual Machines(VMs) using VirtualBox. I configured routing, DHCP, and DNS through the domain controller. I built this lab around a scenario in which the network only needs 50 usable host addresses. The organization also wants to conserve IP addresses as much as possible. 
<br />


<h2>Utilities Used</h2>

- <b>VirtualBox</b> 

<h2>Environments Used </h2>

- <b>Windows 11</b> (64-bit)
- <b>Windows Server 2025</b> (64-bit)

<h2>Lab walk-through:</h2>

<p align="center">
<img src="https://i.imgur.com/itK0li9.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Here, I create the domain controller VM. I allocate 4GB of RAM and four CPU cores, which is more than enough for the lab. I also ensure EFI, TPM 2.0, and Secure Boot are all enabled. The client PC will share these settings.  <br/>
<br />
<br />
<img src="https://i.imgur.com/9rsQ8AZ.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I configured two network adapters. The first is configured for NAT, as it will provide connectivity to the internet. The second adapter is connected to the internal network and will act as the default gateway.  <br/>
<br />
<br />
<img src="https://i.imgur.com/LtFhGZL.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
After installing Windows Server and creating the built-in administrator account, I check the network adapters to identify the internal adapter. "Ethernet 2" has an APIPA address, while "Ethernet" has an IP address within the private IPv4 range. Therefore, "Ethernet 2" is the internal adapter. I renamed the network adapters to "Internal" and "Internet" to make them easier to identify. 
<br />
<br />
<img src="https://i.imgur.com/gqx5tCs.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
As this network only needs 50 host addresses, I chose to use a /26 netmask for the internal network. This allows 62 usable host addresses. I assigned the first available IP address within the 192.168.0.0/26 range. I also configured the loopback address as the DNS server because the domain controller(DC) will provide DNS services for the internal network. 
<br />
<br />
<img src="https://i.imgur.com/2kNXKLU.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
After Installing Active Directory Domain Services through Server Manager, I created a new domain named "jhdomain.com". I also changed the hostname of this PC to "DC".
<br />
<br />
<img src="https://i.imgur.com/LHnvT8X.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I created two new Organizational Units(OU) called "_ADMINS" and "_USERS". I then created my personal admin account in the "_ADMINS" OU and added it to the Domain Admins group.
<br />
<br />
<img src="https://i.imgur.com/RFJhsXX.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I created a new user account in the "_USERS" OU named "Tom Simmons". This will be the user account assigned to the client PC. 
<br />
<br />
<img src="https://i.imgur.com/KoLxwL2.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I installed Routing and Remote Access Server and configured NAT Overload for the internal network.  
<br />
<br />
<img src="https://i.imgur.com/csKzPWS.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I installed DHCP and configured the scope with the maximum available host IP addresses for this subnetwork.  
<br />
<br />
<img src="https://i.imgur.com/QVSbt2C.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I configured an address exclusion range for the first 10 available IP addresses. These addresses can be reserved for future use. This leaves 52 addresses that can be assigned to clients. In a production network, I may want to allocate more addresses for future growth, but this range is sufficient for a home lab. I also configured the default gateway as 192.168.0.1.
<br />
<br />
<img src="https://i.imgur.com/bScFc6P.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
I created the client PC VM using the same settings as the DC, except I configured it with only one internal network adapter. 
<br />
<br />
<img src="https://i.imgur.com/ebuRcIq.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
After installing Windows 11 on the new VM, I created a local user account, changed the hostname to "Client1", and joined the domain. 
<br />
<br />
<img src="https://i.imgur.com/bVgXVba.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
The ipconfig /all command shows that DHCP was successful and the client PC received the first available IP address in the DHCP pool.  
<br />
<br />
<img src="https://i.imgur.com/6qejwvh.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Internet connectivity and DNS resolution pings are both successful.   
<br />
<br />
<img src="https://i.imgur.com/T6zDckh.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Tom Simmons account is successfully logged in on Client1   
<br />
<br />
<img src="https://i.imgur.com/4pnFtRI.png" height="100%" width="100%" alt="Active Directory Home Lab"/>
Active Directory Computers Client1 and DHCP IP address lease associated with Client1.   
<br />
<br />
</p>
