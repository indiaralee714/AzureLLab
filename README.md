# Azure Virtual Machines Lab & Network Traffic Analysis

This repository contains a **personal lab I completed using Microsoft Azure**. The lab demonstrates the creation of **Windows** and **Ubuntu (Linux)** virtual machines, along with ICMP, SSH, DHCP, DNS, and RDP traffic monitoring using **Wireshark** and **PowerShell**.

---

## Table of Contents

1. [Windows VM Setup](#windows-vm-setup)
2. [Ubuntu VM Setup](#ubuntu-vm-setup)
3. [Network Connectivity Verification](#network-connectivity-verification)
4. [Traffic Monitoring](#traffic-monitoring)
5. [Configuring Firewall in Network Security Group](#configuring-firewall-in-network-security-group)
6. [SSH Traffic Monitoring (TCP 22)](#ssh-traffic-monitoring-tcp-22)
7. [DHCP Traffic Monitoring (UDP 67 & 68)](#dhcp-traffic-monitoring-udp-67--68)
8. [DNS Traffic Monitoring (TCP & UDP 53)](#dns-traffic-monitoring-tcp--udp-53)
9. [RDP Traffic Monitoring (TCP 3389)](#rdp-traffic-monitoring-tcp-3389)

---

> **Note:** This lab was conducted entirely in **Microsoft Azure**, and all virtual machines and network configurations were created within an Azure environment.

---

<details>
<summary id="windows-vm-setup"><strong>Windows VM Setup</strong></summary>

<img src="https://i.imgur.com/kXfVOKZ.png" alt="Windows VM Setup" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="ubuntu-vm-setup"><strong>Ubuntu VM Setup</strong></summary>

### Creating the VM
<img src="https://i.imgur.com/a4hQJ7X.png" alt="Creating Ubuntu VM" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Successful Deployment
<img src="https://i.imgur.com/odyL73Y.png" alt="Ubuntu VM Deployed" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="network-connectivity-verification"><strong>Network Connectivity Verification</strong></summary>

### Confirming Both VMs are on the Same Network
<img src="https://i.imgur.com/d7PqW7i.png" alt="VMs on Same Network" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Connecting to Windows VM via Remote Desktop
<img src="https://i.imgur.com/S4zc5NL.png" alt="Remote Desktop Connection" style="max-width:100%; height:auto; display:block; margin:auto;" />

**Connection Successful:**
<img src="https://i.imgur.com/nl7OxMS.jpeg" alt="Connection Successful" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="traffic-monitoring"><strong>Traffic Monitoring</strong></summary>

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
<summary id="configuring-firewall-in-network-security-group"><strong>Configuring Firewall in Network Security Group</strong></summary>

### Initiating Continuous Ping from Windows VM
<img src="https://i.imgur.com/7B20qxD.png" alt="Continuous Ping" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Blocking Inbound Traffic to Ubuntu VM
<img src="https://i.imgur.com/O9KLVSm.png" alt="Disabling Inbound Traffic" style="max-width:100%; height:auto; display:block; margin:auto;" />

**Confirmation of Firewall Blocking:**
<img src="https://i.imgur.com/8XYhUqO.png" alt="Firewall Success" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="ssh-traffic-monitoring-tcp-22"><strong>SSH Traffic Monitoring (TCP 22)</strong></summary>

### Filtering for SSH Traffic (Before Connection)
*No SSH traffic captured.*
<img src="https://i.imgur.com/OVQ4men.png" alt="SSH Filter Empty" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Establishing SSH Connection to Ubuntu VM
<img src="https://i.imgur.com/m9E4HZO.png" alt="SSH Connection" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Captured SSH Traffic
<img src="https://i.imgur.com/BBX9lKa.png" alt="SSH Traffic Captured" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="dhcp-traffic-monitoring-udp-67--68"><strong>DHCP Traffic Monitoring (UDP 67 & 68)</strong></summary>

### Filtering for DHCP Traffic
*No DHCP traffic captured initially.*
<img src="https://i.imgur.com/jl1fmOY.png" alt="DHCP Filter Empty" style="max-width:100%; height:auto; display:block; margin:auto;" />

### Running PowerShell Script to Obtain DHCP Release
<img src="https://i.imgur.com/3sNFqLe.png" alt="DHCP Release" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="dns-traffic-monitoring-tcp--udp-53"><strong>DNS Traffic Monitoring (TCP & UDP 53)</strong></summary>

### Capturing DNS Queries
*Example: Resolving `Instagram.com`*
<img src="https://i.imgur.com/WC7fC69.png" alt="DNS Traffic" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>

<details>
<summary id="rdp-traffic-monitoring-tcp-3389"><strong>RDP Traffic Monitoring (TCP 3389)</strong></summary>

### Filtering RDP Traffic via Wireshark
<img src="https://i.imgur.com/CLVrXgG.png" alt="RDP Traffic" style="max-width:100%; height:auto; display:block; margin:auto;" />

</details>