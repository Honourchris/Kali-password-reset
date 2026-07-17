# 🛡️ Kali Linux Password Recovery & Authentication Token Troubleshooting Lab

## 📝 Project Overview
This hands-on lab documents the systematic process of regaining root access to an locked Kali Linux virtual machine after a forgotten password constraint. It also breaks down how to diagnose and resolve the common `passwd: Authentication token manipulation error` encountered during the database update.

The goal of this documentation is to explain not just *how* to run the recovery commands, but exactly *why* they work in plain English.

## 🧰 Lab Environment & Specs
* **Host Operating System:** Windows 11 Pro (Physical PC)
* **Hypervisor Platform:** Oracle VirtualBox
* **Target Operating System:** Kali Linux (Debian 64-bit architecture)
* **Core Systems Involved:** Linux Bootloader (GRUB), `/etc/shadow` database, Linux mounting systems

---

## 🔬 Step-by-Step Recovery & Command Explanations

### Phase 1: Bypassing Standard Authentication via GRUB
To modify a password without knowing the original, the standard login interface must be bypassed using the Linux boot options loader.

1. **Interrupted the Boot Cycle:** Restarted the virtual machine and repeatedly pressed the `Shift` or `Esc` key to access the GNU GRUB boot menu interface.
2. **Edited Kernel Arguments:** Highlighted the primary Kali Linux boot option and pressed **`e`** to open the boot parameter configuration text array.
3. **Altered Boot Target:** Located the line initializing the Linux kernel (beginning with `linux`) and replaced the read-only operational flags `ro quiet splash` with:
   ```bash
   rw init=/bin/bash
   ```
   * **What this does:** This parameter explicitly commands the system to skip the standard login screen entirely. 
   * **Why we use it:** It drops the boot routine straight into an interactive Bash terminal shell with full root permissions, letting us issue commands directly to the system backend.
4. **Booted into Configuration Shell:** Pressed `Ctrl + X` to load the machine using our modified settings.

---

### Phase 2: Resolving the "Authentication Token Manipulation Error"
Upon running the `passwd` command inside the root shell, the system initially rejected the update, throwing a critical protection block: `passwd: Authentication token manipulation error`. Here is the systematic breakdown used to solve it.

#### 🛠️ Command 1: Checking the current storage rules
```bash
mount | grep /
```
* **What this does in plain English:** The `mount` command lists every storage drive connected to the computer. The `| grep /` part acts like a search filter, telling the computer to only show us the main system drive (represented by the slash `/`). 
* **Why we use it here:** We are checking the text output to see if it says `ro` (Read-Only) or `rw` (Read-Write). If it says `ro`, the system is locked down like a read-only document, which explains why we can't save a new password.

#### 🛠️ Command 2: Unlocking the drive for writing
```bash
mount -o remount,rw /
```
* **What this does in plain English:** This tells the computer to instantly reload (or `remount`) the main system drive (`/`), but with a specific option change (`-o`): change its access mode to Read-and-Write (`rw`).
* **Why we use it here:** This removes the lock on the system. It flips the computer from a "view-only" safety state into an editable state, giving us permission to save new data to the hard drive.

#### 🛠️ Command 3: Verifying hidden password file permissions
```bash
ls -l /etc/shadow
```
* **What this does in plain English:** In Linux, `ls` means "list files," and the `-l` option means "show me the detailed security permissions." The `/etc/shadow` file is the super-secret, hidden folder where Linux stores all encrypted user passwords.
* **Why we use it here:** We run this to double-check that the operating system has the necessary security clearances to edit and save changes directly into the password vault file.

#### 🛠️ Command 4: Re-linking the system password vaults
```bash
pwconv
```
* **What this does in plain English:** Short for **"Password Convert."** Linux uses two separate files to handle accounts: a public file for usernames (`/etc/passwd`) and a private file for scrambled passwords (`/etc/shadow`). This command forces those two files to perfectly sync and update each other.
* **Why we use it here:** Sometimes when a system crashes or freezes, these two files fall out of sync, which triggers errors. Running this command repairs the broken connection between them so they can communicate smoothly again.

---

### Phase 3: Executing the Password Change
Once the storage layer was successfully set to writable and system shadow tables were synced, the password alteration completed natively:

```bash
passwd kali
# Enter new Unix password: [Type New Password]
# Retype new Unix password: [Confirm New Password]
# passwd: password updated successfully
```

Following the successful record update, the virtual machine container was safely rebooted to resume standard operations.

---

## 🧠 Key Cyber Lessons Learned
* **Physical Security & Host Security:** Witnessed firsthand how anyone with physical or supervisor access to a machine's bootloader can completely bypass system authentication in minutes. 
* **Linux Security Architecture:** Explored the crucial functional differences between the publicly visible `/etc/passwd` file and the strictly locked down `/etc/shadow` file that guards encrypted credentials.
* **Storage Mounting Security:** Mastered the concept of storage state parameters (`ro` vs `rw`) and learned how permission levels safeguard file tables against tampering during system failures.
