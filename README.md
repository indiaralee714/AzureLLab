<h1>Azure Fundamentals Lab</h1>

<h2>Description</h2>
A hands-on lab completed as part of my Azure Fundamentals training.  
This project demonstrates the deployment and management of core Azure resources — including Resource Groups, Storage Accounts, Virtual Machines (Windows and Linux), and Network Security Groups — while monitoring traffic using Wireshark and PowerShell commands.
<br />

<h2>Tools & Utilities Used</h2>

- <b>Microsoft Azure Portal</b>  
- <b>PowerShell</b>  
- <b>Remote Desktop Connection (RDP)</b>  
- <b>Wireshark (Protocol Analyzer)</b>

<h2>Environments Used</h2>

- <b>Windows 10 (22H2)</b>  
- <b>Azure Virtual Machines (Windows Server & Ubuntu Linux)</b>

---

<h2>Section 1: Creating Resource Groups & Storage Accounts</h2>

<p align="center">
<b>Creating a Resource Group</b><br/>
<img src="https://i.imgur.com/geciewC.png" height="80%" width="80%" alt="Create Resource Group Step 1"/><br/>
<img src="https://i.imgur.com/EvGU7Cz.png" height="80%" width="80%" alt="Create Resource Group Step 2"/><br/>
<i>Created a new Azure Resource Group to logically contain all lab resources.</i>
</p>

<p align="center">
<b>Creating a Storage Account</b><br/>
<img src="https://i.imgur.com/3J2oSgy.png" height="80%" width="80%" alt="Storage Account Basics"/><br/>
<i>Configured a Storage Account with default options (LRS redundancy).</i><br/><br/>
<img src="https://i.imgur.com/Oo4aNja.png" height="80%" width="80%" alt="Deployment Complete"/><br/>
<i>Deployment completed successfully in Azure Portal.</i><br/><br/>
<img src="https://i.imgur.com/ZMVyBQF.png" height="80%" width="80%" alt="Upload to Blob Storage"/><br/>
<i>Uploaded sample text files to Blob Storage and confirmed content accessibility.</i><br/><br/>
<img src="https://i.imgur.com/bmw1cbx.png" height="80%" width="80%" alt="Editing Blob Content"/><br/>
<i>Edited the text file directly in Blob Storage to verify content synchronization.</i><br/><br/>
<img src="https://i.imgur.com/ZhgAL37.png" height="80%" width="80%" alt="Storage Account Overview"/><br/>
<i>Overview of the Storage Account and its associated containers.</i>
</p>

---

<h2>Section 2: Creating Virtual Machines & Examining ICMP Traffic</h2>

<p align="center">
<b>Deploying Windows and Ubuntu VMs</b><br/>
<img src="https://i.imgur.com/kXfVOKZ.png" height="80%" width="80%" alt="Windows VM Creation"/><br/>
<img src="https://i.imgur.com/a4hQJ7X.png" height="80%" width="80%" alt="Ubuntu VM Creation"/><br/>
<i>Created both Windows and Ubuntu (Linux) Virtual Machines within the same virtual network.</i><br/><br/>
<img src="https://i.imgur.com/d7PqW7i.png" height="80%" width="80%" alt="Network View"/><br/>
<i>Verified both VMs were deployed on the same network for communication testing.</i><br/><br/>
<img src="https://i.imgur.com/S4zc5NL.png" height="80%" width="80%" alt="RDP Connection"/><br/>
<img src="https://i.imgur.com/nl7OxMS.jpeg" height="80%" width="80%" alt="Successful RDP Login"/><br/>
<i>Successfully connected to the Windows VM using Remote Desktop.</i><br/><br/>
<img src="https://i.imgur.com/XkzqHaV.png" height="80%" width="80%" alt="Wireshark Installation"/><br/>
<i>Installed Wireshark within the Windows VM to capture and analyze network packets.</i><br/><br/>
<img src="https://i.imgur.com/NlHMqQD.png" height="80%" width="80%" alt="Packet Capture"/><br/>
<i>Live packet capture displaying network communication between virtual machines.</i><br/><br/>
<img src="https://i.imgur.com/x02Y5mH.png" height="80%" width="80%" alt="ICMP Filter"/><br/>
<i>Filtered ICMP traffic showing no active requests before initiating a ping test.</i><br/><br/>
<img src="https://i.imgur.com/G6KYBHx.png" height="80%" width="80%" alt="Ping Command"/><br/>
<img src="https://i.imgur.com/CXxVrny.png" height="80%" width="80%" alt="Ping Results"/><br/>
<i>Executed a PowerShell ping from the Windows VM to the Ubuntu VM, confirming successful ICMP communication.</i>
</p>

