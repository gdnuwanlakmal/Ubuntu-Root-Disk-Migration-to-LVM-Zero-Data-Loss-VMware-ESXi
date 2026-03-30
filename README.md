# Ubuntu Root Disk Migration to LVM (VMware, Zero Data Loss)
Complete, battle-tested guide to migrate a live Ubuntu 24.04 server from a standard partition to LVM using a second disk on VMware ESXi — with no data loss, minimal downtime, and full troubleshooting coverage.

## We will:

* Add a new disk (/dev/sdb)
* Create LVM on it
* Copy your current system
* Boot from LVM
* Remove old disk into LVM 

👉 No deletion, no risky shrinking.

# Step 1 — Add new disk in VMware

In VMware:

Add new virtual disk (same or larger than current, e.g. 500GB+)

Then inside VM:

```shell
lsblk
```
* You should see:
sdb   500G

If a newly added disk is not detected by the server, perform a disk scan to detect it properly.
* Rescan disks (VERY IMPORTANT)
```shell
echo "- - -" > /sys/class/scsi_host/host0/scan
echo "- - -" > /sys/class/scsi_host/host1/scan
echo "- - -" > /sys/class/scsi_host/host2/scan
```
Then check again:
```shell
lsblk
```
# Step 2 — Create LVM on New Disk 

### Step 2.1 — Create Partition on sdb

```shell
fdisk /dev/sdb
```
* Inside fdisk, type these commands one by one:
  
<img width="471" height="387" alt="image" src="https://github.com/user-attachments/assets/edbb336c-dfff-4d09-9b2a-66b3f047ab69" />

Full session example:

```shell
Command (m for help): n
Partition type: p
Partition number (1-4, default 1): (Enter)
First sector: (Enter)
Last sector: (Enter)

Command (m for help): t
Hex code: 8e
Changed type to 'Linux LVM'

Command (m for help): w
The partition table has been altered.
```

### Step 2.2 — Verify Partition
```shell
lsblk
```
<img width="687" height="129" alt="image" src="https://github.com/user-attachments/assets/732475f7-a6be-4a31-ac8a-7eee2099c9a0" />

Step 2.3 — Create Physical Volume
```shell
pvcreate /dev/sdb1
```
### Step 2.4 — Create Volume Group
```shell
vgcreate vg0 /dev/sdb1
```
### Step 2.5 — Create Logical Volume
lvcreate -n root -l 100%FREE vg0

### Step 2.6 — Verify LVM
```shell
lsblk
```
<img width="695" height="151" alt="image" src="https://github.com/user-attachments/assets/87dc1107-89ed-4267-8f01-01c5b6ad8b6a" />

# Step 3 — Copy System to LVM

### Step 3.1 — Format the Logical Volume
```shell
mkfs.ext4 /dev/vg0/root
```
### Step 3.2 — Create Mount Point and Mount

```shell
mkdir /mnt/newroot
mount /dev/vg0/root /mnt/newroot
```
Verify:

<img width="695" height="203" alt="image" src="https://github.com/user-attachments/assets/65efe89d-f10c-4ec1-b21d-d2effb3599d6" />

### Step 3.3 — Copy Entire System with rsync

⚠️ CRITICAL STEP — Do not interrupt this command. It copies your entire OS and data.

```shell
rsync -aAXv / /mnt/newroot \
--exclude=/mnt/newroot \
--exclude=/proc \
--exclude=/sys \
--exclude=/dev \
--exclude=/tmp \
--exclude=/run
```
# Step 4 — Configure Boot

### Step 4.1 — Create chroot Mount Points

⚠️ These directories must exist before entering chroot. If rsync excluded them (it did), create them now:
```shell
mkdir -p /mnt/newroot/dev /mnt/newroot/proc /mnt/newroot/sys
```
### Step 4.2 — Bind Mount Virtual Filesystems
```shell
mount --bind /dev  /mnt/newroot/dev
mount --bind /proc /mnt/newroot/proc
mount --bind /sys  /mnt/newroot/sys
```
⚠️ These commands must be run outside chroot (from the host system).

### Step 4.3 — Enter chroot
```shell
chroot /mnt/newroot
```
<img width="701" height="99" alt="image" src="https://github.com/user-attachments/assets/19d5edb4-81b2-430a-b0f2-8ba9d074a0cc" />
You are now operating inside the new LVM system.

### Step 4.4 — Get Disk UUIDs

```shell
blkid
```

<img width="708" height="150" alt="image" src="https://github.com/user-attachments/assets/31313d6d-3aba-4800-af7e-0936a55eb34a" />

### Step 4.5 — Update /etc/fstab

```shell
nano /etc/fstab
```
Replace the entire file with this (adjust swap UUID to match yours):

