# Preparation

1. **Download Arch ISO**
   - Go to [Arch Linux Downloads](https://archlinux.org/download/).
   - Pick a mirror and download the `.iso` file.

2. **Create Bootable USB**
   - On Linux:
     ```bash
     sudo dd if=archlinux.iso of=/dev/sdX bs=4M status=progress && sync
     ```
   - On Windows: Use [Rufus](https://rufus.ie/).

3. **Boot from USB**
   - Restart your computer, enter BIOS/UEFI, and boot into the USB.