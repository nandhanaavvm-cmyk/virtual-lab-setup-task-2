# Task 2: Virtual Lab Setup

This repository documents my setup process and learning summary for **Task 2 (Virtual Lab Setup)** of my Ethical Hacking Internship at VirtualWorks.

---

## 1. Why a Controlled Environment is Important in Ethical Hacking

Before testing vulnerabilities or running security tools, ethical hackers build an isolated **Virtual Lab**. Setting up a controlled environment is critical for the following reasons:

1. **Ensures Legal & Ethical Compliance:** Practicing penetration testing on live websites or external networks without explicit permission is illegal. A local virtual lab provides a safe, self-owned environment to practice legally.
2. **Prevents Damage to Host Systems:** Running exploits, malware samples, or misconfigured network scans can crash an operating system or corrupt files. Virtual machines (VMs) isolate the testing environment from the main host computer.
3. **Safe Space to Learn & Experiment:** Beginners can test commands, break configurations, and experiment freely without worrying about real-world consequences.
4. **Easy Snapshots & Recovery:** Virtualization tools allow taking **Snapshots** before running risky tests. If something breaks, the system can be restored to a clean state in seconds.
5. **Simulates Real-World Networks:** Multiple VMs (such as an attacker machine and a vulnerable target machine) can be connected over an internal virtual network to simulate real-world scenarios safely.

---

## 2. Tools Used for Virtual Lab Setup

* **Hypervisor (Virtualization Software):** Oracle VirtualBox (or VMware Workstation Player)
* **Attacker Operating System:** Kali Linux (64-bit Installer / Pre-built VM Image)
* **Host Operating System:** Windows 11

---

## 3. Step-by-Step Kali Linux Installation in VirtualBox

### Step 1: Download Required Files
* Downloaded and installed **Oracle VirtualBox** from the official website.
* Downloaded the **Kali Linux 64-bit Installer ISO** (or VirtualBox pre-built `.ova`/`.vbox` image) from `kali.org`.

### Step 2: Create a New Virtual Machine
1. Opened VirtualBox and clicked **New**.
2. Configured the VM details:
   * **Name:** `Kali Linux`
   * **Type:** `Linux`
   * **Version:** `Debian (64-bit)`
3. Allocated hardware resources:
   * **Base Memory (RAM):** `4096 MB` (4 GB)
   * **Processors:** `2 CPUs`
4. Created a **Virtual Hard Disk** (`VDI`, Dynamically allocated) with **30 GB** storage space.

### Step 3: Configure VM & Network Settings
* Opened **Settings > System > Processor** and ensured **PAE/NX** and hardware virtualization (`VT-x/AMD-V`) were enabled.
* Attached the downloaded **Kali Linux ISO** under **Settings > Storage > Controller: IDE (Optical Drive)**.
* Configured **Settings > Network** to **NAT** (for internet access during updates) or **Host-Only / Internal Network** (for isolated lab testing).

### Step 4: Install & Verify Kali Linux
1. Started the virtual machine and selected **Graphical Install**.
2. Configured language, region, keyboard layout, hostname (`kali`), and created a standard non-root user account.
3. Completed disk partitioning (Guided - use entire disk) and installed the GRUB bootloader.
4. Rebooted into Kali Linux, opened the terminal, and verified the setup with basic commands:

```bash
# Update package lists
sudo apt update

# Check OS version and kernel details
uname -a
cat /etc/os-release

# Check network configuration
ip a
