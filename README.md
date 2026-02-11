# Old-Mac-To-Server
A practical guide and automation scripts for converting an older MacBook into an always-on Ubuntu Server, focusing on remote administration, power management, and system reliability.
# Old MacBook → Home Server (Ubuntu Server)

Turn an older MacBook (or any spare laptop) into a lightweight home server using Ubuntu Server. This repo documents a practical setup focused on:
- clean install of Ubuntu Server
- remote administration via SSH
- preventing sleep when the lid is closed
- optional: blanking the console screen to save power

> Tested approach: Ubuntu Server 22.04 on older Intel MacBook hardware, but the general workflow applies to most laptops.

---

## What you’ll need

- An old MacBook / laptop (preferably with wired Ethernet available)
- USB flash drive (8GB+ recommended)
- Another computer to create the installer
- Ubuntu Server ISO
- Balena Etcher (or similar USB imaging tool like Rufus for Windows) 

---

## 1) Wipe the Mac (macOS Disk Utility) (Go to trouble shooting guide if issues may arise)

If you’re starting from macOS and want a clean slate:
1. Reboot and hold **⌘ + R** to enter macOS recovery.
2. Open **Disk Utility**.
3. Select **Macintosh HD** (or the volume group) and **Erase**.

This ensures Ubuntu gets the whole disk and avoids weird partition leftovers.

---

## 2) Create the Ubuntu Server USB

1. Download the Ubuntu Server ISO from the official site.
2. Use **Balena Etcher** to flash the ISO to your USB drive.
3. Safely eject the USB when done. 

---

## 3) Install Ubuntu Server

1. Boot the MacBook and hold **Option (⌥)** to open Startup Manager.
2. Choose the USB device (often labeled **EFI Boot**).
3. Follow the Ubuntu Server installer prompts.

Tip: during install, enable OpenSSH if it’s offered. Otherwise you can install it later. :contentReference[oaicite:5]{index=5}

---

## 4) Connect to the server with SSH

On the server, verify SSH is running:

```bash
sudo systemctl status ssh

##If ssh is not installed:

sudo apt update
sudo apt install -y openssh-server

## if UFW firewall is enabled, allow SSH:

sudo ufw allow ssh

## To find server ip:

ip a

#From main computer:

ssh <username>@<server-ip>
First connection will ask to confirm the host fingerprint—type "yes"
