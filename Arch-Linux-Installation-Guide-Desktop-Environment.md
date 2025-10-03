# Install a Desktop Environment (GNOME)

After completing the base installation and rebooting into your new Arch Linux system, you can install a desktop environment.

This guide covers **GNOME** installation.

---

## 1. Update Package Database

```bash
sudo pacman -Syu
```

---

## 2. Install GNOME

```bash
sudo pacman -S gnome gnome-tweaks
```

---

## 3. Enable Display Manager

```bash
sudo systemctl enable gdm
sudo systemctl start gdm
```

---

## 4. Post Installation

```bash
sudo reboot
```