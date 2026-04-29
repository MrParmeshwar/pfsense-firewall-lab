# 🛡️ pfSense Firewall Deployment on Legacy Enterprise Hardware

Hands-on pfSense firewall deployment on legacy enterprise hardware with real-world troubleshooting and hardware-level fixes.

> ⚠️ This project was done as part of hands-on learning using real legacy server hardware.

---

## 📌 Introduction

## 🖥️ Lab Setup

## ⚙️ Installation Process

## ⚠️ Problems Faced

## 🔧 Troubleshooting & Fixes

## 📸 Hardware Workaround

## 🎥 Demo Video

## ✅ Final Outcome

## 📚 Key Learnings

## 🧠 Skills Gained



## 📌 Introduction

I started this project to gain hands-on experience with pfSense firewall on real hardware instead of using a virtual machine. I wanted to understand how firewall deployment actually works in a real-world scenario, especially on older enterprise servers.

The goal was to take available legacy hardware and convert it into a working firewall for my lab environment. During this process, I faced multiple hardware and network-related challenges, which helped me understand troubleshooting in a practical way.

## 🖥️ Lab Setup

### 🔹 Hardware Used
- IBM System x3250 M4 (initial setup attempt)
- HP ProLiant server (final working setup)

### 🔹 Tools & Utilities
- BalenaEtcher (for creating bootable media)
- USB-to-SATA adapter cable
- External HDD (used for installation)

### 🔹 Software
- pfSense Community Edition (latest `.img` version)

### 🔹 Network Setup
- Laptop connected to pfSense LAN interface for testing
- WAN connected through existing network

## ⚙️ Installation Process

### 🔹 Initial Setup on IBM Server

I started the installation on the IBM System x3250 M4 because it was faster to boot and seemed easier to work with.

- Downloaded pfSense image from the official website  
- Extracted the `.img` file  
- Created a bootable drive using BalenaEtcher  
- Booted the server and completed the installation  

During testing, I encountered multiple issues:

- The system dropped into a debugger (DB) / session failure state  
- This was later identified as a faulty USB-to-SATA cable  
- After replacing the cable, the system booted properly  

However, another issue still remained:

- PCI memory allocation error (`failed to allocate initial prefetch window`)  
- Console output was broken/unreadable  

At this stage, the system was partially functional — I was able to access the pfSense WebGUI from my laptop, but the server console was not working correctly.

After analyzing the issue, I concluded that this was likely due to hardware compatibility limitations with older IBM firmware.

Because of this, I decided to move the setup to a different server (HP ProLiant Server).


### 🔹 Installation on HP ProLiant Server

After switching to the HP ProLiant server, I restarted the installation process.

- Booted the server using the prepared bootable drive  
- During installation, the system failed to detect any internal storage  

After inspecting the hardware, I found that the internal SAS HDD was slightly damaged and not being detected by the system.

While checking the server internally, I noticed a USB port directly on the motherboard. I was not aware of its purpose initially, but decided to try using it.

- Connected an external HDD to this internal USB port  
- Used it as the installation disk  

With this workaround, the system was able to detect storage and the installation completed successfully.

<!--

## ⚠️ Problems Faced

During this project, I encountered multiple issues at both hardware and configuration levels.

---

### 🔹 1. DB / Session Failure Issue (IBM Server)

- The system dropped into a debugger (DB) state during boot  
- Console showed repeated session/login failures  

**Cause:**  
This was caused by a faulty USB-to-SATA adapter cable.

**Impact:**  
System became unstable and unusable for proper setup.

---

### 🔹 2. PCI Memory Allocation Error (IBM Server)

- Error message:
  `failed to allocate initial prefetch window`  
- Console output appeared broken and unreadable  

**Observation:**  
Despite this error, the pfSense WebGUI was still accessible from the laptop.

**Cause:**  
Likely due to hardware compatibility issues between older IBM server firmware and pfSense (FreeBSD).

---

### 🔹 3. Storage Not Detected (HP Server)

- During installation, no storage device was detected  
- Internal SAS HDD was not recognized  

**Cause:**  
The SAS HDD was physically damaged and not connecting properly.

---

### 🔹 4. Network Interface Confusion

- Multiple Ethernet ports (igb0, igb1, etc.)  
- Difficult to identify which port corresponds to LAN or WAN  

**Impact:**  
Incorrect interface assignment caused network issues.

---

### 🔹 5. DHCP Not Assigning IP

- Client system received 169.x.x.x (APIPA address)  

**Cause:**  
DHCP was not properly configured or bound to the correct interface.

---

### 🔹 6. WebGUI Not Loading

- Able to ping pfSense LAN IP  
- But login page was not opening in browser  

**Observation:**  
Network connectivity was working, but service was not accessible.

---

### 🔹 7. USB Boot Instability

- System sometimes dropped into debugger (`DB>`) during boot  

**Cause:**  
Faulty USB-to-SATA cable and unstable external storage setup.

---

## 🔧 Troubleshooting & Fixes

To resolve the issues encountered during the setup, I performed multiple troubleshooting steps across hardware and network configuration.

---

### 🔹 Fixing DB / Session Failure Issue

- Identified that the system instability was caused by a faulty USB-to-SATA adapter cable  
- Replaced the cable with a working one  

**Result:**  
System boot became stable and DB/session errors were resolved.

---

### 🔹 Handling PCI Memory Allocation Error

- Investigated BIOS settings and tried multiple configuration changes  
- Disabled unused devices and tested different boot options  

**Observation:**  
Issue persisted despite multiple attempts.

