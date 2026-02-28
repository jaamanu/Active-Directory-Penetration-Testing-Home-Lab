# 🏢 Active Directory Penetration Testing Home Lab

![Lab Status](https://img.shields.io/badge/LAB-Online-brightgreen)
![Last Updated](https://img.shields.io/badge/Last%20Updated-March%202025-blue)

## 📌 Project Overview

This repository documents my journey of building and attacking a realistic corporate Active Directory environment. The lab simulates a small company network with common misconfigurations, allowing me to practice real-world penetration testing techniques in a safe, legal environment.

**Why this matters**: Active Directory is the backbone of modern corporate networks. Mastering AD enumeration, privilege escalation, and lateral movement is essential for any penetration tester or red teamer.

## 🎯 Learning Objectives

- Understand Active Directory architecture and authentication protocols
- Perform network enumeration and reconnaissance
- Execute common AD attack vectors (Kerberoasting, Pass-the-Hash, DCSync)
- Use BloodHound to map attack paths
- Document findings professionally

## 🏗️ Lab Architecture

### Network Diagram
[Attacker Machine] --- (NAT Network) --- [Domain Controller]
(Kali Linux) (Windows Server 2022)
|
[Workstation 1]
(Windows 10)

# Active-Directory-Penetration-Testing-Home-Lab
This repository documents my journey of building and attacking a realistic corporate Active Directory environment. The lab simulates a small company network with common misconfigurations, allowing me to practice real-world penetration testing techniques in a safe, legal environment.



### Domain Information
- **Domain Name**: `AshantiPlatinum.local`
- **Domain Controller IP**: 192.168.100.10
- **Workstation IP Range**: 192.168.100.50-60
- **Attacker IP**: 192.168.100.100

### Virtual Machines
| Machine | OS | Purpose | Credentials |
|---------|-----|---------|-------------|
| DC-01 | Windows Server 2022 | Domain Controller | Administrator:Ashanti@1979|
| WS-01 | Windows 10 | Standard user workstation | jamanu:Platinum@2026! |
| WS-02 | Windows 10 | Developer workstation | jdigson:InternalP@ss2027 |
| KALI | Kali Linux | Attack platform | kali:kali |

## 🛠️ Tools Used

- **Virtualization**: VMware Workstation Pro
- **Enumeration**: Nmap, BloodHound, PowerView, SharpHound
- **Exploitation**: Impacket toolkit, Mimikatz, CrackMapExec
- **Cracking**: Hashcat, John the Ripper
- **Traffic Analysis**: Wireshark, tcpdump

## 🚀 Setup Instructions

### Prerequisites
- 16GB+ RAM (32GB recommended)
- 100GB free disk space
- Vmaware or Virtualization software (free downloads)

### Step 1: Install Virtual Machines
```bash
# Download evaluation copies from Microsoft
- Windows Server 2022: https://www.microsoft.com/en-us/evalcenter/
- Windows 10: https://www.microsoft.com/en-us/software-download/
- Kali Linux: https://www.kali.org/get-kali/