```shell
# /etc/fstab

/dev/mapper/vg0-root                                      /     ext4  defaults  0 1
/dev/disk/by-uuid/6d47bb89-de69-4350-8fa2-23286cea1e01   none  swap  sw        0 0
/swap.img                                                 none  swap  sw        0 0
```
✅ Keep the swap UUID exactly as shown by blkid for your system.
❌ Remove or comment out any /dev/sda3 entries.

### Step 4.6 — Install GRUB on New Disk

```shell
grub-install /dev/sdb
```
<img width="696" height="123" alt="image" src="https://github.com/user-attachments/assets/bd4a4912-285f-42f8-b9c9-240cd4b8224a" />

### Step 4.7 — Regenerate initramfs

```shell
update-initramfs -u
```
<img width="694" height="107" alt="image" src="https://github.com/user-attachments/assets/b9ac9166-cf57-4c01-bdec-7078f35694e2" />

### Step 4.8 — Update GRUB Config
```shell
update-grub
```
<img width="717" height="170" alt="image" src="https://github.com/user-attachments/assets/8fa421c2-ae7e-46bf-bcfb-e7012124f201" />

### Step 4.9 — Exit chroot
```shell
exit
```
Step 

# Step 5 — Change Boot Order in ESXi BIOS
This is the most important VMware-specific step. The VM must boot from sdb (new LVM disk), not sda (old disk).

### Step 5.1 — Power Off the VM
From your SSH session:
```shell
poweroff
```
### Step 5.2 — Enable BIOS on Next Boot
```shell
Right-click VM → Edit Settings
→ Click: VM Options tab
→ Expand: Boot Options
→ Check: ✅ Force BIOS Setup (on next boot)
→ Click: Save
```
### Step 5.3 — Power On VM
```shell
Right-click VM → Power → Power On
→ Open Console (click: Launch Console or Launch Web Console)
```
The VM will open directly into the PhoenixBIOS screen.

### Step 5.4 — Navigate BIOS to Boot Tab
Inside BIOS:
```shell
Use ← → arrow keys to navigate tabs
Go to: Boot tab
```
You will see the boot device list, something like:

<img width="708" height="138" alt="image" src="https://github.com/user-attachments/assets/b60b9a5f-31f0-40c0-b857-49ef8d556b46" />

### Step 5.5 — Move sdb to First Position

```shell
Use ↑ ↓ arrow keys to highlight:
  VMware Virtual SCSI Hard Drive (0:1)   ← this is sdb

Press + key to move it UP
Repeat until it is at position 1
```
Correct order after change:

<img width="699" height="87" alt="image" src="https://github.com/user-attachments/assets/b8ab26af-841d-43bc-a179-0903f565710f" />

### Step 5.6 — Save and Exit BIOS
```shell
Press: F10
Confirm: Yes
```
VM will reboot from the new disk.

# Step 6 — Verify & Confirm Migration
### Step 6.1 — Log In After Reboot
Wait for the server to come back up, then SSH in.

### Step 6.2 — Confirm Root is on LVM
```shell
df -h
```
<img width="696" height="109" alt="image" src="https://github.com/user-attachments/assets/f64a3600-fb99-4962-8513-4fedfeff94b7" />

```shell
lsblk
```
<img width="690" height="114" alt="image" src="https://github.com/user-attachments/assets/26d1816d-56d6-4586-b3f8-52e7725da44a" />

# Step 7 — Remove Old Disk 
⚠️ Only do this after confirming Phase 6 is successful and the system has booted correctly at least once.


### Step 7.1 — Power Off VM
```shell
poweroff
```
### Step 7.2 — Remove Old Disk in ESXi
```shell
Right-click VM → Edit Settings
→ Find: Hard Disk 1 (400GB) ← this is /dev/sda
→ Click: Remove
→ Choose: Remove from VM (NOT "Delete from datastore" if you want a backup)
→ Click: Save
```
💡 Tip: Keep the old disk as a snapshot/backup on the datastore for 2–3 days before permanently deleting it.

### Step 7.3 — Power On and Verify
```shell
Step 7.3 — Power On and Verify
```
Only sdb and vg0-root should appear.

# Step 8 — Optional: Expand LVM with Old Disk

Instead of removing sda, you can absorb it into the LVM volume group for even more storage (~900GB total).

* Only do this if sda is still attached and you're booted from sdb/LVM.

# Add sda3 as a physical volume
```shell
pvcreate /dev/sda3
```

# Add it to the existing volume group
```shell
vgextend vg0 /dev/sda3
```
# Extend the logical volume
```shell
lvextend -l +100%FREE /dev/vg0/root
```
# Resize the filesystem
```shell
resize2fs /dev/vg0/root
```
Verify:

```shell
df -h
```
You should now see close to 900GB available on /.