**Conclusion:**  
Problem was due to hardware compatibility limitations of the IBM server with pfSense (FreeBSD).  
Decision was made to move the setup to a different server.

---

### 🔹 Resolving Storage Issue (HP Server)

- Opened the server to inspect hardware  
- Found internal SAS HDD was damaged  
- Used internal motherboard USB port as an alternative  

**Fix:**  
- Connected external HDD via internal USB port  
- Used it as installation disk  

**Result:**  
System successfully detected storage and installation proceeded.

---

### 🔹 Network Interface Identification

- Used plug/unplug method to identify active interfaces  
- Observed interface status changes (UP/DOWN) on console  

**Fix:**  
- Correctly mapped LAN and WAN interfaces  
- Ignored iLO port (not part of OS networking)

---

### 🔹 Fixing DHCP Issue

- Verified DHCP server configuration  
- Ensured DHCP was enabled on correct LAN interface  

**Fix:**  
- Reassigned correct LAN interface  
- Restarted DHCP service  

**Result:**  
Client system successfully received IP address.

---

### 🔹 Resolving WebGUI Access Issue

- Verified network connectivity (ping working)  
- Rechecked interface assignments and DHCP  

At this point, I suspected a configuration issue but could not find the exact cause.

**Final Fix:**  
- Restarted the pfSense system  
- Ran `ipconfig /release` and `/renew` on the client system  

**Result:**  
WebGUI became accessible and system started working as expected.

---

### 🔹 Improving USB Boot Stability

- Identified unstable behavior during boot  
- Traced issue back to faulty USB cable  

**Fix:**  
- Replaced USB-to-SATA adapter  

**Result:**  
System boot became consistent and stable.
-->
## ⚠️ Challenges & Solutions

During this setup, I faced multiple issues while working with both IBM and HP servers. Each problem required a different approach to troubleshoot and resolve.

---

### 🔹 1. DB / Session Failure (IBM Server)

- System dropped into debugger (`DB>`) during boot  
- Console showed repeated session failures  

**Cause:**  
Faulty USB-to-SATA adapter cable  

**Solution:**  
Replaced the cable  

**Result:**  
System became stable and booted properly  

---

### 🔹 2. PCI Memory Allocation Error (IBM Server)

- Error: `failed to allocate initial prefetch window`  
- Console output broken  

**Observation:**  
WebGUI was still accessible  

**Cause:**  
Hardware compatibility issue with older IBM firmware  

**Solution:**  
After multiple attempts, shifted setup to HP server  

---

### 🔹 3. Storage Not Detected (HP Server)

- No disk detected during installation  

**Cause:**  
Damaged SAS HDD  

**Solution:**  
Used internal motherboard USB port with external HDD  

**Result:**  
Installation proceeded successfully  

---

### 🔹 4. Network Interface Confusion

- Multiple interfaces (igb0, igb1, etc.)  
- Wrong LAN/WAN assignment  

**Solution:**  
Used plug/unplug method to identify interfaces  

**Result:**  
Correct mapping achieved  

---

### 🔹 5. DHCP Issue

- Client received 169.x.x.x IP  

**Cause:**  
Incorrect LAN interface assignment  

**Solution:**  
Reassigned LAN and enabled DHCP properly  

**Result:**  
Client received valid IP  

---

### 🔹 6. WebGUI Not Loading

- Ping working but WebGUI not accessible  

**Solution:**  
Restarted pfSense and renewed IP on client  

**Result:**  
WebGUI started working  

---

### 🔹 7. USB Boot Instability

- System dropped into DB during boot  

**Cause:**  
Faulty USB adapter  

**Solution:**  
Replaced cable  

**Result:**  
Stable boot achieved  

## 📸 Hardware Workaround

![Hardware Setup](images/hardware-setup-internal-usb.png)

During installation on the HP ProLiant server, I faced a storage issue where the internal SAS HDD was not detected due to physical damage.

While inspecting the server hardware, I noticed a USB port directly on the motherboard. I was not initially aware of its purpose, but decided to try using it as a workaround.

- Connected an external HDD to the internal USB port  
- Used it as the installation disk  

This approach allowed the system to detect storage and continue the installation successfully.

This was a key turning point in the setup, as it helped bypass the hardware limitation without requiring replacement components.
This experience also helped me understand how server hardware sometimes provides hidden or less obvious options that can be useful during troubleshooting.

## 🎥 Demo Video

A short recording of the installation process:
> Note: Video is hosted externally due to size limitations.

👉 [Watch the full Installation video](https://drive.google.com/file/d/1shzgm4nr71zI8rvxi96iKT58HanVWrBZ/view?usp=sharing)

This video demonstrates the installation and overall setup flow on the server.

## ✅ Final Outcome

- Successfully deployed pfSense firewall on HP ProLiant server  
- System booting from external HDD via internal motherboard USB port  
- LAN network configured with stable IP range (192.168.1.1/24)  
- DHCP working correctly for connected client systems  
- pfSense WebGUI fully accessible and operational  
- Default credentials updated for security  

---

## 📚 Key Learnings

- Real-world setups often involve unexpected hardware and compatibility issues  
- Troubleshooting is more important than just completing installation  
- A system can be partially functional even when errors are present  
- Small misconfigurations (interfaces, DHCP, subnet) can cause major issues  
- Exploring hardware physically can reveal alternative solutions  
- Sometimes simple steps like rebooting can resolve complex-looking problems  

---

## 🧠 Skills Gained

- pfSense Firewall Deployment  
- Network Troubleshooting  
- DHCP Configuration  
- Interface Mapping  
- Hardware-Level Debugging  
- Problem Solving in Real Environments

  
