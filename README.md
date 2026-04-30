# 🛡️ pfSense Firewall Deployment on Legacy Enterprise Hardware

Hands-on pfSense firewall deployment on legacy enterprise hardware with real-world troubleshooting and hardware-level fixes.

> ⚠️ This project was done as part of hands-on learning using real legacy server hardware.

---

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

## ⚠️ Challenges & Solutions

During this project, I encountered multiple issues at both hardware and configuration levels. Each problem required careful analysis and a practical approach to resolve.

---

### 🔹 1. DB / Session Failure Issue (IBM Server)

- The system dropped into a debugger (`DB>`) state during boot  
- Console showed repeated session/login failures  
- System was not stable enough to proceed with setup  

**Cause:**  
After investigation, I found that the issue was caused by a faulty USB-to-SATA adapter cable being used for booting.

**Solution:**  
- Replaced the faulty USB-to-SATA cable with a working one  

**Result:**  
- System boot became stable  
- DB/session errors were resolved  
- Installation process could proceed normally  

---

### 🔹 2. PCI Memory Allocation Error (IBM Server)

- Error message:
  `failed to allocate initial prefetch window`  
- Console output appeared broken and unreadable  

**Observation:**  
Even with this error, the pfSense WebGUI was accessible from the laptop, which made debugging confusing because the system was partially functional.

**Cause:**  
This was likely due to hardware compatibility issues between the older IBM server firmware and pfSense (FreeBSD), especially related to PCI resource allocation.

**Solution:**  
- Tried multiple BIOS-level adjustments (disabling unused devices, changing boot settings)  
- Tested different approaches, but issue persisted  

**Final Decision:**  
- Concluded that the issue was hardware-related and not easily fixable  
- Decided to shift the setup to HP ProLiant server  

**Result:**  
- Avoided wasting more time on unsupported hardware  
- Moved to a more stable environment  

---

### 🔹 3. Storage Not Detected (HP Server)

- During installation, no storage device was detected  
- Internal SAS HDD was not recognized  

**Cause:**  
The SAS HDD was physically damaged and not connecting properly, which prevented the system from detecting any storage device.

**Solution:**  
- Opened the server chassis for inspection  
- Found an internal USB port on the motherboard  
- Connected an external HDD to this internal USB port  
- Used it as the installation disk  

**Result:**  
- System successfully detected the external HDD  
- Installation process continued without replacing hardware  

---

### 🔹 4. Network Interface Confusion

- Server had multiple Ethernet interfaces (igb0, igb1, etc.)  
- It was difficult to identify which physical port corresponded to LAN or WAN  

**Impact:**  
Incorrect interface assignment caused network connectivity issues.

**Solution:**  
- Used plug/unplug method to identify active interfaces  
- Monitored interface status (UP/DOWN) on console  
- Ignored iLO port (not used by OS for networking)  

**Result:**  
- Correct LAN and WAN interfaces were identified  
- Network configuration became stable  

---

### 🔹 5. DHCP Not Assigning IP

- Client system received a 169.x.x.x (APIPA) IP address  
- This indicated that DHCP was not working properly  

**Cause:**  
DHCP server was either not enabled or bound to the wrong interface due to earlier interface misconfiguration.

**Solution:**  
- Verified DHCP configuration in pfSense  
- Reassigned correct LAN interface  
- Enabled DHCP service on correct interface  

**Result:**  
- Client system received proper IP address (192.168.1.x)  
- Network communication started working correctly  

---

### 🔹 6. WebGUI Not Loading

- Able to ping pfSense LAN IP successfully  
- However, WebGUI login page was not loading in browser  

**Observation:**  
Network connectivity was working, but the service was not accessible, which made troubleshooting confusing.

At this point, I suspected a deeper configuration issue and avoided restarting the system initially.

**Solution:**  
- Restarted the pfSense system  
- Ran `ipconfig /release` and `ipconfig /renew` on the client machine  

**Result:**  
- WebGUI became accessible  
- System started working as expected  

---

### 🔹 7. USB Boot Instability

- System sometimes dropped into debugger (`DB>`) during boot  
- Boot process was inconsistent  

**Cause:**  
Unstable USB-to-SATA adapter and unreliable external storage setup.

**Solution:**  
- Replaced faulty USB adapter  
- Ensured stable connection  

**Result:**  
- Boot process became consistent  
- System stability improved significantly  

## 📸 Hardware Workaround

![Hardware Setup](images/hardware-setup-internal-usb.jpg)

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

  
