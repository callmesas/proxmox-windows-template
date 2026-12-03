# Windows Server 2019 Template on Proxmox VE

A record of how a Windows Server 2019 VM was built on Proxmox VE and turned into a reusable template.

> **Result:** a fully updated Windows Server 2019 template with VirtIO drivers and the QEMU Guest Agent. A test clone started with a new computer name, a running guest agent and a working network. A backup of the template was also restored and booted.

IP addresses and usernames shown here are examples.

## Contents

1. [Environment](#1-environment)
2. [ISO images](#2-iso-images)
3. [VM settings](#3-vm-settings)
4. [Windows installation](#4-windows-installation)
5. [Drivers and guest agent](#5-drivers-and-guest-agent)
6. [Windows Update](#6-windows-update)
7. [Sysprep](#7-sysprep)
8. [Test clone](#8-test-clone)
9. [Template conversion](#9-template-conversion)
10. [Template backup and restore](#10-template-backup-and-restore)

## 1. Environment

The host is the Proxmox VE 9.2 server from [proxmox-setup-guide](https://github.com/callmesas/proxmox-setup-guide).

## 2. ISO images

Both images were added to `local -> ISO Images`.

| Image | Source | Purpose |
|-------|--------|---------|
| Windows Server 2019 Evaluation (build 17763) | Microsoft Evaluation Center | Operating system |
| `virtio-win-0.1.302.iso` | VirtIO-Win project | Drivers and guest agent for Windows |

Windows does not include VirtIO drivers, which is why the second image is needed.

> **Watch out:** the evaluation edition runs for **180 days**.

## 3. VM settings

| Tab | Setting |
|-----|---------|
| General | VM ID `101`, name `win2019-base` |
| OS | Windows Server ISO, type Microsoft Windows, version 10/2016/2019 |
| System | Machine `i440fx`, BIOS `SeaBIOS`, `VirtIO SCSI single`, **Qemu Agent** ticked |
| Disks | SCSI, 40 GiB on `local-lvm`, **Discard** and **IO thread** ticked |
| CPU | 1 socket, 2 cores, type `host` |
| Memory | 4096 MiB |
| Network | `vmbr0`, model VirtIO |

Before the first start, a second CD/DVD drive was added under **Hardware** for the VirtIO ISO.

## 4. Windows installation

- **Edition:** Windows Server 2019 Standard Evaluation (Desktop Experience)
- **Type:** Custom installation
- **Drivers:** **Load driver** was used to load these from the VirtIO CD:
  - `vioscsi\2k19\amd64` (disk)
  - `NetKVM\2k19\amd64` (network)

An Administrator password was set at the end of the installation.

> **Watch out**
> - Without **Desktop Experience**, Windows installs with no graphical desktop.
> - The installer shows **no disk** until the `vioscsi` driver is loaded.

## 5. Drivers and guest agent

Inside Windows, the `virtio-win-driver-installer` from the VirtIO CD was run with the default options, followed by a reboot.

The guest agent was then checked in PowerShell:

```powershell
Get-Service QEMU-GA
```

It showed **Running**, and the VM's **Summary** page in Proxmox showed its IP address.

## 6. Windows Update

**Settings -> Update & Security -> Windows Update** was run, with restarts, until it reported **You're up to date**.

## 7. Sysprep

A snapshot named `before-sysprep` was taken first. Sysprep was then started inside Windows:

```powershell
C:\Windows\System32\Sysprep\sysprep.exe
```

| Field | Value |
|-------|-------|
| System Cleanup Action | Enter System Out-of-Box Experience (OOBE) |
| Generalize | Ticked |
| Shutdown Options | Shutdown |

Sysprep removes the machine's unique identity, so that copies do not clash with each other. The VM shut itself down when it finished.

Both CD/DVD drives were then removed under **Hardware**. The hard disk, SCSI controller and network device were kept.

> **Watch out**
> - The VM should **not be started again** after Sysprep, or Sysprep has to be repeated.
> - Sysprep can only be run a **limited number of times** on one Windows installation.

## 8. Test clone

Before converting, the VM was cloned (VM ID `102`) and the clone was started. It went through the Windows setup screens and asked for a new Administrator password. The following was then run:

```powershell
hostname; Get-Service QEMU-GA; ipconfig
```

| Check | Result |
|-------|--------|
| Computer name | A new, randomly generated name |
| Guest agent | Running |
| Network | An address from the router, for example `192.168.1.45` |

The test clone was removed afterwards.

## 9. Template conversion

1. The `before-sysprep` snapshot was removed.
2. The VM was converted with **right-click -> Convert to template**.
3. It was renamed to `win2019-template` under **Options -> Name**.

New servers are made from it with **right-click -> Clone**.

To test this, a **full clone** was made from the finished template. It started with another new computer name, the guest agent running and an address from the router.

> **Watch out**
> - A VM with snapshots cannot be converted, so they have to be removed first.
> - Conversion cannot be undone in the web interface. A template cannot be started, only cloned.
> - `vmbr0` places clones directly on the home network, so it is not the place for anything untrusted or deliberately vulnerable.
> - A **linked clone** depends on the template's disk. A **full clone** is independent.

## 10. Template backup and restore

The template, including its disk, was backed up under **101 -> Backup -> Backup now**:

| Field | Value |
|-------|-------|
| Storage | `local` |
| Mode | Stop |
| Compression | ZSTD |

The 40 GiB disk was read in under 2 minutes, and the backup file was 9.94 GB because empty space is not stored.

To test it, the backup was restored under **local -> Backups -> Restore**, to `local-lvm`, as a new VM ID (`102`) with **Unique** ticked. It came back as a template. A full clone of it (`103`) was started and reached the Windows setup screens.

> **Watch out**
> - A restore should use a **new VM ID**, so that the original is not replaced.
> - `local` is on the **same drive** as the template, so a backup kept only there does not protect against the drive failing.
> - The host configuration backup holds only a VM's settings, not its disk.
