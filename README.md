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
- **Windows 10** (22H2)  
- **Azure Virtual Machines** (Windows Server & Ubuntu Linux)  

---

## Demo: Step-by-Step Walkthrough

### Step 1 — Create Resource Group and Storage Account
1. In the **Azure Portal**, navigate to **Resource Groups → Create**.  
   - Resource Group name: `azure-lab-rg`  
   - Region: your preferred Azure region  
   - Click **Review + Create**, then **Create**.  
   ![Create Resource Group 1](https://i.imgur.com/geciewC.png)

2. Once the resource group is ready, go to **Storage accounts → Create**.  
   - Resource Group: `azure-lab-rg`  
   - Storage Account name: unique (e.g. `azlabstorage01`)  
   - Region: same as the resource group  
   - Leave default performance, redundancy, and networking settings  
   - Click **Review + Create → Create**.  
   ![Create Resource Group 2](https://i.imgur.com/EvGU7Cz.png)

3. Verify the deployment succeeded.  
   ![Deployment Completed](https://i.imgur.com/Oo4aNja.png)

4. Test the storage account by uploading a small text file:
   - Go to **Containers → + Container → Upload**.  
   - Upload a `.txt` file, then edit it directly in the Azure portal.  
   - Verify the edited text reflects when reopened.  
   ![Upload File](https://i.imgur.com/ZMVyBQF.png)  
   ![Edit File](https://i.imgur.com/bmw1cbx.png)  
   ![Storage Overview](https://i.imgur.com/ZhgAL37.png)

---

### Step 2 — Create Windows and Linux Virtual Machines
1. In Azure Portal → **Virtual Machines → Create VM**.  
   - Name: `WinVM`  
   - Image: **Windows 10 Pro**  
   - Resource Group: `azure-lab-rg`  
   - Size: `Standard_B1s` (or similar small instance)  
   - Authentication: username/password  
   - Networking: create or select an existing virtual network  
   ![Create Windows VM](https://i.imgur.com/kXfVOKZ.png)

2. Create a second VM for Linux:
   - Name: `UbuntuVM`  
   - Image: **Ubuntu Server 20.04 LTS**  
   - Use the same virtual network/subnet as `WinVM`.  
   ![Create Ubuntu VM](https://i.imgur.com/a4hQJ7X.png)

3. Confirm successful deployment for both VMs.  
   ![Ubuntu Deployment](https://i.imgur.com/odyL73Y.png)

4. Check both machines appear in the same network in the **Azure Virtual Network Overview**.  
   ![Same Network](https://i.imgur.com/d7PqW7i.png)

---

### Step 3 — Connect to the Windows VM and Install Wireshark
1. From the Azure Portal, copy the **Public IP** of `WinVM`.  
2. Open **Remote Desktop Connection** on your local PC → connect with the VM’s IP and credentials.  
   ![RDP Connection](https://i.imgur.com/S4zc5NL.png)  
   ![RDP Success](https://i.imgur.com/nl7OxMS.jpeg)

3. Inside the Windows VM, install **Wireshark** to monitor live network traffic.  
   ![Wireshark Install](https://i.imgur.com/XkzqHaV.png)

4. Begin capturing packets and observe the live data moving across the network.  
   ![Wireshark Capture](https://i.imgur.com/NlHMqQD.png)

---

### Step 4 — Test ICMP (Ping) Traffic
1. In Wireshark, apply the filter `icmp` to capture only ICMP traffic.  
   ![ICMP Filter](https://i.imgur.com/x02Y5mH.png)

2. Open **PowerShell** on the Windows VM → run:  
   ```powershell
   ping <UbuntuVM private IP>