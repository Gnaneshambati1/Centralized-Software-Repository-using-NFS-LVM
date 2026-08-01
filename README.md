# 📂 Centralized Software Repository using NFS & LVM

![Linux](https://img.shields.io/badge/Linux-CentOS-blue?style=for-the-badge&logo=linux)
![NFS](https://img.shields.io/badge/NFS-Network%20File%20System-green?style=for-the-badge)
![LVM](https://img.shields.io/badge/LVM-Logical%20Volume%20Manager-orange?style=for-the-badge)
![XFS](https://img.shields.io/badge/FileSystem-XFS-red?style=for-the-badge)

---

## 📖 Project Overview

This project demonstrates the implementation of a **Centralized Software Repository** using **Network File System (NFS)** and **Logical Volume Manager (LVM)** on **CentOS Linux**.

The repository allows Linux systems to access a shared storage location over the network while ensuring centralized software management.

---

# 🎯 Objectives

- Create a 15 GB Logical Volume using LVM.
- Format the logical volume with XFS.
- Configure NFS Server.
- Export a shared repository.
- Mount the repository persistently.
- Verify Read, Write and Execute permissions.
- Simulate centralized software storage.

---

# 🛠 Technologies Used

- CentOS Linux
- NFS
- LVM
- XFS File System
- Linux File Permissions
- systemd

---

# 🏗 Architecture

```text
                    +---------------------------+
                    |        NFS SERVER         |
                    |       CentOS Linux        |
                    |                           |
                    | LVM (15 GB Logical Volume)|
                    |      /nfs_share           |
                    +-------------+-------------+
                                  |
                           NFS Protocol
                                  |
                    +-------------+-------------+
                    |        NFS CLIENT         |
                    |     /mnt/nfs_share        |
                    +---------------------------+
```

---

# 📂 Repository Structure

```text
/nfs_share
│
├── Applications
├── Packages
├── Scripts
├── Backups
└── Logs
```

---

# ⚙ Implementation Steps

- Added a new storage disk
- Created Physical Volume (PV)
- Created Volume Group (VG)
- Created Logical Volume (LV)
- Formatted using XFS
- Mounted Logical Volume
- Installed NFS packages
- Configured `/etc/exports`
- Started NFS services
- Mounted NFS share
- Configured `/etc/fstab`
- Verified persistent mounting

---

# ✅ Verification

✔ Logical Volume Created

✔ NFS Export Configured

✔ Persistent Mount Successful

✔ Read Operation Successful

✔ Write Operation Successful

✔ Execute Permission Successful

---

# 📸 Screenshots

Store screenshots inside the **screenshots** folder.

Example:

- lsblk
- pvs
- vgs
- lvs
- df -h
- exportfs -v
- showmount -e
- tree /nfs_share

---

# 📚 Commands Used

- pvcreate
- vgcreate
- lvcreate
- mkfs.xfs
- mount
- exportfs
- showmount
- chmod
- systemctl

---

# 🚀 Future Improvements

- Multiple NFS Clients
- NFSv4 Authentication
- High Availability using DRBD + Pacemaker
- Automated Deployment using Ansible

---

# 👨‍💻 Author

**Gnanesh Ambati**

Linux | AWS | DevOps Enthusiast

