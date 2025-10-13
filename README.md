# Azure Lab

## Objective
Learn core Microsoft Azure fundamentals by creating and managing basic cloud resources.  
This lab demonstrates how to create **Resource Groups**, **Storage Accounts**, and **Virtual Machines** (Windows and Linux), then observe and analyze network traffic between them using **Wireshark** and **PowerShell**.

---

## Environment / Prerequisites
- Microsoft Azure subscription  
- Windows 10 host PC with RDP access  
- Private virtual network for both VMs  
- PowerShell and Wireshark installed on the Windows VM  

---

## Tools Used
- **Microsoft Azure Portal** – Resource creation and management  
- **Microsoft PowerShell** – Command-line connectivity testing  
- **Remote Desktop Connection (RDP)** – VM remote access  
- **Wireshark** – Network traffic capture and protocol analysis  

---

## Environments Used
- **Windows 10 (22H2)**  
- **Azure Virtual Machines** (Windows Server & Ubuntu Linux)  

---

## Demo: Step-by-Step Walkthrough

### Step 1 — Create Resource Group and Storage Account
1. In the **Azure Portal**, go to **Resource Groups → Create**.  
   - Name: `azure-lab-rg`  
   - Region: your preferred Azure region  
   - **Review + Create → Create**  
   ![Create Resource Group 1](https://i.imgur.com/geciewC.png)

2. Next, **Storage Accounts → Create**  
   - Resource Group: `azure-lab-rg`  
   - Storage Account name: unique (e.g., `azlabstorage01`)  
   - Region: same as resource group  
   - Leave defaults → **Review + Create → Create**  
   ![Create Storage Account](https://i.imgur.com/EvGU7Cz.png)

3. Verify deployment succeeded.  
   ![Deployment Completed](https://i.imgur.com/Oo4aNja.png)

4. Test by uploading a text file → edit and verify changes.  
   ![Upload File](https://i.imgur.com/ZMVyBQF.png)  
   ![Edit File](https://i.imgur.com/bmw1cbx.png)  
   ![Storage Overview](https://i.imgur.com/ZhgAL37.png)

---

### Step 2 — Create Windows and Linux Virtual Machines
1. **Virtual Machines → Create → Azure VM**  
   - Name: `WinVM`  
   - Image: Windows 10 Pro  
   - Resource Group: `azure-lab-rg`  
   - Size: `Standard_B1s` or similar  
   - Auth: username/password  
   - Networking: existing VNet from Step 1  
   ![Create Windows VM](https://i.imgur.com/kXfVOKZ.png)

2. Create Ubuntu VM  
   - Name: `UbuntuVM`  
   - Image: Ubuntu Server 20.04 LTS  
   - Same VNet/subnet as `WinVM`  
   ![Create Ubuntu VM](https://i.imgur.com/a4hQJ7X.png)

3. Verify both VMs deployed successfully and on same network.  
   ![Ubuntu Deployment](https://i.imgur.com/odyL73Y.png)  
   ![Same Network](https://i.imgur.com/d7PqW7i.png)

---

### Step 3 — Connect to Windows VM and Install Wireshark
1. Copy `WinVM` public IP → open **Remote Desktop Connection** on local PC → login.  
   ![RDP Connect](https://i.imgur.com/S4zc5NL.png)  
   ![RDP Success](https://i.imgur.com/nl7OxMS.jpeg)

2. Inside VM → install **Wireshark** to monitor network traffic.  
   ![Wireshark Install](https://i.imgur.com/XkzqHaV.png)

3. Begin capturing packets to observe live data.  
   ![Wireshark Capture](https://i.imgur.com/NlHMqQD.png)

---

# Virtual Machines Setup & Network Traffic Analysis

This repository demonstrates the creation of **Windows** and **Ubuntu (Linux)** virtual machines, along with ICMP, SSH, DHCP, DNS, and RDP traffic monitoring using Wireshark and PowerShell.

---

<details>
<summary><strong>Windows VM Setup</strong></summary>

<img src="https://i.imgur.com/kXfVOKZ.png" alt="Windows VM Setup" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>Ubuntu VM Setup</strong></summary>

### Creating the VM
<img src="https://i.imgur.com/a4hQJ7X.png" alt="Creating Ubuntu VM" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Successful Deployment
<img src="https://i.imgur.com/odyL73Y.png" alt="Ubuntu VM Deployed" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>Network Connectivity Verification</strong></summary>

### Confirming Both VMs are on the Same Network
<img src="https://i.imgur.com/d7PqW7i.png" alt="VMs on Same Network" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Connecting to Windows VM via Remote Desktop
<img src="https://i.imgur.com/S4zc5NL.png" alt="Remote Desktop Connection" style="max-width:100%; height:auto; display:block; margin:auto;" />

**Connection Successful:**
<img src="https://i.imgur.com/nl7OxMS.jpeg" alt="Connection Successful" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>Traffic Monitoring</strong></summary>

### Installing Wireshark on Windows VM
<img src="https://i.imgur.com/XkzqHaV.png" alt="Installing Wireshark" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Inspecting Network Packets
<img src="https://i.imgur.com/NlHMqQD.png" alt="Inspecting Packets" style="max-width:100%; height:auto; display:block; margin:auto;" />

### ICMP Traffic Filtering
*No ICMP traffic captured at this time.*
<img src="https://i.imgur.com/x02Y5mH.png" alt="ICMP Traffic Filtered" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Pinging Ubuntu VM via PowerShell
<img src="https://i.imgur.com/G6KYBHx.png" alt="Ping Ubuntu VM" style="max-width:100%; height:auto; display:block; margin:auto;" />

**Ping Results:**
<img src="https://i.imgur.com/CXxVrny.png" alt="Ping Results" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>Configuring Firewall in Network Security Group</strong></summary>

### Initiating Continuous Ping from Windows VM
<img src="https://i.imgur.com/7B20qxD.png" alt="Continuous Ping" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Blocking Inbound Traffic to Ubuntu VM
<img src="https://i.imgur.com/O9KLVSm.png" alt="Disabling Inbound Traffic" style="max-width:100%; height:auto; display:block; margin:auto;" />

**Confirmation of Firewall Blocking:**
<img src="https://i.imgur.com/8XYhUqO.png" alt="Firewall Success" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>SSH Traffic Monitoring (TCP 22)</strong></summary>

### Filtering for SSH Traffic (Before Connection)
*No SSH traffic captured.*
<img src="https://i.imgur.com/OVQ4men.png" alt="SSH Filter Empty" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Establishing SSH Connection to Ubuntu VM
<img src="https://i.imgur.com/m9E4HZO.png" alt="SSH Connection" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Captured SSH Traffic
<img src="https://i.imgur.com/BBX9lKa.png" alt="SSH Traffic Captured" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>DHCP Traffic Monitoring (UDP 67 & 68)</strong></summary>

### Filtering for DHCP Traffic
*No DHCP traffic captured initially.*
<img src="https://i.imgur.com/jl1fmOY.png" alt="DHCP Filter Empty" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Running PowerShell Script to Obtain DHCP Release
<img src="https://i.imgur.com/3sNFqLe.png" alt="DHCP Release" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>DNS Traffic Monitoring (TCP & UDP 53)</strong></summary>

### Capturing DNS Queries
*Example: Resolving `Instagram.com`*
<img src="https://i.imgur.com/WC7fC69.png" alt="DNS Traffic" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary><strong>RDP Traffic Monitoring (TCP 3389)</strong></summary>

### Filtering RDP Traffic via Wireshark
<img src="https://i.imgur.com/CLVrXgG.png" alt="RDP Traffic" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>