---

<h2>Section 3: Configuring a Firewall via Network Security Group (NSG)</h2>

<p align="center">
<img src="https://i.imgur.com/7B20qxD.png" height="80%" width="80%" alt="Continuous Ping"/><br/>
<i>Continuous ping initiated from the Windows VM to the Ubuntu VM.</i><br/><br/>
<img src="https://i.imgur.com/O9KLVSm.png" height="80%" width="80%" alt="Disable Inbound Traffic"/><br/>
<img src="https://i.imgur.com/D5FhsuO.png" height="80%" width="80%" alt="NSG Rule Update"/><br/>
<i>Modified NSG rules to block inbound ICMP traffic from Windows VM to Ubuntu VM.</i><br/><br/>
<img src="https://i.imgur.com/8XYhUqO.png" height="80%" width="80%" alt="Ping Timeout"/><br/>
<i>Ping requests timed out, confirming that the firewall rule was successfully applied.</i>
</p>

---

<h2>Section 4: Observing Common Network Traffic Protocols</h2>

<p align="center">
<b>SSH (TCP 22)</b><br/>
<img src="https://i.imgur.com/OVQ4men.png" height="80%" width="80%" alt="SSH Filter"/><br/>
<i>Filtered SSH traffic — no packets displayed prior to connection.</i><br/><br/>
<img src="https://i.imgur.com/m9E4HZO.png" height="80%" width="80%" alt="SSH Connection"/><br/>
<img src="https://i.imgur.com/BBX9lKa.png" height="80%" width="80%" alt="SSH Captured Packets"/><br/>
<i>Established SSH connection to Ubuntu VM via PowerShell and observed corresponding TCP 22 packets in Wireshark.</i><br/><br/>

<b>DHCP (UDP 67 & 68)</b><br/>
<img src="https://i.imgur.com/jl1fmOY.png" height="80%" width="80%" alt="DHCP Filter"/><br/>
<i>No DHCP traffic initially observed.</i><br/><br/>
<img src="https://i.imgur.com/3sNFqLe.png" height="80%" width="80%" alt="DHCP Renew"/><br/>
<i>Executed PowerShell script to renew DHCP lease; confirmed new DHCP activity in Wireshark.</i><br/><br/>

<b>DNS (TCP/UDP 53)</b><br/>
<img src="https://i.imgur.com/WC7fC69.png" height="80%" width="80%" alt="DNS Query"/><br/>
<i>Used PowerShell to perform a DNS query for Instagram.com, observing resolution packets via Wireshark.</i><br/><br/>

<b>RDP (TCP 3389)</b><br/>
<img src="https://i.imgur.com/CLVrXgG.png" height="80%" width="80%" alt="RDP Traffic"/><br/>
<i>Filtered for RDP traffic and confirmed active encrypted communication between local machine and Windows VM.</i>
</p>

---

<h2>Key Takeaways</h2>

- Gained practical experience deploying and managing core Azure resources.  
- Learned to monitor and analyze network traffic between VMs using Wireshark.  
- Understood how NSGs and firewall rules affect inbound and outbound traffic.  
- Observed common network protocols (ICMP, SSH, DHCP, DNS, RDP) within a cloud environment.  
- Strengthened PowerShell and Azure Portal navigation skills.

---

<h2>Next Steps</h2>

- Practice automating deployments with Azure CLI or ARM templates.  
- Explore Azure Role-Based Access Control (RBAC).  
- Build a multi-tier lab environment integrating Active Directory and Azure Networking.