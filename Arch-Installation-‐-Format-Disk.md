# Format the Disk (Wipe & Use Whole Disk)

⚠️ **Warning:** This will erase **everything** on the target disk.

---

## 1. List Available Disks
```bash
lsblk
```

**Example output:**
```
sda   100G
├─sda1
└─sda2
```

Identify your target disk (e.g., `/dev/sda`).

---

## 2. Wipe the Disk Using `gdisk`

1. Make sure the disk is **not mounted**:
   ```bash
   umount -R /mnt
   ```

2. Start `gdisk`:
   ```bash
   gdisk /dev/sda
   ```

3. Inside `gdisk`:
   - Type `x` → enter expert menu  
   - Type `z` → zap (destroy GPT/MBR)  
   - Confirm with:
     ```
     About to wipe out GPT on /dev/sda. Proceed? (Y/N): y
     Blank out MBR? (Y/N): y
     ```

4. Quit (`q`) or continue creating new partitions.

5. If partitions still appear in `lsblk`, run:
   ```bash
   partprobe /dev/sda
   ```
   Or reboot the live environment.

---

## 3. Alternative: Force Wipe (if `gdisk z` doesn’t work)

If `gdisk` fails to clear partitions, use `dd` to zero out the beginning of the disk:

```bash
dd if=/dev/zero of=/dev/sda bs=1M count=10
```

Then create a new GPT label:

```bash
parted /dev/sda mklabel gpt
```

---

## 4. Create New Partitions

- EFI (UEFI systems):
  ```bash
  parted /dev/sda mkpart ESP fat32 1MiB 513MiB
  parted /dev/sda set 1 esp on
  ```
- Root:
  ```bash
  parted /dev/sda mkpart primary ext4 513MiB 100%
  ```

---

## 5. Format Partitions

```bash
mkfs.fat -F32 /dev/sda1
mkfs.ext4 /dev/sda2
```

---

## 6. Mount Filesystems

```bash
mount /dev/sda2 /mnt
mkdir /mnt/boot
mount /dev/sda1 /mnt/boot
```