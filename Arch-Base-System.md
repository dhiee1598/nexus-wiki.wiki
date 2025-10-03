# Install the Base System

This guide covers the **basic Arch Linux installation** using the `archinstall` guided installer.

---

## 1. Check Time Synchronization

Verify if the system clock is synced:

```bash
timedatectl status
```

If **NTP is not synchronized**, edit the timesyncd configuration:

```bash
vim /etc/systemd/timesyncd.conf
```

- Uncomment the `FallbackNTP` and `NTP` lines  
- Set it to:
  ```
  NTP=time.google.com
  FallbackNTP=time.google.com
  ```

Restart the service:
```bash
systemctl restart systemd-timesyncd
timedatectl status
```

---

## 2. Update Package Database

```bash
pacman -Sy
pacman -Syy
```

---

## 3. Register Pacman Keyring

```bash
pacman -S archlinux-keyring
```

---

## 4. Start the Guided Installer

```bash
archinstall
```

Follow the prompts:

- **Mirror**: Choose closest country  
- **Disk configuration**: Use the best partition layout, select **Btrfs** filesystem with compression
- **System**: Select **GRUB** as the bootloader
- **Root password**: Set a secure root password  
- **Create user**: Enter username and password, add user to `sudo` group
- **Audio**: Select **PipeWire**, enable Bluetooth if available  
- **Network**: Use ISO defaults    
- **Install**: Run installation  
