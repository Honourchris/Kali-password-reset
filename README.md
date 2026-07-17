# 🛡️ Kali Linux Password Reset & Authentication Token Troubleshooting Lab

## 📝 Project Overview
This hands-on technical lab documents the systematic process of regaining root access to an locked Kali Linux virtual machine after a forgotten password constraint, as well as diagnosing and resolving the restrictive `passwd: Authentication token manipulation error` during the database update.

## 🧰 Lab Environment & Specs
* **Host Operating System:** Windows 11 Pro (Physical PC)
* **Hypervisor Platform:** Oracle VirtualBox
* **Target Operating System:** Kali Linux (Debian 64-bit architecture)
* **Core Systems Involved:** Linux Bootloader (GRUB), `/etc/shadow` database, Linux mounting systems

---

## 🔬 Step-by-Step Reseting & Problem Solving

### Phase 1: Bypassing Standard Authentication via GRUB
To modify a password without knowing the original, the standard login interface must be bypassed using the Linux boot options loader.

1. **Interrupted the Boot Cycle:** Restarted the virtual machine and repeatedly pressed the `Shift` or `Esc` key to access the GNU GRUB boot menu interface.
2. **Edited Kernel Arguments:** Highlighted the primary Kali Linux boot option and pressed **`e`** to open the boot parameter configuration text array.
3. **Altered Boot Target:** Located the line initializing the Linux kernel (beginning with `linux`) and replaced the read-only operational flags `ro quiet splash` with:
   ```bash
   rw init=/bin/bash
   ```
   * *Why this works:* This parameter explicitly commands the system to skip the standard login prompt entirely and drops the boot routine straight into an interactive Bash terminal shell with full root permissions.
4. **Booted into Configuration Shell:** Pressed `Ctrl + X` to load the machine using our modified settings.

---

### Phase 2: Resolving the "Authentication Token Manipulation Error"
Upon running the `passwd` command inside the root shell, the system initially rejected the update, throwing a critical protection block: `passwd: Authentication token manipulation error`. Here is the systematic breakdown used to solve it.

#### ❌ Culprit 1: Locked Read-Only Filesystem
By default, emergency single-user shells may mount the root filesystem as Read-Only, which blocks the operating system from editing critical user records.
* **The Diagnostic Command:**
  ```bash
  mount | grep /
  ```
* **The Resolution Command:** Remounted the filesystem manually with read-and-write clearance permissions:
  ```bash
  mount -o remount,rw /
  ```

#### ❌ Culprit 2: Out of Sync Authentication Arrays
If shadow security tracking arrays mismatch the primary files, structural token blockades happen.
* **The Resolution Command:** Forced the system to convert password configurations into modern shadow password protections to resolve sync fragmentation:
  ```bash
  pwconv
  ```

#### ❌ Culprit 3: Broken Shadow File Permissions
If the file tracking hashed passwords lacks the structural system flags to allow execution writes, the password mechanism defaults to failing.
* **The Diagnostic Command:** Verified current read/write accessibility assignments:
  ```bash
  ls -l /etc/shadow
  ```

---

### Phase 3: Successful Passwd Execution
Once the storage layer was set to writable and system shadow tables were synced, the password alteration completed natively:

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
