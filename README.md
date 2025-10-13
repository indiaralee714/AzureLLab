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

### Step 4 — Test ICMP (Ping) Traffic
1. In Wireshark, filter for `icmp`.  
   ![ICMP Filter](https://i.imgur.com/x02Y5mH.png)

2. In PowerShell on Windows VM:  
   ```powershell
   ping <UbuntuVM private IP>