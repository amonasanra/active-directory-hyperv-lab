# active-directory-hyperv-lab
An isolated Windows Server 2022 and Windows 11 Enterprise Active Directory home lab built in Hyper-V, featuring automated client deployment, static networking, and domain user management.
# Enterprise Active Directory & Windows 11 Sandbox Lab
An isolated, secure enterprise network environment engineered within Microsoft Hyper-V to simulate real-world Corporate Identity & Access Management (IAM), network segregation, and endpoint provisioning.

## 🗺️ Architectural Overview
This sandbox environment consists of a secure internal virtual switch with zero external WAN routing, enforcing strict boundaries between the production host machine and the lab environment.

* **Domain Controller (DC-01):** Windows Server 2022 Standard Evaluation
  * **Role:** Active Directory Domain Services (AD DS), DNS Server
  * **Domain:** `apexbank.local`
  * **Static IP:** `192.168.10.10`
  * **Subnet Mask:** `255.255.255.0`
* **Workstation (Workstation-01):** Windows 11 Enterprise Evaluation
  * **Role:** Domain-joined corporate endpoint
  * **Static IP:** `192.168.10.20`
  * **Preferred DNS:** `192.168.10.10`

---

## 🚀 Key Engineering Milestones & Engineering Solutions
Building this lab required resolving several architectural roadblocks native to modern virtualized deployments:

### 1. Isolated Virtual Media Alignment
* **Challenge:** Overcoming Hyper-V boot traps where target client VMs loop back into alternative storage images.
* **Solution:** Standardized local directory structures (`C:\HyperV-Labs\`) to host distinct client and server ISO evaluation binaries, forcing clean boot-timing captures.

### 2. Modern OS Virtual Compliance (TPM 2.0 & Secure Boot)
* **Challenge:** Windows 11 environment checks halting virtual installations by default.
* **Solution:** Configured Hyper-V Generation 2 advanced properties, explicitly injecting virtual Trusted Platform Module (vTPM) chips into the hardware profile.

### 3. Air-Gapped OOBE Network Provisioning
* **Challenge:** Windows 11 setup stalling indefinitely due to the absence of internet routing (Error `0xe0000100`).
* **Solution:** Injected an administrative shell bypass during the Out-of-Box Experience (`OOBE\BYPASSNRO`), cutting out external Microsoft Account dependencies to instantiate a clean local baseline image.

### 4. Advanced Network Provisioning & Security Hardening
* **Challenge:** Legacy Windows 11 interface abstraction hiding traditional network adapter properties, combined with default Server ICMP blocking policies preventing workstation handshake verification.
* **Solution:** Bypassed the Settings application using legacy administrative control runpaths (`ncpa.cpl`) and enabled scoped File and Printer Sharing rules via PowerShell on the Domain Controller to allow monitored ICMPv4 communication.

### 5. IAM & Credential Lifecycle Administration
* **Challenge:** Managing default Active Directory password enforcement flags and mitigating Hyper-V Enhanced Session RDP Group Policy blocks on non-administrative domain user accounts.
* **Solution:** Managed user object attributes within Active Directory Users and Computers (ADUC) for initial login state customization, and toggled environment virtualization down to Basic Session terminal mode to satisfy workstation physical console security parameters.

---

## 🛠️ Skills Demonstrated
* Virtualization Architecture (Hyper-V Gen 2, Virtual Switches)
* Windows Server Administration & Domain Design (AD DS, DNS)
* Identity and Access Management (IAM / User Provisioning)
* Enterprise Security Policy Troubleshooting (Firewall ICMP Filtering, RDP Group Policies)
* OS Deployment Engineering (OOBE Bypass, Storage Partitioning)
