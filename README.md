
# 🛡️ Isolated Cloud Infrastructure: The "Secure Storage Airlock"

<div align="center">

![Azure VNet](https://img.shields.io/badge/Azure_VNet-Hub_%26_Spoke-0089D6?style=plastic&logo=microsoftazure&logoColor=white)
![Azure Bastion](https://img.shields.io/badge/Azure_Bastion-Secure_Access-0089D6?style=plastic&logo=microsoftazure&logoColor=white)
![Azure Private Link](https://img.shields.io/badge/Private_Link-Zero_Trust-00549A?style=plastic&logo=microsoftazure&logoColor=white)
![Ubuntu Linux](https://img.shields.io/badge/Ubuntu_Linux-Jumpbox-E95420?style=plastic&logo=ubuntu&logoColor=white)

</div>

> **Mission Objective:** Completely eliminate public internet exposure for sensitive cloud data. This project demonstrates strict **Zero-Trust network architecture** by using Private Endpoints and a centralized Bastion host to create an impenetrable, private routing environment over the Microsoft backbone.

---

## 🎥 Project Demonstration (The Network Proof)

**What you are watching:** A live demonstration of network isolation. I attempt to resolve the storage account from the public internet and receive a standard public IP. Then, I securely tunnel into the isolated Spoke network using Azure Bastion. From the internal Linux terminal, the exact same DNS query successfully resolves to a highly secure, private `10.1.2.x` IP address, proving the public doors are fully locked.

Click the image below to watch a live demonstration of the Secure Storage Airlock ⬇️

[![Watch the Azure Secure Storage Airlock Demonstration](thumbnail.jpg)](https://youtu.be/rU2i18slCFk)
---

## 🏗️ Architecture & Workflow

**The Secure Routing Flow:** `Public Internet` ➡️ `Azure Bastion (Hub)` ➡️ `VNet Peering` ➡️ `Ubuntu Jumpbox (Spoke)` ➡️ `Private Endpoint` ➡️ `Azure Storage`

### 🧠 How It Works (The "Bank Vault" Analogy)
Think of this Hub-and-Spoke architecture like a highly secure, underground bank vault.

1. 🏦 **The Front Lobby (Hub Network):** You cannot walk straight into the vault from the street. You must enter the main lobby and verify your identity with the security guard (**Azure Bastion**).
2. 🌉 **The Secure Hallway (VNet Peering):** Once verified, the guard escorts you down a private, internal employee hallway connecting the lobby to the back rooms. 
3. 🚪 **The Control Room (Spoke Jumpbox):** You arrive at a secure, windowless control room (**Ubuntu Linux VM**). This room has no public doors or outside internet access. 
4. 🗄️ **The Vault (Private Endpoint & Storage):** From this secure room, you access the final vault (**Azure Storage**). Because we installed a **Private Endpoint**, the vault only accepts connections originating from inside this specific building. Anyone trying to break in from the outside street is instantly blocked by the concrete walls.

---

## 📄 The Network Verification (Artifacts)

In cloud security, you do not just assume a resource is private; you must prove it via DNS resolution. 

During the recorded test, I utilized standard network engineering commands (`nslookup`) to verify the traffic routing behavior:

* 🛑 **Public Internet Query:** Resolves to `52.239.x.x` (Standard Microsoft Public IP). Access is explicitly **Denied** by the Azure Firewall rules.
* ✅ **Internal Bastion Query:** Resolves to `10.1.2.4` (Internal Spoke Subnet IP). Access is seamlessly **Granted** via the Private Link and Private DNS Zone.

